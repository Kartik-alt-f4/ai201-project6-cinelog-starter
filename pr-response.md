# PR Response Doc — CineLog Watchlist Feature

## AI Usage
Used Claude Code for codebase orientation (reading `collection_service.py` and `test_collection.py` for the naming/testing patterns before writing watchlist code), running the test suite after each change, and stress-testing the Comment 4 and Comment 5 drafts as an additional auditor before finalizing them. Also used it for organization and hygiene, keeping code comments and this doc's formatting consistent and not for the design reasoning itself, which is mine.

## Comment 1 — Rename
**What I did:** I renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the `verb_to_noun` naming style used across the project (see `CONTRIBUTING.md` and the existing `add_to_collection()` / `remove_from_collection()` pattern).

**How I verified:** I grepped the whole repo for the old name and updated the only call site in `routes/watchlist/watchlist.py`. No leftovers, and the full test suite still passes cleanly.

## Comment 2 — Deduplication
**What I did:** I added an `AlreadyInWatchlistError` and a duplicate check in `add_to_watchlist()`, exactly like how `add_to_collection()` works. It now checks for an existing entry with the same `(user_id, film_id)` before inserting and raises if it finds one. I also updated the route to catch this error and return a 409, so we don’t turn it into a 500.

**How I verified:** Added `test_add_to_watchlist_duplicate_raises` (modeled directly on the collection test). It passes, and you can see only one row gets created.

## Comment 3 — Missing test
**What I did:** I created `tests/test_watchlist.py` with the same fixtures as the collection tests and added the missing test for adding a nonexistent film. While I was at it, I also added the duplicate test and the happy path so we have full coverage like `CONTRIBUTING.md` recommends.

While writing the tests I also discovered (and fixed) a real bug: `get_watchlist()` was calling `.film` on entries, but the relationship didn’t exist on the `Film` model. Added the missing `watchlist_entries` relationship.

**How I verified:** All watchlist tests + full test suite pass.

## Comment 4 — Default visibility
**My position:** I’d like to keep `public=True` as the default for new watchlist entries.

**Reasoning:** Watchlists are the only place in the app with a visibility toggle right now. Collections (which include ratings and viewing history) are always private. This feels intentional — watchlists are meant to be the more social, discovery-oriented part of the app (“what do my friends want to watch?”), while collections stay personal. Adding something to your watchlist also feels lower-stakes than rating a movie you’ve seen.

That said, I get the concern about silent defaults. So I made the `public` flag overridable in `add_to_watchlist()` and made sure `to_dict()` includes it so the frontend can show the current state.

## Comment 5 — Sort order
**My position:** Keep alphabetical as the default for `get_watchlist()`, but add a `?sort=date_added` option so both are available.

**Reasoning:** Collections are a viewing log, so “most recent first” makes sense there. A watchlist is more like a long-term to-do / reference list. When I open my watchlist, I usually want to quickly see if something is already on it or scan by title — alphabetical works better for that, especially once the list gets longer.

I added the sort parameter so we can support the “recently added” view too without forcing it as the default. The existing behavior stays the same unless you ask for the other sort.

## Comment 6 — Rebase
**What conflicted:** After rebasing onto main, I hit two issues:

1. A normal merge conflict in `.gitignore` (both branches added entries).
2. A sneaky silent conflict in `models.py` — main had removed the entire `WatchlistEntry` class during the UUID migration (since the feature hadn’t merged yet). My commits replayed cleanly, but suddenly nothing importing `WatchlistEntry` worked.

**How I resolved it:** Merged the `.gitignore` entries by hand. Re-added `WatchlistEntry` with the new UUID `film_id` type, and updated all the related integer-ID assumptions (docstrings, route examples, test fake IDs, etc.).

**How I verified:** Clean rebase, all tests green (including a full end-to-end smoke test through the Flask test client with UUIDs).

## Stretch Features

**Remove from watchlist:** Added `remove_from_watchlist()` and the `DELETE /watchlist/<user_id>/remove` endpoint, following the exact same pattern as collections. Includes proper `NotInWatchlistError` handling and tests.

**Extra test:** Added `test_add_to_watchlist_same_film_different_users` to make sure the duplicate check is correctly scoped to `(user_id, film_id)` and not global.

**Visibility toggle:** You can now pass `public` in the request body when adding to a watchlist (defaults to `True`). Added tests for both the default and explicit `false` cases.

## PR Description

**What this feature does:** Adds a watchlist to CineLog — a list of films a user wants to watch, separate from their collection (films already watched and rated). Users can add a film to their watchlist (with an optional `public` visibility flag, defaulting to public), view their watchlist sorted alphabetically or by date added, and remove a film from their watchlist.

