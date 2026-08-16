# PR Response Doc — CineLog Watchlist Feature

## AI Usage
Claude (Claude Code) helped style and format the markdown entries in this PR Response Doc, turning my notes into clean, structured prose in formal English. Claude also helped correct Comment 4 after I caught that the reasoning section was arguing against the stated position — the inconsistency was identified and the section was rewritten to align the reasoning with the `public=True` decision.

## Comment 1 — Rename

**What I did:**
Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` and updated the import and call site in `routes/watchlist/watchlist.py`. Used VSCode's find-and-replace across the project to locate every occurrence, then visually confirmed each replacement before accepting it.

**How I verified:**
Ran `pytest tests/ -v` after the rename — all 5 tests passed, confirming no call site was missed and the rename didn't break existing behavior.

## Comment 2 — Deduplication

**What I did:**
Read `add_to_collection()` in `services/collection_service.py` to understand the deduplication pattern. Added a `AlreadyInWatchlistError` exception class to `services/watchlist_service.py`, then added a `WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()`check inside `add_to_watchlist()` — raising `AlreadyInWatchlistError` if an entry already exists, identical in structure to how `add_to_collection()` raises `AlreadyInCollectionError`.

**How I verified:**
Ran `pytest tests/ -v` — all 5 tests passed, confirming the deduplication guard didn't break the existing film-not-found path or any collection tests.

## Comment 3 — Missing test

**What I did:**
Read `tests/test_collection.py` to understand the fixture and assertion pattern. Copied the `app` and `sample_user` fixtures into a new file
`tests/test_watchlist.py` — intentionally excluded `sample_film` because the test's purpose is to verify behavior when the film does not exist. Modeled `test_add_to_watchlist_nonexistent_film_raises()` directly on `test_add_to_collection_nonexistent_film_raises()`, using the same `pytest.raises(FilmNotFoundError)` assertion structure with a fake UUID `"00000000-0000-0000-0000-000000000000"`.

**How I verified:**
Ran `pytest tests/test_watchlist.py -v` — 1 test collected and passed. Then ran `pytest tests/ -v` to confirm all 5 tests pass and nothing in the collection suite was affected.

## Comment 4 — Default visibility
**My position:**
Keep `public=True` as the default.

**Reasoning:**
CineLog is a community platform — the social layer is the point, not an add-on. Defaulting to `public=True` optimizes for that: watchlists are visible, users discover each other's tastes, and the community aspect functions as intended out of the box. It also sets up the right monetization model for the future: if the free tier is public by default, granular privacy controls — hiding a single entry, making an entire list private, restricting visibility to mutual followers, or locking a profile entirely — become a meaningful premium feature. Defaulting to private would give that control away for free and weaken the case for a paid tier.

**Tradeoff acknowledged:**
`public=True` by default is not right for every user. Some users need privacy — they may not want a film they added impulsively to be immediately visible, or they may want to share their list only with people they follow. That's a real and valid concern. The answer isn't to flip the default, but to build the controls: per-entry visibility, per-list visibility, profile privacy, and follower-only access. These belong in a premium tier that respects those users without making the community platform opt-in for everyone by default.


## Comment 5 — Sort order
**My position:**
Switch to date-added descending (most recently added first), agreeing with the maintainer's preference.

**Reasoning:**
A watchlist reflects intent — films a user is actively thinking about watching. The most recently added film is the one most top-of-mind, and surfacing it first matches how users actually interact with the list. No user opens their watchlist thinking "let me find something alphabetically" — they're more likely asking "what did I just add?", maybe to watch or remove. Date-added descending answers that question immediately. Alphabetical order makes more sense for a search results that can be obtained by implementing a filteration feature in the future, to filter by keyword, rating band, genre, etc. The collection feature already sorts by `date_added.desc()` — aligning the watchlist to the same order keeps the experience consistent across both features. When sorting controls are added in the future, letting users choose between ascending and descending by date-added becomes especially valuable: a user who wants to watch films they've been wanting to watch for a long time can flip to ascending and prioritize the oldest entries that have been sitting on their list the longest.

**Engagement with reviewer's point:**
The maintainer's preference for date-added is well-founded. The original alphabetical sort doesn't reflect how users actually use a list that grows over time. That said, sort order is ultimately a preference that different users may want to control differently — some may prefer alphabetical, others by genre or rating. The right long-term solution is an explicit sort and filter UI: letting the user and profile visitors sort by title (ascending or descending), filter by genre, rating, or visibility, and so on. Date-added descending is the right default for now, with that richer sorting and filtering layer as a natural future addition.

## Comment 6 — Rebase
**What conflicted:**
`models.py` — both `main` and `feature/watchlist` added a `WatchlistEntry`model, but with different `film_id` column types. Main used `db.String(36)` (UUID) after the refactor; the feature branch used `db.Integer`. `Film.id` and `CollectionEntry.film_id` did not conflict because only main changed those lines — the feature branch never touched them, so git auto-merged them cleanly.

**How I resolved it:**
Opened `models.py` during the rebase pause, located the conflict markers in the `WatchlistEntry` model, and kept main's `db.String(36)` for `film_id`. Staged the resolved file with `git add models.py` and continued with `git rebase --continue`.

**How I verified no conflict remains:**
Ran `git log --oneline --merges` — no output, confirming no merge commits
exist in the branch history. Ran `git log --oneline` to confirm all feature
commits are stacked cleanly on top of main's UUID refactor commit
(`57ec3f9`). Ran `pytest tests/ -v` to confirm all 5 tests still pass after
the rebase.

## Git Log Screenshot

![git log --oneline](git_log_oneline.png)

## PR Description

### What this PR does

Adds a watchlist feature to CineLog — a personal list of films a user wants to watch in the future, separate from their collection of already-watched films.

**New endpoints:**
- `GET /watchlist/<user_id>` — returns the user's watchlist, sorted by date added (most recently added first)
- `POST /watchlist/<user_id>/add` — adds a film to the watchlist; requires `film_id` (UUID) in the JSON body

**New model:** `WatchlistEntry` with `user_id`, `film_id`, `date_added`, and `public` fields.

**Guards:** `add_to_watchlist()` raises `FilmNotFoundError` for unknown films and `AlreadyInWatchlistError` for duplicates, following the same pattern as `add_to_collection()`.

---

### Design Decisions

**Visibility default (`public=True`):** Watchlist entries default to public. CineLog is a community platform — sharing is the core value. Defaulting to public means the community aspect works out of the box. It also supports a future premium tier: granular privacy controls (per entry, per list, per profile, follower-only) become a meaningful paid feature when the free tier is public by default. Users who need privacy will be served by those controls, not by flipping the default for everyone.

**Sort order (date-added descending):** `get_watchlist()` returns films sorted by most recently added first. This matches how users actually use a personal queue — the most recently added film is the most top-of-mind. Future sort and filter controls (ascending, by genre, by rating) can be layered on top of this default.

---

### Manual Testing

Seed the database: run `python seed.py` (prints the demo `user_id`), then `python app.py`.

**Get film IDs** — `curl http://127.0.0.1:5000/films` — copy a `film_id` UUID from the response.

**Add a film** — `curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add -H "Content-Type: application/json" -d '{"film_id": "<film_id>"}'` — expected: 201 with WatchlistEntry JSON.

**View the watchlist** — `curl http://127.0.0.1:5000/watchlist/<user_id>` — expected: 200, newest film first.

**Duplicate guard** — repeat the add request with the same `film_id` — expected: 500 (AlreadyInWatchlistError).

**Nonexistent film** — use `film_id` `00000000-0000-0000-0000-000000000000` — expected: 500 (FilmNotFoundError).

**Test suite** — `pytest tests/ -v` — expected: 5 passed.
