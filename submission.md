# Mixtape Codebase Map

## AI Usage

I used AI tools in three main ways during this project: codebase orientation, targeted explanation of suspicious code, and verification planning. I did not rely on AI to guess fixes without reading the relevant files first. The workflow was to trace from route to service, identify the suspicious function or condition, ask AI to explain the edge case or compare similar code paths, and then verify the diagnosis by running tests or small controlled scripts.

For codebase orientation, I used AI to summarize the main responsibilities of `app.py`, `models.py`, the `routes/` files, and the `services/` files. That helped me build the initial map of the app: routes parse requests and format responses, services contain the business rules, and models define the database entities and `to_dict()` serialization. I still verified that map by reading the actual files and tracing real endpoints like `POST /songs/<song_id>/listen`, `GET /feed/<user_id>/listening-now`, and `GET /playlists/<playlist_id>/songs`.

For Issue #1, I used AI after finding the suspicious condition in `update_listening_streak()`. I asked about the edge case around Python weekday values, then verified directly that `datetime.weekday()` returns `6` for Sunday and that the test case was Saturday, June 15, 2024 into Sunday, June 16, 2024. The AI explanation was useful, but the proof came from the failing test and the exact condition in the code.

For Issue #2, I used AI to sanity-check the difference between a 24-hour sliding window and a "listening now" window. The important verification was manual: I created a friend listening event from July 5, 2026 while the current date was July 6, 2026, and confirmed it still appeared before the fix. After narrowing the threshold, I verified both sides of the 30-minute boundary with controlled timestamps.

For Issue #3, AI was incomplete at first because the normal service-level pytest did not fail in this environment. I had to verify the query at a lower level and found that the raw SQL join produced three rows for a song with three tags, while SQLAlchemy's ORM identity handling collapsed those rows when returning `Song` objects locally. AI helped explain that difference, but the useful diagnosis came from comparing the raw join output to the service result.

For Issue #4, I used AI to compare two similar code paths in `notification_service.py`: `add_to_playlist()` and `rate_song()`. That comparison made the missing notification branch obvious. I then verified it myself by creating a sharer, a rater, and a song, calling `rate_song()`, and checking that no `Notification` row existed before the fix.

For Issue #5, I used AI only to confirm the Python slice behavior after I had already found `songs[:-1]` in `get_playlist_songs()`. The diagnosis was straightforward from reading the return line, but I still verified it with the existing playlist tests and additional checks for empty, one-song, and five-song playlists.

The main place where AI could have been misleading was Issue #3: looking only at the passing pytest result would suggest there was no bug. I had to inspect the SQL row shape myself to understand why the duplicate behavior was described as inconsistent and why a targeted `.distinct()` fix still addressed the root cause.

## Main Files

`app.py` is the Flask application factory. It creates the Flask app, configures SQLAlchemy, initializes the shared `db` object, registers the route blueprints, and creates database tables inside the app context. The four registered URL areas are `/songs`, `/playlists`, `/users`, and `/feed`.

