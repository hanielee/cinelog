# PR Response Doc - CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 - Rename
**What I did:** Renamed `save_to_watchlist` to `add_to_watchlist` in `services/watchlist_service.py` and updated the corresponding import and call site in `routes/watchlist/watchlist.py` to match.
**How I verified:** After making the rename, I used VS Code's codebase-wide search for `save_to_watchlist` to confirm no references to the old name were left anywhere (imports, calls, tests, docs). The search returned no matches. I also reviewed the diff directly to confirm the two known call sites (the function definition and the route's import/call in `routes/watchlist/watchlist.py`) were updated consistently, then committed the change.

## Comment 2 - Deduplication
**What I did:** Added an `AlreadyInWatchlistError` exception and a duplicate check inside `add_to_watchlist`, mirroring the existing pattern in `add_to_collection` (`services/collection_service.py`). Before creating a new `WatchlistEntry`, the function now queries for an existing entry with the same `user_id` and `film_id` and raises `AlreadyInWatchlistError` if one is found, instead of silently inserting a second row.
**How I verified:** Confirmed `WatchlistEntry` has no unique constraint on `(user_id, film_id)` in `models.py`, so the dedup check has to live in the service layer. Reviewed the query logic against the equivalent check in `add_to_collection` to confirm it follows the same pattern, then committed the change.

## Comment 3 - Missing test
**What I did:** Created `tests/test_watchlist.py` with a test for `add_to_watchlist`, following the same fixture and assertion structure as `test_add_to_collection_nonexistent_film_raises` in `tests/test_collection.py`. The new test, `test_add_to_watchlist_nonexistent_film_raises`, uses the `app` and `sample_user` fixtures and asserts that calling `add_to_watchlist` with a film_id that doesn't exist raises `FilmNotFoundError`.
**How I verified:** Ran the test with pytest and confirmed it passes (1 passed).

## Bonus - remove_from_watchlist()
**What I did:** Added `remove_from_watchlist(user_id, film_id)` to `services/watchlist_service.py`, following the same pattern as `remove_from_collection` in `services/collection_service.py`. It looks up the `WatchlistEntry` for the given user and film, raises a new `NotInWatchlistError` if no entry is found, otherwise deletes it and returns `True`. Also added the corresponding `DELETE /watchlist/<user_id>/remove` route in `routes/watchlist/watchlist.py`, mirroring `remove_film` in `routes/collection.py` (returns 404 with an error message on `NotInWatchlistError`).
**How I verified:** Ran the full test suite to confirm nothing broke, and added `test_remove_from_watchlist_not_present_raises` (see below) which passes.

## Bonus - Second test
**What edge case:** `test_remove_from_watchlist_not_present_raises`, removing a film that exists in the database but was never added to the user's watchlist. This is a distinct edge case from Comment 3 (adding a film that doesn't exist at all): it exercises the removal path and confirms `remove_from_watchlist` raises `NotInWatchlistError` instead of silently succeeding or throwing an unrelated database error.
**Why I chose it:** `remove_from_watchlist` is new code with its own failure mode (entry not found vs. film not found), so it needed its own coverage rather than reusing the Comment 3 test's scenario.

## Comment 4 - Default visibility
**My position:** Keep `public=True` as the default for `WatchlistEntry`.
**Reasoning:** A watchlist in CineLog is a statement of intent ("I plan to watch this"), not a viewing history or a rating. It's the one piece of user data in this schema that has a `public` field at all (`CollectionEntry`, which tracks what a user has already watched and rated, has no visibility field and is implicitly private). That asymmetry is intentional: the watchlist is the feature meant to drive social discovery, letting other users see "what's on deck" for people they follow, which is what makes recommendations and shared taste-matching possible in a film-logging app like this. If watchlists defaulted to private, the feature would mostly sit unused for the majority of users who never touch a settings toggle, undercutting the entire reason the `public` field exists on this model and not on `CollectionEntry`.
**Tradeoff acknowledged:** A private-by-default watchlist would better protect users from unintentionally exposing niche, in-progress, or embarrassing viewing interests before they've thought about who can see them. This is the stronger option for privacy-by-default. I'm choosing public anyway because the watchlist's entire product purpose (unlike the collection, which is private by design) is to be seen by others; a private default would neutralize that purpose for most users by relying on an opt-in most people won't take. To mitigate the privacy downside, per-entry toggling to `public=False` remains available for users who want to keep specific titles hidden.

## Comment 5 - Sort order
**My position:** Changed `get_watchlist` to sort by `date_added` descending (most recently added first), replacing the previous alphabetical-by-title sort.
**Reasoning:** A watchlist is a working, actively-edited list, not a static reference the way a shelf of already-watched films might be. Users are adding to it in the moment (e.g. after a friend's recommendation or a trailer), and the thing they'll want to check first is "what did I just add," not "where does this fall in the alphabet." Alphabetical order also actively hides that recency signal: a title starting with "A" added seconds ago and a title added a year ago sit side by side with no indication of which is newer. Sorting by `date_added` descending surfaces the most contextually relevant items (whatever prompted the user to add something recently) at the top, which matches how the equivalent `get_collection` function already sorts (newest-first), so the two features now behave consistently.
**Engagement with reviewer's point:** I agree with the reviewer's read on user behavior; most users treat "recently added" as the natural default view of a running list, and I don't think alphabetical serves a use case that outweighs that here (alphabetical would matter more for a large, browsable reference list, which a personal watchlist isn't). I implemented the change in `services/watchlist_service.py` and added `test_get_watchlist_returns_newest_first` (modeled after `test_get_collection_returns_newest_first` in `tests/test_collection.py`) to lock in the new ordering as expected behavior going forward.

## Comment 6 - Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->