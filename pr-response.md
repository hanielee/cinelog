# PR Response Doc - CineLog Watchlist Feature

## AI Usage
I used Claude Code primarily for codebase orientation rather than to draft my design arguments. Specifically:
- Before writing the deduplication check for Comment 2, I had it walk me through what `add_to_collection` and `AlreadyInCollectionError` did in `services/collection_service.py` (including confirming there was no DB-level unique constraint on `WatchlistEntry`), so I understood the existing pattern before adapting it to `add_to_watchlist`.
- Before writing the test for Comment 3, I had it explain the fixture structure in `tests/test_collection.py` (the `app`/`sample_user`/`sample_film` fixtures and how `test_add_to_collection_nonexistent_film_raises` was structured) so my new test in `tests/test_watchlist.py` would follow the same conventions.
- I used it to help execute and verify the `git rebase` workflow for Comment 6, including diagnosing why the rebase silently dropped the `WatchlistEntry` model, and to clean up my commit history into conventional-format commits per CineLog's contribution standards.

My Comment 4 (default visibility) and Comment 5 (sort order) positions were my own reasoning, not AI-drafted; I used the assistant to check my drafts read clearly and to remove stray punctuation, but the underlying arguments and the decision to keep `public=True` and switch to `date_added` sorting were mine.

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
**What conflicted:** Ran `git fetch origin` and `git rebase origin/main`. My `feature/watchlist` branch had already been created on top of `origin/main` (which already includes the UUID migration commit), so the rebase itself reported "Successfully rebased" with nothing to replay, and there was no textual merge conflict for git to flag. However, this masked a real problem: `models.py` on `origin/main` does not define `WatchlistEntry` at all (the watchlist feature was never merged there), so after the rebase my branch's `models.py` no longer had the `WatchlistEntry` class, and `services/watchlist_service.py` still referenced it with docstrings describing `film_id` as an integer, a leftover from before the UUID migration. This broke every watchlist test and would have broken the feature at runtime (`ImportError: cannot import name 'WatchlistEntry'`).
**How I resolved it:** Re-added the `WatchlistEntry` model to `models.py`, using `db.String(36)` for `film_id` (matching the UUID `Film.id` and the pattern already used by `CollectionEntry.film_id`) instead of the old integer type. Updated the stale `film_id (int)` docstrings in `services/watchlist_service.py` and the `Body: { "film_id": <int> }` route docs in `routes/watchlist/watchlist.py` to reflect that film IDs are UUID strings.
**How I verified no conflict remains:** Ran the full test suite (`pytest`) and confirmed all 7 tests pass, including the watchlist tests that exercise `add_to_watchlist`, `remove_from_watchlist`, and `get_watchlist` against the UUID-based `Film` model. Also confirmed with `git log --oneline feature/watchlist ^origin/main` that none of the commits unique to this branch are merge commits (my branch was rebased, not merged, onto main).

![git log --oneline showing linear history with conventional commit messages](docs/git-log-screenshot.png)

## PR Description

