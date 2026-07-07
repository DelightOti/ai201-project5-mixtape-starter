# Project 5 Mixtape Submission

## AI Usage

I used AI tools during this project mainly for codebase navigation, debugging support, and organizing my notes into a clear submission format.

During Milestone 1, I used AI to help summarize the purpose of the main files and service files after I had opened and read them. For example, I shared the contents of `models.py` and the files in `services/`, then asked for help explaining what each module was responsible for and how the functions connected to the app’s routes. This helped me build my codebase map, especially the relationship between routes, services, and models.

During debugging, I used AI to help interpret failing test output and connect it back to the relevant service files. For the streak bug, the failing test showed that a Saturday-to-Sunday streak stayed at 1 instead of increasing to 2. AI helped explain that Python’s `datetime.weekday()` returns 6 for Sunday, but I verified the actual cause myself by reading the condition in `streak_service.py`.

For the playlist bug, I used AI to confirm what `songs[:-1]` means in Python. I verified in the code that the database query was retrieving songs in order, but the return statement was slicing off the final item. That made me confident that the bug was specifically in the return line, not the database query.

For the feed bug, I used AI to help create a small reproduction script because there was not an existing pytest failure for that issue. The script created a current user, a friend, a song, and a `ListeningEvent` from 23 hours ago. I then verified the bug myself by running the script and seeing that the friend still appeared in “Friends Listening Now.” After changing the threshold, I reran the script and confirmed the 23-hour-old event no longer appeared.

I did not rely on AI blindly to make fixes. I used it to explain suspicious code, suggest reproduction strategies, and help format my root cause analysis. I verified each diagnosis by reading the relevant service file and running tests or reproduction scripts before and after each fix.


## Milestone 1: Codebase Map

### Setup Check

I forked and cloned the Mixtape starter repo, created and activated a virtual environment, installed the requirements, seeded the database with `python seed_data.py`, and created my working branch:

`bugfix/mixtape`

Because I am using PowerShell on Windows, I started the app with:

`$env:FLASK_APP="app:create_app"`  
`flask run`

The Flask server started successfully at `http://127.0.0.1:5000`. The `/` route returned 404 because the app does not define a homepage route. I confirmed the actual available routes by running `flask routes`.

---

### Main Files and Folders

`app.py` is responsible for creating the Flask app. It sets up the app factory, connects the app to the database, and registers the route blueprints.

`models.py` defines the SQLAlchemy database structure for the Mixtape app. It uses UUID strings as primary keys through the `generate_uuid()` helper.

The file defines three many-to-many association tables:

- `friendships`: connects users to other users as friends.
- `song_tags`: connects songs to tags.
- `playlist_entries`: connects playlists to songs, but also stores extra playlist-specific information like `position`, `added_by`, and `added_at`.

The main models are:

- `User`: represents an app user. It stores username, email, listening streak, and last listening time. It also connects users to their shared songs, ratings, listening events, notifications, playlists, and friends.
- `Tag`: represents a searchable or descriptive label for a song.
- `Song`: represents a shared song. It stores title, artist, album, genre, who shared it, when it was shared, a share note, ratings, listening events, and tags.
- `ListeningEvent`: records when a user listened to a specific song.
- `Rating`: stores a user’s 1–5 rating for a song. It has a unique constraint on `(user_id, song_id)`, meaning one user can only have one rating per song.
- `Playlist`: represents a playlist created by a user. It has a many-to-many relationship with songs through `playlist_entries`.
- `Notification`: stores notifications for users, including the notification type, body, creation time, and whether it has been read.

One important thing I noticed is that `playlist_entries` is not just a basic join table. It includes a `position` column, which means playlist song order is intentionally stored in the database. This matters for the playlist bug because the issue says the last song in a playlist never shows up, so the problem may involve how playlist entries are retrieved, ordered, or sliced.

