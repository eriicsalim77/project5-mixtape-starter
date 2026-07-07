## AI usage

Used Claude Code inside VS Code for this project. Three specific ways it helped:

### 1. Codebase orientation

Before writing the codebase map, I had it read every file in routes/ and services/, plus app.py and models.py, and summarize what each file does and how requests flow through them. It also flagged three things on its own while reading: the songs[:-1] slice in get_playlist_songs() that contradicts its own docstring, the weekday()==6 special case in the streak logic, and rate_song() not notifying while add_to_playlist() does. I didn't take that at face value, I checked its claims against the actual code myself before trusting any of it. Two of those three turned into real bugs later.

### 2. Bug reproduction

For each bug I had it search the repo first for real issue descriptions instead of guessing (README, ISSUES.md, docs/, grep for keywords), and it told me straight when no full description existed anywhere. Then it proposed a reproduction grounded in the actual code and ran it for real, curl against a live flask server or an isolated python script matching the test fixtures. The moment that mattered most: it tried to reproduce Issue #3 (duplicate search results), found the sql join still fans out to 3 rows, but sqlalchemy 2.0's automatic dedup collapses it before search_songs() returns, so all 5 search tests passed. It stopped and told me the bug didn't reproduce instead of fixing something that wasn't broken. I swapped in Issue #4 after that.

### 3. Bug fixes and RCAs

For each confirmed bug, it read the exact function, found the one line or condition causing it, made the smallest possible change, then grepped the whole codebase for other callers or the same bug pattern so the fix wouldn't miss something coded around the bug. It re-ran the repro and the full test suite after each fix, then drafted the RCA in my voice for me to read before touching submission.md. I reviewed every diff before it committed anything.

### Where I verified or overrode

- Issue #5: read the one-line diff (songs[:-1] to songs) myself, easy to eyeball, approved as is.
- Issue #1: picked this one to do next myself and checked the before/after streak numbers matched what the fix should do before saying commit.
- Issue #4: made the call to swap Issue #3 out for #4 after it flagged the phantom bug, and read the generated notification text before approving.

## Codebase map

### File responsibilities

`app.py` builds the flask app, hooks up the db, registers the four blueprints under their url prefixes, and creates the tables on startup.

`models.py` has every sqlalchemy model (User, Tag, Song, ListeningEvent, Rating, Playlist, Notification) plus the three many-to-many tables (friendships, song_tags, playlist_entries). Each model has a `to_dict()` for serialization, nothing else.

`routes/songs.py` handles search, single song lookup, rating a song, logging a listen.

`routes/playlists.py` handles creating a playlist, fetching one, fetching its songs, adding a song to it.

`routes/users.py` handles fetching a user, their streak, and their notifications (list + mark read).

`routes/feed.py` handles the two feed endpoints: who your friends are listening to right now, and the general activity feed.

`services/search_service.py` does the song search (title/artist match) and single song fetch.

`services/playlist_service.py` does playlist creation, metadata fetch, ordered song fetch, and fetching a user's playlists.

`services/notification_service.py` creates notifications, handles adding a song to a playlist (and notifying the original sharer), handles rating a song, and handles fetching/marking notifications.

`services/streak_service.py` records listening events and updates a user's streak based on consecutive-day logic.

`services/feed_service.py` builds the "listening now" and activity feeds from friends' listening events.

### Request flow

Routes are thin. Each one pulls params off the request, calls exactly one service function, and either jsonifies the result or catches a `ValueError` and turns it into a 400/404. No business logic lives in routes.

Services own all the logic and talk to the db directly through `db.session`. They raise plain `ValueError` for anything the route layer should turn into an error response — not found, bad input, etc.

Models are just schema + `to_dict()`. No queries, no logic, nothing beyond defining columns and relationships.

So a request like `POST /playlists/<id>/songs` goes: `routes/playlists.py` reads `song_id`/`added_by` from the body → calls `services/notification_service.add_to_playlist()` → that function loads the Song/User/Playlist rows, mutates `playlist.songs`, commits, and fires off a notification via `create_notification()`. The route never touches the db itself.

Blueprints are registered in `app.py` with their prefixes: `songs_bp` → `/songs`, `playlists_bp` → `/playlists`, `users_bp` → `/users`, `feed_bp` → `/feed`.

### Things worth double-checking

`playlist_service.get_playlist_songs()` returns `songs[:-1]` — it drops the last song in the playlist. The docstring right above it says "this function returns all songs in the playlist," which contradicts the slice. Looks like a bug.

`streak_service.update_listening_streak()` has a special case: if exactly one day has passed but today is Sunday (`weekday() == 6`), the streak does not increment, it just falls through without updating `listening_streak` (though `last_listened_at` still gets bumped). Worth checking if this is an intentional business rule or a leftover bug.

`rate_song()` in `notification_service.py` never creates a notification, while `add_to_playlist()` does. Might be intentional (nobody's watching a rating happen) but worth confirming since both live in the same "notification" service.

All ids are uuid strings, not incrementing ints. If you're testing endpoints by hand with curl, you need to query the db for real ids first — `1`, `2`, etc. won't exist.

## Bug reproduction

### Issue #1 — Listening streak resets on Sunday
Steps: called update_listening_streak() with a Saturday listen then a Sunday listen (consecutive days).
Observed: streak stayed at 1 instead of going to 2. the weekday()==6 check skips the increment specifically on Sundays.

### Issue #4 — Rating a song produces no notification
Steps: rated a friend's song via POST /songs/<id>/rate, checked their notifications before and after. compared against add_to_playlist(), which does notify.
Observed: rating saved fine but notification count stayed at 0. create_notification() is only ever called from add_to_playlist() — rate_song() never wires it in at all, not a typo, just a missing step.

### Issue #5 — Last song missing from playlist
Steps: checked the playlist_entries table directly for a 7-song playlist, then hit GET /playlists/<id>/songs on the live app.
Observed: db has 7 rows, api returned count: 6 and dropped the last one (position 7, "Free Throws"). songs[:-1] slice in get_playlist_songs() is chopping off the last song every time.

## Adjacent issues noticed

While reproducing Issue #4, calling add_to_playlist() on a fresh song hit a separate crash: `playlist.songs.append(song)` doesn't set the `position` column, which is NOT NULL on `playlist_entries` — not fixing it, just noting it's there.