`models.py` defines the database schema with SQLAlchemy. The main models are `User`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Tag`, and `Notification`. It also defines three association tables:

- `friendships`: a self-referential many-to-many table connecting users to friends.
- `song_tags`: a many-to-many table connecting songs to tags.
- `playlist_entries`: a playlist/song join table that also stores `position`, `added_by`, and `added_at`, so playlist order and attribution are explicit data.

`routes/songs.py` handles song-facing endpoints. It parses request data for search, song lookup, rating, and listening events, then delegates to `search_service`, `notification_service`, or `streak_service`.

`routes/playlists.py` handles playlist creation, playlist metadata lookup, playlist song retrieval, and adding a song to a playlist. It delegates playlist reads/creation to `playlist_service` and playlist-add side effects to `notification_service`.

`routes/users.py` handles user profile lookup, streak lookup, notification retrieval, and marking notifications as read. It directly reads users for profile data but delegates streaks and notifications to service functions.

`routes/feed.py` handles social feed endpoints. It exposes a "listening now" feed and a general activity feed, both powered by `feed_service`.

`services/streak_service.py` owns listening streak logic. `record_listening_event()` creates a `ListeningEvent`, calls `update_listening_streak()`, and commits both changes together. `update_listening_streak()` compares the current date to `User.last_listened_at` to decide whether to start, increment, preserve, or reset the streak.

`services/feed_service.py` owns friend listening feeds. `get_friends_listening_now()` finds the current user's friends, queries recent `ListeningEvent` rows, sorts by newest first, and keeps only the newest listen per friend. `get_activity_feed()` returns the most recent listening events from friends without the same recency filter.

`services/search_service.py` owns song search and song detail lookup. `search_songs()` queries `Song` records where the title or artist matches the search string and serializes each result with its tags. `get_song()` fetches one song by ID or raises a `ValueError`.

`services/notification_service.py` owns notification creation plus interactions that may notify song owners. `add_to_playlist()` validates the playlist, song, and user, adds the song to the playlist if needed, and creates a notification for the original sharer when someone else adds their song. `rate_song()` creates or updates a `Rating`. The module also provides notification list and read-state helpers.

`services/playlist_service.py` owns playlist creation and lookup. `create_playlist()` validates the creating user and inserts a `Playlist`. `get_playlist_songs()` joins `Song` through `playlist_entries`, orders by `playlist_entries.position`, and returns serialized songs. `get_playlist()` returns playlist metadata, and `get_user_playlists()` lists playlists created by a user.

`seed_data.py` builds a realistic local database with users, bidirectional friendships, tagged songs, listening events, playlists, playlist entries, ratings/notifications, and existing streak state. It is useful for manual app exploration.

`tests/` contains focused service-level tests. `test_streaks.py` checks streak transitions by date, `test_search.py` checks search results with songs that have zero, one, or multiple tags, and `test_playlists.py` checks ordered playlist retrieval.

## Data Flow: Adding A Song To A Playlist

The user-facing flow starts at `POST /playlists/<playlist_id>/songs` in `routes/playlists.py`.

1. The route reads JSON request data and requires `song_id` and `added_by`.
2. The route calls `notification_service.add_to_playlist(playlist_id, song_id, added_by)`.
3. `add_to_playlist()` loads the `Song`, the adding `User`, and the `Playlist` from the database.
4. If the song is not already in `playlist.songs`, the service appends it and commits the playlist change.
5. If the adding user is not the original sharer of the song, the service calls `create_notification()`.
6. `create_notification()` inserts a `Notification` row for `song.shared_by` with type `song_added_to_playlist` and a message naming the adder, song, and playlist.
7. The route returns `{"message": "Song added to playlist"}` with HTTP 201.

The important connection is that the playlist action and the notification side effect both live in the service layer. The route only validates basic request shape and formats the response.

## Data Flow: Recording A Listen And Updating A Streak

Another important flow starts at `POST /songs/<song_id>/listen` in `routes/songs.py`.

1. The route reads `user_id` from JSON and calls `streak_service.record_listening_event(user_id, song_id)`.
2. `record_listening_event()` loads the `User`; if the user does not exist, it raises `ValueError`.
3. It creates a `ListeningEvent` with the current UTC time.
4. It calls `update_listening_streak(user, now)`.
5. `update_listening_streak()` compares `now.date()` to `user.last_listened_at.date()`.
6. Depending on the day difference, it starts the streak, leaves it unchanged for another listen on the same day, increments it for a consecutive day, or resets it after a skipped day.
7. `record_listening_event()` commits the new listening event and the updated user streak together, then returns the event to the route.

This means listening history and streak state are coupled: the listen endpoint both records an event and mutates the user's current streak fields.

## Organization Patterns

The app follows a route/service/model split. Routes parse request inputs, call one service function, catch `ValueError`, and return JSON responses. Services contain the business rules and database writes. Models define storage and serialization through `to_dict()` methods.

Most service functions return either SQLAlchemy model instances when the route needs to call `to_dict()` itself, or already-serialized dictionaries/lists when the function is a read helper. For example, `rate_song()` returns a `Rating` model, while `search_songs()` and `get_playlist_songs()` return lists of dictionaries.

The project uses `ValueError` as the main service-layer error signal for missing records or invalid inputs. Routes translate those exceptions into HTTP 400 or 404 responses.

The app stores timestamps in UTC using `datetime.now(timezone.utc)` defaults. Several features depend on date and time comparisons, especially streak updates and listening-now feed filtering.

The many-to-many relationships are not all simple join tables. `playlist_entries` has extra fields, so playlist behavior depends on the association table directly when order or attribution matters.

The tests are written against service functions rather than HTTP endpoints. That matches the app's organization because most behavior lives in `services/`, while routes are thin wrappers.

## Root Cause Analysis

### Issue #1: My Listening Streak Keeps Resetting

**How I reproduced it**

Before changing the code, I reproduced the issue with the Sunday-specific streak test:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_streaks.py::test_streak_increments_on_sunday -q
```