`seed_data.py` populates the database with test data. After running it, the database had users, songs, playlists, and tags available for testing the app locally.

`routes/songs.py` handles song-related endpoints, including song detail, listening to a song, rating a song, and searching for songs.

`routes/playlists.py` handles playlist-related endpoints, including creating playlists, viewing playlist details, adding songs to playlists, and getting songs inside a playlist.

`routes/users.py` handles user-related endpoints, including user profiles, listening streaks, notifications, and marking notifications as read.

`routes/feed.py` handles feed-related endpoints, including the activity feed and the “friends listening now” feature.

`services/streak_service.py` contains the listening streak logic. This is connected to the issue where a user’s listening streak keeps resetting.

`services/feed_service.py` contains the logic for the friends listening now feed. This is connected to the issue where people from yesterday still show up as listening now.

`services/search_service.py` contains the song search logic. This is connected to the issue where the same song appears twice in search results.

`services/notification_service.py` contains notification creation and retrieval logic. This is connected to the issue where playlist-add notifications work, but rating notifications do not.

`services/playlist_service.py` contains playlist retrieval logic. This is connected to the issue where the last song in a playlist never shows up.

`tests/` contains tests for some of the bug areas, including streaks, search, and playlists.

---

### Available Routes

After running `flask routes`, I found these main endpoints:

- `GET /feed/<user_id>/activity`
- `GET /feed/<user_id>/listening-now`
- `POST /playlists/`
- `GET /playlists/<playlist_id>`
- `GET /playlists/<playlist_id>/songs`
- `POST /playlists/<playlist_id>/songs`
- `GET /songs/<song_id>`
- `GET /songs/search`
- `POST /songs/<song_id>/listen`
- `POST /songs/<song_id>/rate`
- `GET /users/<user_id>`
- `GET /users/<user_id>/notifications`
- `POST /users/notifications/<notification_id>/read`
- `GET /users/<user_id>/streak`

The browser only directly tests the `GET` routes. The `POST` routes need request data, so they should be tested through code, Postman, curl, or the app’s tests.

---

### Data Flow Example 1: User Rates a Song

A user rates a song through this call chain:

`POST /songs/<song_id>/rate`  
→ `routes/songs.py`  
→ `notification_service.rate_song()`

The route receives the song ID from the URL and rating information from the request. Instead of doing the full business logic inside the route, it passes the work to the notification service. The notification service saves the rating and is supposed to notify the correct user when their song is rated.

This matters because one of the five issues says that users get notified when a friend adds their song to a playlist, but not when the friend rates it. That means the route may be working, but the bug likely lives in `notification_service.py`.

---

### Data Flow Example 2: User Views Playlist Songs

A user views songs in a playlist through this call chain:

`GET /playlists/<playlist_id>/songs`  
→ `routes/playlists.py`  
→ `playlist_service.get_playlist_songs()`

The route receives the playlist ID from the URL and calls the playlist service to retrieve the songs. The playlist service is responsible for returning the playlist’s songs correctly.

This matters because one issue says the last song in a playlist never shows up. Since the README says the bug lives in `playlist_service.py`, I traced this route and inspected how `get_playlist_songs()` retrieves and returns the playlist songs.

---

### Data Flow Example 3: User Listens to a Song

A user listening to a song goes through this call chain:

`POST /songs/<song_id>/listen`  
→ `routes/songs.py`  
→ `streak_service.record_listening_event(user_id, song_id)`  
→ `streak_service.update_listening_streak(user, now)`

The route receives the song ID and user information, then calls the streak service. `record_listening_event()` creates a new `ListeningEvent`, then calls `update_listening_streak()` to update the user’s streak based on their previous listening date.

This matters because the streak issue says the listening streak keeps resetting. Since the streak is updated inside the service layer, the route is only the entry point. The actual bug is most likely inside the date comparison logic in `streak_service.py`.

---

### Service File Notes

