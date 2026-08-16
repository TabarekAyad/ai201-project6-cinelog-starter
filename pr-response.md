# PR Response Doc — CineLog Watchlist Feature

## AI Usage
Claude (Claude Code) helped style and format the markdown entries in this PR Response Doc, turning my notes into clean, structured prose.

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
A watchlist reflects intent — films a user is actively thinking about watching. The most recently added film is the one most top-of-mind, and surfacing it first matches how users actually interact with the list. No user opens their watchlist thinking "let me find something alphabetically" — they're more likely asking "what did I just add?", maybe to watch or remove. Date-added descending answers that question immediately. Alphabetical order makes more sense for a search results that can be obtained by implementing a filteration feature in the future, to filter by keyword, rating band, genre, etc. The collection feature already sorts by `date_added.desc()` — aligning the watchlist to the same order keeps the experience consistent across both features. When sorting controls are added in the future, letting users choose between ascending and descending by date-added becomes especially valuable: a user who wants to wathc films they've been wanting to watch for a long time can flip to ascending and prioritize the oldest entries that have been sitting on their list the longest.

**Engagement with reviewer's point:**
The maintainer's preference for date-added is well-founded. The original alphabetical sort doesn't reflect how users actually use a list that grows over time. That said, sort order is ultimately a preference that different users may want to control differently — some may prefer alphabetical, others by genre or rating. The right long-term solution is an explicit sort and filter UI: letting the user and profile visitors sort by title (ascending or descending), filter by genre, rating, or visibility, and so on. Date-added descending is the right default for now, with that richer sorting and sfiltering layer as a natural future addition.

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
<!-- Written at the end — feature overview, design decisions, manual testing steps -->
