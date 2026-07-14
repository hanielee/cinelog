# PR Response Doc - CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist` to `add_to_watchlist` in `services/watchlist_service.py` and updated the corresponding import and call site in `routes/watchlist/watchlist.py` to match.
**How I verified:** Reviewed the diff to confirm both the function definition and every reference were updated consistently, then committed the change.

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
**What edge case:** `test_remove_from_watchlist_not_present_raises` - removing a film that exists in the database but was never added to the user's watchlist. This is a distinct edge case from Comment 3 (adding a film that doesn't exist at all): it exercises the removal path and confirms `remove_from_watchlist` raises `NotInWatchlistError` instead of silently succeeding or throwing an unrelated database error.
**Why I chose it:** `remove_from_watchlist` is new code with its own failure mode (entry not found vs. film not found), so it needed its own coverage rather than reusing the Comment 3 test's scenario.

## Comment 4 - Default visibility
**My position:**
**Reasoning:**
**Tradeoff acknowledged:**

## Comment 5 - Sort order
**My position:**
**Reasoning:**
**Engagement with reviewer's point:**

## Comment 6 - Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->