The test sets up a user, calls `update_listening_streak()` with Saturday, June 15, 2024, then calls it again with Sunday, June 16, 2024. That is a consecutive calendar-day listen, so the expected streak is `2`. The actual value was `1`, which confirmed that the streak was resetting instead of incrementing when the second listen happened on Sunday.

**How I found the root cause**

I traced the feature from the route down to the service. `POST /songs/<song_id>/listen` is handled in `routes/songs.py`, where the `listen()` route reads `user_id` from the request and calls `record_listening_event(user_id, song_id)`. That led to `services/streak_service.py`, where `record_listening_event()` creates a `ListeningEvent` and then calls `update_listening_streak(user, now)`.

Inside `update_listening_streak()`, the important branch compares `today` to `user.last_listened_at`. The specific line that made the cause clear was the consecutive-day condition:

```python
elif days_since_last == 1 and today.weekday() != 6:
```

I used AI to help explain the edge case after locating that condition myself: Python's `datetime.weekday()` returns `6` for Sunday. That matched the failing test exactly because the test's second date is a Sunday.

**The root cause**

The streak logic correctly computed `days_since_last == 1` for a Saturday-to-Sunday listen, but then added an extra condition that blocked Sundays from incrementing:

```python
today.weekday() != 6
```

Because Sunday is `6`, a valid consecutive-day listen on Sunday skipped the increment branch and fell into the `else` branch, which reset the streak to `1`. The app's stated rule is based on consecutive calendar days, not weekdays, so Sunday should be treated the same as any other consecutive day.

**Your fix and side-effect check**

The fix was to remove the Sunday-specific exclusion and let every one-day gap increment the streak:

```python
elif days_since_last == 1:
    user.listening_streak += 1
```

This fixes the root cause because the condition now matches the actual business rule: if the current listen is exactly one calendar day after the previous listen, increment the streak.

After the change, I checked the related boundary behavior in `tests/test_streaks.py`:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_streaks.py -q -p no:cacheprovider
```

Result:

```text
5 passed
```

I also ran the specific boundary cases together: Sunday increment, normal weekday increment, skipped-day reset, and same-day no double count.

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_streaks.py::test_streak_increments_on_sunday tests\test_streaks.py::test_streak_increments_on_consecutive_day tests\test_streaks.py::test_streak_resets_after_skipped_day tests\test_streaks.py::test_streak_does_not_double_count_same_day -q -p no:cacheprovider
```

Result:

```text
4 passed
```

That side-effect check confirms the fix works on both sides of the boundary: Saturday-to-Sunday now increments, same-day listens still do not double count, and skipped days still reset.

### Issue #2: Friends Listening Now Shows People From Yesterday

**How I reproduced it**

Before changing the code, I reproduced the issue with a controlled in-memory database. I created a current user, one friend, a song, and a `ListeningEvent` for that friend from 23 hours ago. Since the current date was July 6, 2026 and the event date was July 5, 2026, that listen was from yesterday and should not have appeared in "Friends Listening Now."

The reproduction script called `get_friends_listening_now(me.id)` directly. The output showed the friend in the listening-now result:

```text
event_date 2026-07-05
today 2026-07-06
listening_now_count 1
listening_now_users ['friend']
activity_count 1
```

That confirmed the bug: a friend whose latest listen happened yesterday was still being shown as currently listening.

**How I found the root cause**

I traced the feature from the route to the service. `GET /feed/<user_id>/listening-now` is handled in `routes/feed.py`, where the `listening_now()` route calls `get_friends_listening_now(user_id)`. That led to `services/feed_service.py`.

In `get_friends_listening_now()`, the function builds a cutoff time and queries `ListeningEvent` rows where `ListeningEvent.listened_at >= cutoff`. The specific values that made the root cause clear were:

```python
RECENT_THRESHOLD = timedelta(hours=24)
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```

I used AI to sanity-check the edge case after reading the function: a 24-hour sliding window is not the same as "listening now." If it is noon today, a listen from 1:00 PM yesterday is still inside the 24-hour window even though it happened yesterday.

**The root cause**

The "Friends Listening Now" service used a 24-hour recency window:

```python
RECENT_THRESHOLD = timedelta(hours=24)
```

Because the query includes every friend listen at or after `now - 24 hours`, yesterday's listening events can still qualify. The issue was not in the route or the friend filtering; the route called the correct service, and the service correctly limited results to friends. The specific problem was that the threshold was too broad for a "listening now" feature.

The seed data also points to the intended behavior: recent events within the past 30 minutes are described as the ones that should appear in "listening now," while older events should not.

**Your fix and side-effect check**

The fix was a one-line change in `services/feed_service.py`, narrowing the threshold from 24 hours to 30 minutes:

```python
RECENT_THRESHOLD = timedelta(minutes=30)
```

This fixes the root cause because `get_friends_listening_now()` still uses the same cutoff query, but the cutoff now represents a current listening window instead of a full day.

After the change, I verified both sides of the boundary with a controlled fixed clock:

- A friend who listened 29 minutes ago appeared.
- A friend who listened exactly 30 minutes ago appeared because the query uses `>= cutoff`.
- A friend who listened 31 minutes ago did not appear.
- A friend who listened 23 hours ago yesterday did not appear.
- The general activity feed still included the older events, because `get_activity_feed()` is intentionally not filtered by the listening-now threshold.

The verification output was:

```text
listening_now_users ['recent_29', 'boundary_30']
activity_users ['recent_29', 'boundary_30', 'old_31', 'yesterday_23h']
```

I also reran the streak tests to make sure the previous fix was still intact:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_streaks.py -q -p no:cacheprovider
```

Result:

```text
5 passed
```

### Issue #3: The Same Song Keeps Showing Up Twice In Search

**How I reproduced it**

Before changing the code, I looked at the state needed to trigger the issue: a matching song must have multiple rows in `song_tags`. I created an in-memory song named `Crown Heights Anthem` with three tags: `rap`, `hip-hop`, and `boom bap`.

The existing search tests passed in this local environment:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_search.py -q -p no:cacheprovider
```

Result:

```text
5 passed
```

However, a lower-level check of the same join used by the service showed the duplicate source clearly:

```text
raw_join_row_count 3
raw_join_titles ['Crown Heights Anthem', 'Crown Heights Anthem', 'Crown Heights Anthem']
service_result_count 1
service_titles ['Crown Heights Anthem']
```

That means the database join produced three rows for one song because the song had three tag rows. SQLAlchemy's ORM identity handling collapsed those rows locally when returning `Song` entities, which explains why the duplicate behavior can be inconsistent across query shapes or environments. The underlying query still allowed duplicate song rows.

**How I found the root cause**

I traced the feature from `routes/songs.py` to `services/search_service.py`. The `GET /songs/search` route reads the `q` query parameter, calls `search_songs(query)`, then returns the result list and `len(results)` as the count.

Inside `search_songs()`, the search only filters on `Song.title` and `Song.artist`, but the query also joins the `song_tags` association table:

```python
db.session.query(Song)
    .outerjoin(song_tags, Song.id == song_tags.c.song_id)
```