### What this feature does
This PR adds a watchlist feature to CineLog, letting a user save films they intend to watch (as distinct from `CollectionEntry`, which tracks films they've already watched and rated). It introduces:

- A `WatchlistEntry` model (`models.py`) with `user_id`, `film_id`, `date_added`, and a `public` flag for visibility.
- `add_to_watchlist(user_id, film_id)` — adds a film to a user's watchlist, raising `FilmNotFoundError` if the film doesn't exist and `AlreadyInWatchlistError` if it's already on the watchlist (no silent duplicates).
- `remove_from_watchlist(user_id, film_id)` — removes a film from the watchlist, raising `NotInWatchlistError` if it isn't present.
- `get_watchlist(user_id)` — returns all of a user's watchlist entries, sorted by `date_added` descending (most recently added first).
- REST endpoints in `routes/watchlist/watchlist.py`:
  - `GET /watchlist/<user_id>` — view a user's watchlist
  - `POST /watchlist/<user_id>/add` — add a film (body: `{ "film_id": "<uuid>" }`)
  - `DELETE /watchlist/<user_id>/remove` — remove a film (body: `{ "film_id": "<uuid>" }`)

### Design decisions

Two decisions in this PR were judgment calls rather than pure bug fixes, and are worth calling out explicitly:

1. **Default visibility: `public=True`.** A watchlist is a statement of intent ("I plan to watch this"), and the feature's whole purpose is social discovery, letting others see what's on someone's radar, so it defaults to visible rather than requiring users to opt in to a setting most would never find. Full reasoning and the acknowledged privacy tradeoff are under Comment 4 above.
2. **Sort order: newest-added first.** `get_watchlist` sorts by `date_added` descending instead of alphabetically by title, because a watchlist is an actively-edited list where users care most about what they just added, not where it falls alphabetically. This also brings it in line with how `get_collection` already sorts. Full reasoning is under Comment 5 above.

Other changes made in response to code review, documented in detail above:
- **Comment 1:** Renamed `save_to_watchlist` to `add_to_watchlist` to match the codebase's `verb_to_noun` naming convention used elsewhere (e.g. `add_to_collection`).
- **Comment 2:** Added a duplicate check to `add_to_watchlist` so adding the same film twice raises `AlreadyInWatchlistError` instead of silently creating a second row (mirrors `add_to_collection`'s existing pattern; `WatchlistEntry` has no DB-level unique constraint, so this check must live in the service layer).
- **Comment 6 (rebase):** Rebasing onto `origin/main` (which had already migrated `Film` IDs from integer to UUID) silently dropped the `WatchlistEntry` model, since main's `models.py` never had it. Re-added the model with a UUID (`db.String(36)`) `film_id` instead of the pre-migration integer type, and updated stale docstrings/route docs to match.
- **Bug found while writing manual test steps:** `POST /watchlist/<user_id>/add` didn't catch `FilmNotFoundError` or `AlreadyInWatchlistError`, so both would have surfaced as an unhandled 500 instead of a 404/409, unlike the equivalent `POST /collection/<user_id>/add` route which already handles both. Added the missing `try`/`except` to match.
- **Visibility toggle:** `add_to_watchlist` now accepts an optional `public` parameter (and `POST /watchlist/<user_id>/add` accepts an optional `"public"` field in the request body), so callers can explicitly mark a watchlist entry private at creation time instead of always getting the model's `public=True` default with no way to override it.

### Manual testing steps
1. Start the app and create a user and a film (e.g. via the existing collection endpoints or directly in the database).
2. `POST /watchlist/<user_id>/add` with `{ "film_id": "<uuid>" }` — expect `201` and the new watchlist entry back.
3. Repeat step 2 with the same `user_id`/`film_id` — expect `409` with an "already in this user's watchlist" error, not a duplicate entry.
4. `POST /watchlist/<user_id>/add` with a `film_id` that doesn't exist — expect `404` with a "no film found" error.
5. `GET /watchlist/<user_id>` — expect the film(s) just added, with the most recently added film listed first.
6. `DELETE /watchlist/<user_id>/remove` with `{ "film_id": "<uuid>" }` for a film on the watchlist — expect `200` and the entry removed (confirm via another `GET`).
7. Repeat step 6 for a film not on the watchlist — expect `404` with a "not on this user's watchlist" error.
8. `POST /watchlist/<user_id>/add` with `{ "film_id": "<uuid>", "public": false }` for a different film — expect `201` and the returned entry to show `"public": false`, instead of the default `true`.
9. Run the automated test suite (`pytest`) — all 9 tests should pass, covering the nonexistent-film case, the remove-not-present case, the newest-first sort order, and both the default-public and explicit-private cases for the visibility toggle.

### A note on commit history
This branch was rebased (not merged) onto `origin/main`; the final `git log --oneline` shows no merge commits and every commit uses conventional format. Two commits (originally `added watchlist model and endpoint` and `fix: update film retrieval method to use db.session.get...`) predate my work and were authored by the original contributor of `feature/watchlist` upstream. I preserved their authorship (the git `Author` field still shows `jamjamgobambam`) but reworded the one non-conventional message (`added watchlist model and endpoint` → `feat: add watchlist model and add/view endpoints`) so the full history is consistently conventional; I did not touch the content of their commits, only the message text. Everything from the rename commit onward is mine.