**AI usage disclosure:** Used Claude Code for codebase orientation, running tests, and code/doc organization and hygiene. Full breakdown in the "AI Usage" section of `pr-response.md`. Design reasoning in Comments 4 and 5 is my own.

**API:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/watchlist/<user_id>` | Return the user's watchlist. Supports `?sort=alphabetical` (default) or `?sort=date_added`. |
| POST | `/watchlist/<user_id>/add` | Add a film. Body: `{ "film_id": "<uuid>", "public": true }` (`public` optional, defaults to `true`). |
| DELETE | `/watchlist/<user_id>/remove` | Remove a film. Body: `{ "film_id": "<uuid>" }`. |

**Design decisions:**
- **Default visibility (`public=True`):** Kept the existing default. `WatchlistEntry` is the only model in CineLog with a visibility flag at all — `CollectionEntry` has none — which signals the watchlist is meant to be the app's shareable/discovery surface, while viewing history and ratings stay unconditionally private. Watchlist entries are also lower-stakes ("want to watch") than collection entries ("watched and rated"). The tradeoff — that visibility isn't yet surfaced anywhere in the UI, so users can't see or reason about it today — is mitigated by exposing `public` as an explicit, overridable parameter on `add_to_watchlist()` rather than a silent, fixed default. Full reasoning in Comment 4 above.
- **Sort order:** Default is alphabetical by title, with an optional `?sort=date_added` for newest-first. A watchlist is a reference list users scan repeatedly ("is X on here already?"), unlike the collection, which is an activity log where "what did I just watch" is the natural question — that's why `get_collection()` correctly defaults to newest-first while `get_watchlist()` doesn't. Rather than pick one and drop the other, both orders are available. Full reasoning in Comment 5 above.

**How to manually test end-to-end:**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py   # runs on http://127.0.0.1:5000, cinelog.db under instance/
```
Seed a user and film first (there's no film-creation endpoint — films are seeded data), e.g. via a Python shell:
```python
from app import create_app, db
from models import User, Film
app = create_app()
with app.app_context():
    u = User(username="alice", email="alice@example.com")
    f = Film(title="Arrival", year=2016, genre="Sci-Fi")
    db.session.add_all([u, f]); db.session.commit()
    print(u.id, f.id)
```
Then, with the server running:
```bash
# Add to watchlist (defaults to public)
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" -d '{"film_id": "<film_id>"}'
# -> 201, {"public": true, ...}

# Add the same film again -> 409 AlreadyInWatchlistError
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" -d '{"film_id": "<film_id>"}'

# Add with a nonexistent film_id -> 404 FilmNotFoundError
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'

# View watchlist, alphabetical (default) vs. date-added
curl http://127.0.0.1:5000/watchlist/<user_id>
curl "http://127.0.0.1:5000/watchlist/<user_id>?sort=date_added"

# Add a second entry as private
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" -d '{"film_id": "<film2_id>", "public": false}'

# Remove a film -> 200; remove it again -> 404 NotInWatchlistError
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" -d '{"film_id": "<film_id>"}'
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" -d '{"film_id": "<film_id>"}'
```
All of the above was also verified programmatically end-to-end via Flask's test client (see Comment 6) and via the automated suite: `pytest tests/ -v` (14 passed).

## Commit History
`git log --oneline` on `feature/watchlist` (relative to `main`) — 10 commits, all conventional format, no merge commits:

![alt text](image.png)

```
cca102b (HEAD -> feature/watchlist, origin/feature/watchlist) docs: add pr-response.md with review responses and design decisions
6764366 fix: restore WatchlistEntry model with UUID film_id after rebase on main
10a0058 feat: add public visibility toggle param to add_to_watchlist
a84b8ab feat: add remove_from_watchlist() and DELETE endpoint
87cc004 feat: add sort query param to watchlist endpoint (alphabetical default, date_added option)
5f4df97 fix: add missing Film relationship on WatchlistEntry
295ae08 test: add watchlist tests for happy path, duplicate, and nonexistent film cases
6d51e2a fix: add deduplication check to prevent duplicate watchlist entries
7ed0ce0 fix: rename save_to_watchlist to add_to_watchlist per naming convention
b17ef53 fix: update film retrieval method to use db.session.get in collection and watchlist services
40a177d feat: add watchlist service and endpoints
bbe206c (upstream/main, upstream/HEAD, origin/main, origin/HEAD, main) Merge pull request #2 from ascherj/chore/add-gitignore
718a9a8 chore: add .gitignore for generated files
07ca580 refactor: migrate film IDs from integer to UUID
014ae54 feat: initial CineLog API with film collection feature
```

<!-- TODO before submitting: replace this text block with an actual screenshot of `git log --oneline` per the assignment's checkpoint requirement. -->