That join was the moment that made the cause specific rather than just suspicious. A many-to-many join produces one row per matching association row. A song with three tags therefore appears three times at the SQL row level even though the search is not actually filtering by tags.

I used AI after finding this line to compare the structural difference between the raw SQL rows and the ORM results. That helped confirm that the bug source was the unnecessary many-to-many join, while the local ORM result collapsing explained why the visible duplicate did not reproduce in every test run.

**The root cause**

`search_songs()` joined `Song` to `song_tags` even though the search condition only matched `Song.title` or `Song.artist`. Because `song_tags` has one row per song/tag pair, songs with multiple tags produced multiple joined rows for the same song.

The problem was not in `Song.to_dict()` or the route response formatting. The duplicate rows were introduced before serialization, at the database query level. The route simply returned however many results the service gave it.

**Your fix and side-effect check**

The fix was a one-line change in `services/search_service.py`: keep the existing query shape but make the song result set distinct.

```python
.distinct()
```

This is a targeted fix because it directly prevents duplicate `Song` rows from being returned by the joined query without changing the route, serialization, or tag-loading behavior.

After the change, I verified the search edge cases:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_search.py -q -p no:cacheprovider
```

Result:

```text
5 passed
```

I also ran a direct service and route check with songs that had zero tags, one tag, and three tags:

```text
no_tag 1 ['Midnight Drive']
one_tag 1 ['Block Party']
multi_tag 1 ['Crown Heights Anthem']
artist 1 ['Crown Heights Anthem']
no_match 0 []
route_status 200
route_count 1
```

That confirms title search, artist search, no-match search, and songs with zero, one, or multiple tags all still behave correctly. I also reran the previous streak tests and a feed boundary check to make sure earlier fixes were not disturbed:

```text
tests/test_streaks.py: 5 passed
listening_now_users ['recent_29']
```

### Issue #4: I Got Notified When A Friend Added My Song To A Playlist But Not When They Rated It

**How I reproduced it**

Before changing the code, I reproduced the issue with a controlled in-memory database. I created a user who shared a song, a second user who rated that song, and then called `rate_song(rater.id, song.id, 5)`.

The rating was saved, but the song sharer had no notifications:

```text
rating_score 5
notifications_for_sharer 0
notification_types []
```

That confirmed the reported behavior: the rating action succeeded, but the original sharer was not notified.

**How I found the root cause**

I traced the feature from the route to the service. `POST /songs/<song_id>/rate` is handled in `routes/songs.py`, where the `rate()` route reads `user_id` and `score`, then calls `notification_service.rate_song(user_id, song_id, int(score))`.

That led to `services/notification_service.py`. I compared the two friend-interaction paths in the same file:

- `add_to_playlist()` validates the song, user, and playlist, adds the song, then calls `create_notification()` when the adder is not the original sharer.
- `rate_song()` validates the score, song, and rater, creates or updates the `Rating`, commits it, and returns without calling `create_notification()`.

The moment that made the cause specific was the structural difference between these two blocks. Playlist additions had an explicit notification branch:

```python
if song.shared_by != added_by_user_id:
    create_notification(...)
```

The rating path had no equivalent branch after the rating was saved.

I used AI after finding both code paths to compare their structure. That helped confirm the issue was not in notification retrieval or route response formatting; the rating path simply never created a `Notification` row.

**The root cause**

`rate_song()` saved the `Rating` but did not create a notification for the song's original sharer. The `Notification` model and `create_notification()` helper already existed, and `add_to_playlist()` already used that helper for the same kind of "someone else interacted with your song" behavior. The missing step was specific to the rating workflow.

Because no `Notification` row was inserted, `get_notifications(user_id)` had nothing to return for the sharer. The issue was not that notifications were filtered out or marked read; the row was never created.

**Your fix and side-effect check**

The fix was a small addition in `services/notification_service.py`: after a successful rating commit, create a `song_rated` notification when the rater is not the song's original sharer.

```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score}/5.",
    )