`streak_service.py` handles listening streaks. `record_listening_event()` creates a `ListeningEvent`, calls `update_listening_streak()`, and commits the change. The streak logic compares today’s date with `last_listened_at`. I noticed the consecutive-day logic has a special Sunday check, which may connect to the streak reset issue.

`feed_service.py` handles the activity feed and “Friends Listening Now.” `get_friends_listening_now()` gets the user’s friends, filters their listening events by a recent cutoff, and returns the most recent song per friend. I noticed the cutoff is currently 24 hours, which explains why someone from yesterday could still appear.

`search_service.py` handles song search and song lookup. `search_songs()` searches song title and artist using case-insensitive matching. I noticed it also outer joins through `song_tags`, even though the filter only uses title and artist. Since songs can have multiple tags, that join may cause duplicate songs in the results.

`notification_service.py` handles creating, retrieving, and marking notifications as read. `add_to_playlist()` creates a notification when someone adds another user’s song to a playlist. `rate_song()` creates or updates a rating, but I noticed it does not create a notification. That connects directly to the rating notification issue.

`playlist_service.py` handles playlist creation and retrieval. `get_playlist_songs()` joins `Song` with `playlist_entries`, filters by playlist ID, and orders songs by `position`. I noticed it returns `songs[:-1]`, which removes the last song from the returned list and connects directly to the playlist issue.

---

### Organization Patterns I Noticed

A major pattern is that the app is separated into routes, services, and models. The routes handle the HTTP layer: URL parameters, request data, and responses. The services handle business logic. The models define the database structure.

Another pattern is that each feature area has a matching route file and service file. For example, playlist routes connect to playlist service logic, feed routes connect to feed service logic, and user routes connect to streaks and notifications.

The models use `to_dict()` methods to convert database objects into JSON-friendly dictionaries. This fits with the API route pattern because routes can return model data as JSON responses.

Another important pattern is that some features are represented as separate models, while others are represented through association tables. For example, ratings and listening events are full models because they have their own timestamps and behavior. Playlist membership is handled through the `playlist_entries` association table because it connects playlists and songs while also storing playlist-specific metadata like order and who added the song.

The README also makes it clear that the bugs live in the `services/` layer. So when an endpoint behaves incorrectly, the right approach is to start with the route, understand what service it calls, and then inspect the service function for the root cause.

---

### Five Issues Read

I read all five open issues before choosing which ones to fix:

1. “My listening streak keeps resetting” — affected file: `streak_service.py`
2. “Friends Listening Now shows people from yesterday” — affected file: `feed_service.py`
3. “The same song keeps showing up twice in search” — affected file: `search_service.py`
4. “I got notified when a friend added my song to a playlist but not when they rated it” — affected file: `notification_service.py`
5. “The last song in a playlist never shows up” — affected file: `playlist_service.py`

My rough plan was to start with the bugs I could reproduce clearly: streaks, feed, and playlists. I used the existing pytest files for the streak and playlist bugs, and I wrote a small reproduction script for the feed bug because there was not an existing feed test file.

---

## Milestone 2: Bug Reproduction

### Bug #1: My listening streak keeps resetting

**Affected file:** `services/streak_service.py`

**How I reproduced it:**

I ran:

`pytest tests/test_streaks.py`

The test suite had 5 streak tests. Four passed, but one failed:

`test_streak_increments_on_sunday`

The test creates a user, calls `update_listening_streak()` for Saturday, June 15, 2024, and then calls it again for Sunday, June 16, 2024. Since those are consecutive calendar days, the user’s streak should increase from 1 to 2.

**Expected behavior:**

The streak should become 2 after listening on Sunday.

**Actual behavior:**

The streak stayed at 1.

**Evidence from test output:**

`assert 1 == 2`

This reproduced the reported bug. The bug only appears under a specific condition: when the consecutive listening day is Sunday.

---

### Bug #2: Friends Listening Now shows people from yesterday

