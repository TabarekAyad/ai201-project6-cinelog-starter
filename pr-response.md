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
Keep `public=False` as the default.

**Reasoning:**
Even on a community platform, visibility should be the user's conscious choice, not an assumption made on their behalf. CineLog's community value
comes from users *choosing* to share — not from sharing happening automatically. A user should control which individual films appear on their public watchlist, which lists are visible at all, and whether their profile is open to everyone or only to mutual followers. Defaulting to `public=True` removes that at the moment the entry is created, before the user has had any chance to decide. A film added impulsively might not be something a user wants broadcast immediately. Furthermore, granular privacy controls — hiding a single entry, making an entire list private, restricting visibility to mutual followers, or locking a profile entirely — are natural candidates for a premium tier.

**Tradeoff acknowledged:**
Users who join a community platform to share and discover films shouldn't have to opt in to every entry being visible. That's a real cost. The `public` field existing on `WatchlistEntry` also suggests the original designers leaned toward visibility being the norm, with privacy as the exception. However, the premium tier argument cuts both ways: if the free tier defaults to private, users get basic privacy for free, which reduces the incentive to pay for granular controls. The more compelling monetization model is the opposite — default to public for free users, and charge for the ability to restrict visibility per entry, per list, per profile, or to mutual followers only. That's the tradeoff: `public=False` as a default is more respectful of the user, but `public=True` as a default is actually the stronger foundation for a paid privacy tier in the future.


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