```

This fixes the root cause because every successful rating action now creates the missing notification row for the song owner, while self-ratings are ignored so users do not notify themselves.

I verified the main behavior and edge cases:

```text
after_friend_rating 1 ['song_rated']
after_self_rating 1 ['song_rated']
after_update 2 ["rater rated your song 'Rated Song' 3/5.", "rater rated your song 'Rated Song' 5/5."]
invalid_score_error Score must be between 1 and 5
after_invalid 2
```

Those checks confirm that a friend's rating creates a notification, rating your own song does not create an extra notification, updating an existing rating still counts as a successful rating action, and an invalid score does not create a notification.

I also verified the HTTP route path:

```text
rate_status 201
rate_score 5
notifications_status 200
notifications_count 1
notification_types ['song_rated']
```

Finally, I reran the existing fixed test suites and the feed boundary check to make sure earlier fixes were not disturbed:

```text
tests/test_streaks.py + tests/test_search.py: 10 passed
listening_now_users ['recent_29']
```

### Issue #5: The Last Song In A Playlist Never Shows Up

**How I reproduced it**

Before changing the code, I reproduced the issue with the existing playlist tests:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_playlists.py::test_playlist_returns_all_songs tests\test_playlists.py::test_playlist_returns_songs_in_order -q -p no:cacheprovider
```

Both tests failed. A playlist seeded with five songs returned only four, and the ordered title list stopped at `Track 4` instead of including `Track 5`.

I also reproduced it directly with a controlled in-memory playlist:

```text
returned_count 4
returned_titles ['Track 1', 'Track 2', 'Track 3', 'Track 4']
```

That confirmed the visible symptom: the playlist query path was dropping the final song from a non-empty playlist.

**How I found the root cause**

I traced the feature from the route to the service. `GET /playlists/<playlist_id>/songs` is handled in `routes/playlists.py`, where `get_songs()` calls `get_playlist_songs(playlist_id)` and returns the serialized songs plus `len(songs)`.

That led to `services/playlist_service.py`. The query inside `get_playlist_songs()` was correctly joining `Song` through `playlist_entries`, filtering by `playlist_id`, and ordering by `playlist_entries.position`:

```python
.join(playlist_entries, Song.id == playlist_entries.c.song_id)
.filter(playlist_entries.c.playlist_id == playlist_id)
.order_by(asc(playlist_entries.c.position))
```

The specific root cause became clear at the return statement:

```python
return [song.to_dict() for song in songs[:-1]]
```

I used AI after locating that return statement to sanity-check the Python slice behavior. `songs[:-1]` returns every item except the final one, so the query could be correct and the response would still omit the last song.

**The root cause**

`get_playlist_songs()` fetched the ordered playlist songs correctly, but it serialized `songs[:-1]` instead of `songs`. In Python, `list[:-1]` intentionally excludes the last element.

That meant every non-empty playlist lost its final song during serialization. The database query, route, and ordering logic were not the problem; the final item was removed by the slice immediately before returning the result.

**Your fix and side-effect check**

The fix was a one-line change in `services/playlist_service.py`:

```python
return [song.to_dict() for song in songs]
```

This fixes the root cause because the service now serializes the full query result while preserving the existing ordering from `playlist_entries.position`.

After the change, I ran the playlist tests:

```powershell
.\.venv\Scripts\python.exe -m pytest tests\test_playlists.py -q -p no:cacheprovider
```

Result:

```text
3 passed
```

I also ran the full existing test suite:

```powershell
.\.venv\Scripts\python.exe -m pytest tests -q -p no:cacheprovider
```

Result:

```text
13 passed
```

For boundary checks, I verified empty, one-song, and five-song playlists through both the service and the HTTP route:

```text
empty 0 []
one 1 ['Only Track']
five 5 ['Track 1', 'Track 2', 'Track 3', 'Track 4', 'Track 5']
route_status 200
route_count 5
route_titles ['Track 1', 'Track 2', 'Track 3', 'Track 4', 'Track 5']
```

That confirms empty playlists still return an empty list, one-song playlists no longer get sliced to empty, multi-song playlists include the final song, and route response counts match the returned song list.