**Affected file:** `services/feed_service.py`

**How I reproduced it:**

I created two users: a current user and a friend. I connected them through the friends relationship, created a song, and then created a `ListeningEvent` for the friend from yesterday but still within the last 24 hours.

Then I called:

`get_friends_listening_now(current_user.id)`

**Expected behavior:**

Because the friend listened yesterday, they should not appear in the “Friends Listening Now” feed.

**Actual behavior:**

The friend still appeared in the “Friends Listening Now” results.

**Evidence from reproduction:**

The script printed:

`Friend listened at: 2026-07-05T02:43:31.796430+00:00`

`Expected listening now results: 0`

`Actual listening now results: 1`

`feed_friend_user appeared with song: Yesterday Song`

This reproduced the reported bug. The issue happens because `feed_service.py` uses a 24-hour threshold for “listening now,” so someone from yesterday can still appear if their listening event happened less than 24 hours ago.

---

### Bug #5: The last song in a playlist never shows up

**Affected file:** `services/playlist_service.py`

**How I reproduced it:**

I ran:

`pytest tests/test_playlists.py`

The test suite collected 3 playlist tests. Two tests failed:

- `test_playlist_returns_all_songs`
- `test_playlist_returns_songs_in_order`

The seeded playlist had 5 songs: Track 1, Track 2, Track 3, Track 4, and Track 5.

**Expected behavior:**

`get_playlist_songs()` should return all 5 songs in order:

`["Track 1", "Track 2", "Track 3", "Track 4", "Track 5"]`

**Actual behavior:**

The function only returned 4 songs:

`["Track 1", "Track 2", "Track 3", "Track 4"]`

The last song, `Track 5`, was missing.

**Evidence from test output:**

`assert len(songs) == 5`

failed because the actual length was 4.

The second failure also showed that the expected list included `Track 5`, but the actual returned list stopped at `Track 4`.

This reproduced the reported bug that the last song in a playlist never shows up.

---

## Milestone 3: Root Cause Analysis and Fixes

### Issue #1: My listening streak keeps resetting

**Issue number and title:**  
Issue #1 — “My listening streak keeps resetting”

**How I reproduced it:**  
I ran `pytest tests/test_streaks.py`. The test `test_streak_increments_on_sunday` failed. The test called `update_listening_streak()` for Saturday, June 15, 2024, and then Sunday, June 16, 2024. Since those are consecutive calendar days, the streak should have increased from 1 to 2, but it stayed at 1.

**How I found the root cause:**  
I traced the bug from the symptom to the streak service. The route for listening to a song eventually calls `streak_service.record_listening_event()`, which then calls `update_listening_streak()`. In `services/streak_service.py`, I found the condition that handles consecutive-day listening.

The moment I knew I found the specific cause was when I saw this condition:

`days_since_last == 1 and today.weekday() != 6`

**The root cause:**  
The code only incremented the streak when `days_since_last == 1 and today.weekday() != 6`. In Python, `datetime.weekday()` returns `6` for Sunday. That meant if a user listened on Saturday and then Sunday, the code did not treat Sunday as a valid consecutive day. Instead, it went to the reset branch and set the streak back to 1.

**Your fix and side-effect check:**  
I removed the unnecessary Sunday check and changed the condition to only check `days_since_last == 1`. This fixes the root cause because any consecutive calendar day now increments the streak, including Sunday. I reran `pytest tests/test_streaks.py` to confirm the Sunday case passed and the other streak cases still worked.

---

### Issue #2: Friends Listening Now shows people from yesterday

**Issue number and title:**  
Issue #2 — “Friends Listening Now shows people from yesterday”

**How I reproduced it:**  
I reproduced the bug by creating two users: a current user and a friend. I connected them through the friends relationship, created a song, and then created a `ListeningEvent` for the friend from yesterday but still within the last 24 hours.

Then I called:

`get_friends_listening_now(current_user.id)`

The script printed:

`Friend listened at: 2026-07-05T02:43:31.796430+00:00`

`Expected listening now results: 0`

`Actual listening now results: 1`

`feed_friend_user appeared with song: Yesterday Song`

Since the friend listened yesterday, I expected them not to appear in “Friends Listening Now.” Instead, they still appeared.

**How I found the root cause:**  
I traced the feature from the route list. The relevant endpoint is:

`GET /feed/<user_id>/listening-now`

That route goes through `routes/feed.py` and calls:

`feed_service.get_friends_listening_now(user_id)`

I opened `services/feed_service.py` and looked at how the function decides whether a listening event is recent. The key part was the cutoff calculation using `RECENT_THRESHOLD`.

The moment I knew I found the root cause was when I saw:

`RECENT_THRESHOLD = timedelta(hours=24)`

and then saw that the query includes any listening event where:

`ListeningEvent.listened_at >= cutoff`

**The root cause:**  
The code was working according to its cutoff, but the cutoff was too broad for the feature. “Friends Listening Now” should only show very recent listening activity, but `RECENT_THRESHOLD` was set to 24 hours.

Because of that, a friend who listened yesterday could still appear as “listening now” as long as the event happened less than 24 hours ago. The database query was not the issue; the problem was the definition of “recent.”

**Your fix and side-effect check:**  
I changed the recent threshold from:

`RECENT_THRESHOLD = timedelta(hours=24)`

to:

`RECENT_THRESHOLD = timedelta(minutes=15)`

This fixes the root cause because the “Friends Listening Now” feed now only includes very recent listening events instead of anything from the last day.

After the fix, I reran my reproduction script with a 23-hour-old listening event and confirmed that the friend no longer appeared. I also tested a 5-minute-old listening event and confirmed that it still appeared, so the feature still works for actual current listening activity.

---

### Issue #5: The last song in a playlist never shows up

**Issue number and title:**  
Issue #5 — “The last song in a playlist never shows up”

**How I reproduced it:**  
I reproduced the bug by running:

`pytest tests/test_playlists.py`

Two playlist tests failed: `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order`.

The test playlist contained 5 songs: `Track 1`, `Track 2`, `Track 3`, `Track 4`, and `Track 5`. The expected behavior was for `get_playlist_songs()` to return all 5 songs in position order.

Instead, the function only returned 4 songs. The returned list stopped at `Track 4`, and `Track 5` was missing.

The failing output showed:

`assert len(songs) == 5`

but the actual length was 4.

**How I found the root cause:**  
I started from the failing playlist tests and traced the feature through the app. The route for viewing songs in a playlist is:

`GET /playlists/<playlist_id>/songs`

That route is handled in `routes/playlists.py`, which calls:

`playlist_service.get_playlist_songs(playlist_id)`

I opened `services/playlist_service.py` and looked at `get_playlist_songs()`. The database query looked correct because it joined `Song` with `playlist_entries`, filtered by the playlist ID, and ordered the songs by `playlist_entries.position`.

That made me check what happened after the query. The moment I knew I found the exact cause was when I saw the return statement:

`return [song.to_dict() for song in songs[:-1]]`

**The root cause:**  
The bug was caused by the slice `songs[:-1]`. In Python, `songs[:-1]` means “return every item except the last one.”

So even though the database query retrieved the songs correctly, the service removed the final song before returning the response. That is why a playlist with 5 songs returned only 4, and why the last song, `Track 5`, never appeared.

**Your fix and side-effect check:**  
I changed the return statement from:

`return [song.to_dict() for song in songs[:-1]]`

to:

`return [song.to_dict() for song in songs]`

This fixes the root cause because the function now returns the full ordered list instead of slicing off the last item.

After making the change, I reran:

`pytest tests/test_playlists.py`

The playlist tests passed, confirming that `get_playlist_songs()` now returns all songs and still preserves the correct playlist order.
