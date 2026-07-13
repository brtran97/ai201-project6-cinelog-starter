# PR Response Doc — CineLog Watchlist Feature

[screenshot](https://drive.google.com/file/d/1lsqUe1CjmYUJHXEUTj9bMVIV5nyva5Ac/view?usp=sharing) 
## AI Usage
**Codebase orientation (primary use).** Before reading the review comments, I
used an AI assistant to orient myself in an unfamiliar codebase. I had it
summarize `models.py`, `services/collection_service.py`, and
`tests/test_collection.py` — specifically: the project's `verb_to_noun` naming
convention, how `add_to_collection()` performs its deduplication check and what
it raises on a duplicate, and the fixture/assertion structure the existing tests
follow. I verified every summary against the actual code before relying on it
(for example, confirming that `add_to_collection()` checks
`filter_by(user_id, film_id).first()` and raises `AlreadyInCollectionError`).
This is what let me follow the existing patterns for Comments 1–3 instead of
inventing my own.

**Stress-testing my design argument (Comment 4).** After I wrote my own draft
position (keep `public=True`), I asked the AI to act as a devil's advocate —
"what counterargument would a careful reviewer raise, and what tradeoff am I not
acknowledging?" It surfaced the privacy-by-default / consent argument and pointed
out that the `public` flag is currently dormant (`get_watchlist()` never filters
on it). I revised my response to engage the consent tradeoff directly instead of
dismissing it. The position itself and the CineLog-specific reasoning (watchlist
as the community discovery surface, `CollectionEntry` having no `public` field)
are my own — the AI only pressure-tested them.

**Hygiene.** I also used AI to check that my commit messages followed the
conventional-commits format and to help draft these response entries from
decisions I had already made, all of which I reviewed and edited.

## Comment 1 — Rename `save_to_watchlist()` → `add_to_watchlist()`
**What I did:**
Renamed the function `save_to_watchlist()` to `add_to_watchlist()` in
`services/watchlist_service.py` to match the project's `verb_to_noun` naming
convention (the same pattern as `add_to_collection()` in
`services/collection_service.py`).

**How I found all call sites:**
I ran a project-wide search using find all references,
rather than relying on a single-file edit. That surfaced three references:
1. The definition in `services/watchlist_service.py`.
2. The import in `routes/watchlist/watchlist.py`.
3. The call inside the `add_film()` handler in `routes/watchlist/watchlist.py`.
I updated all three.

**How I verified:**
Re-ran the same grep afterward and confirmed zero remaining `save_to_watchlist`
references, and confirmed three `add_to_watchlist` references in their place.
`pytest tests/ -v` still passes (4/4).

## Comment 2 — Deduplication
**What I did:**
Added a deduplication check to `add_to_watchlist()` in
`services/watchlist_service.py`, modeled directly on `add_to_collection()` in
`services/collection_service.py`. Before creating a new `WatchlistEntry`, the
function now queries for an existing entry with the same `user_id` and
`film_id`:

```python
existing = WatchlistEntry.query.filter_by(
    user_id=user_id, film_id=film_id
).first()
if existing:
    raise AlreadyInWatchlistError(
        f"Film '{film_id}' is already in this user's watchlist"
    )
```

**What happens on a duplicate:** instead of silently inserting a second row,
the function raises `AlreadyInWatchlistError`. I placed the check *after* the
`FilmNotFoundError` guard and *before* the insert, so a nonexistent film is
still reported as "not found" rather than "duplicate."

**Exception design decision:** I reused `FilmNotFoundError` (imported from
`collection_service`) because "this film doesn't exist in the database" is a
list-agnostic condition — it means the same thing for a collection or a
watchlist. But I defined a *new* `AlreadyInWatchlistError` rather than reuse
`AlreadyInCollectionError`, because the duplicate condition and its message are
specific to the watchlist. Reusing the collection error would have produced a
misleading message ("already in this user's collection") and made the two lists
indistinguishable at the route layer. This mirrors how `collection_service`
defines its *own* `AlreadyInCollectionError`.

**Route handling:** I also wrapped the `add_to_watchlist()` call in
`routes/watchlist/watchlist.py` in a `try/except` (the route previously caught
nothing), mapping `FilmNotFoundError` → `404` and `AlreadyInWatchlistError` →
`409 Conflict` — the same status the collection route uses for its duplicate
case.

**Where I looked before implementing:**
I read `add_to_collection()` in `services/collection_service.py` (the dedup
check on lines 47–53) and the collection route's error handling in
`routes/collection.py` (lines 42–52), and followed both patterns.

**How I verified:**
`pytest tests/ -v` passes (4/4) after the change, and both the service and route
modules import cleanly. The required test for Comment 3 covers the nonexistent-
film path; a dedicated duplicate test (asserting a second `add_to_watchlist()`
raises `AlreadyInWatchlistError` and that only one row exists) is a natural
candidate for the optional second test.

## Comment 3 — Missing test
**What I did:**
Created a new test file `tests/test_watchlist.py` and added
`test_add_to_watchlist_nonexistent_film_raises`, which asserts that calling
`add_to_watchlist()` with a `film_id` that does not exist in the database
raises `FilmNotFoundError` (rather than silently proceeding or throwing a raw
database integrity error).

**Which test I modeled it after:**
I modeled it directly on `test_add_to_collection_nonexistent_film_raises` in
`tests/test_collection.py` — the reviewer pointed to that file as the pattern.
I reused the same three fixtures (`app` with an in-memory SQLite database,
`sample_user`, `sample_film`) and the same assertion structure
(`with pytest.raises(FilmNotFoundError):`). Like the collection test, mine takes
only `(app, sample_user)` — a nonexistent-film test intentionally does *not*
create a real film, since the whole point is that the film is missing. I used a
UUID-style fake id (`"00000000-0000-0000-0000-000000000000"`), which matches the
collection test and stays valid after the Comment 6 UUID migration.

**How I verified:**
Ran `pytest tests/test_watchlist.py -v` (1 passed) and the full suite
`pytest tests/ -v` (5 passed) to confirm the new test passes and nothing else
regressed.

## Comment 4 — Default visibility (`public=True`)
**My position:**
Keep the default as `public=True`.

**Reasoning:**
CineLog is a community film-tracking app, so its value comes from members being
able to see what others are watching and planning to watch. A watchlist is the
natural place that discovery happens. The current data model already
reflects this split: `CollectionEntry` (films a user has actually watched and
rated) has no `public` field at all, so a user's rated history stays private,
while only `WatchlistEntry` carries a visibility flag. Defaulting the watchlist
to public makes that design coherent the "want to watch" list is
the shared, discovery-facing layer, and the more revealing record of what you've
actually seen and how you rated it stays yours. A "want to watch" list also
generally exposes less than a full rated history.

In the current state: the `public` flag is effectively dormant
right now `get_watchlist()` returns all of a user's entries without filtering
on it, and there's no endpoint that surfaces other users' public watchlists yet.
So choosing the default now is really about setting the intended policy
direction for when discovery/filtering ships, not about exposing data
immediately.

**Tradeoff acknowledged:**
The real cost of a public default is consent: most users never change defaults,
and a watchlist can reveal taste and intent that some people consider sensitive.
I'm not treating "they can change it later" as a full defense, once a list has
been visible it may already have been seen, so exposure isn't fully reversible.
The alternative, defaulting to private, optimizes for that safety and puts
sharing behind an explicit opt-in. I still think public is the better default
*for CineLog specifically*, because the whole point of the platform is shared
discovery and the more-sensitive watched history is already private-only — but
users who want a private watchlist should be able to set one explicitly (the
`public` parameter is what gives them that control).

## Comment 5 — Sort order (date-added vs. alphabetical)
**My position:**
I agree with the maintainer and changed the default to date-added (newest
first). In `get_watchlist()` I switched `.order_by(Film.title.asc())` to
`.order_by(WatchlistEntry.date_added.desc())`.

**Reasoning:**
Users don't treat a watchlist as a lookup table for finding one specific movie.
They treat it as a queue or backlog. The films added most recently are the ones
they have current interest in, and the older entries toward the bottom are films
they may have half-forgotten or have been meaning to watch but haven't had time
for. Sorting newest-first puts the "what do I want to watch right now" items up
top, which is what someone actually opens their watchlist to decide.

This change also makes the watchlist consistent with the collection:
`get_collection()` already sorts by `date_added.desc()`. Matching it means both
lists behave the same way for the user (one mental model) and use the same
ordering pattern in the code.

**Engagement with reviewer's point:**
The maintainer's point, "most users want to see what they added recently" makes sense for a watchlist, and my queue/backlog reasoning is why I think so. I did weigh what alphabetical optimizes for: finding a specific title you know you saved in a long list. I decided that's the less common way people use a watchlist (that's more of a search/lookup behavior), so it shouldn't drive the default. If lookup in long watchlists becomes a real need later, an optional `?sort=title` query parameter could add it back without changing the default which I could consider as another feature.

## Comment 6 — Rebase on updated `main` (UUID migration)
**What conflicted:**
I fetched `origin/main` and ran `git rebase origin/main`. There were two things
to resolve:

1. **`.gitignore` (a real add/add conflict).** Both my branch and `main` had
   independently added a `.gitignore`, so git stopped with conflict markers.
2. **The `WatchlistEntry` model / UUID migration (a semantic break, not a text
   conflict).** The refactor on `main` migrated film IDs from integer to UUID
   (`Film.id` and `CollectionEntry.film_id` became `String(36)`) *and* removed
   the `WatchlistEntry` model. Because none of my branch commits had ever
   modified `models.py` (the model was inherited from the initial commit), the
   rebase silently kept main's `models.py` — so after the rebase `WatchlistEntry`
   was gone entirely. Git did **not** flag this as a conflict; it surfaced as
   `ImportError: cannot import name 'WatchlistEntry' from 'models'` and the
   watchlist tests failing on collection.

**How I resolved it:**
1. **`.gitignore`:** merged both sides into a single file (the union of the
   lines) — keeping main's `.pytest_cache/` and my `project.md` / `rubric.md`
   entries — removed the markers, `git add .gitignore`, `git rebase --continue`.
2. **Watchlist model:** re-added the `WatchlistEntry` class to `models.py`, with
   `film_id` changed from `db.Integer` to `db.String(36)` so it matches the new
   UUID `Film.id` (its `user_id`/`id` were already `String(36)`). I also updated
   the now-stale docstrings that described `film_id` as an integer: `film_id
   (int)` → `film_id (str): UUID of the film` in
   `services/watchlist_service.py`, and `Body: { "film_id": <int> }` → `<uuid>`
   in `routes/watchlist/watchlist.py`. I committed this as a single `fix:` commit
   (`fix: restore WatchlistEntry model with UUID film_id after main refactor`).

**How I verified no conflict remains:**
- `pytest tests/ -v` is back to green (5/5) — the watchlist test uses a UUID-style
  `film_id`, so it exercises the migrated type.
- Grepped the codebase for leftover conflict markers (`<<<<<<<` / `>>>>>>>`) and
  for stale integer references (`film_id (int)`, `pre-refactor`) — none remain.
- `git log --graph --oneline origin/main..HEAD` shows a linear history with no
  "Merge branch" commits, and `git merge-base --is-ancestor origin/main HEAD`
  confirms my branch sits directly on top of the updated `main`.

**Safety note (process):** before rebasing I created a `backup/pre-rebase`
branch so I could recover with `git reset --hard backup/pre-rebase` if the
history rewrite went wrong.

## PR Description

### What this feature does
This PR adds a **watchlist** so a user can save films they want to watch later
(distinct from the collection, which is films they've already watched and rated).
It adds:
- a `WatchlistEntry` model (`user_id`, `film_id`, `date_added`, `public`),
- service functions `add_to_watchlist(user_id, film_id)` and
  `get_watchlist(user_id)`, and
- two REST endpoints:
  - `POST /watchlist/<user_id>/add` — body `{ "film_id": "<uuid>" }` — adds a
    film; returns `201` with the entry, `404` if the film doesn't exist, `409` if
    it's already on the watchlist.
  - `GET /watchlist/<user_id>` — returns the user's watchlist as JSON.

Adding a film that's already on the watchlist is rejected rather than
duplicated, following the same pattern as `add_to_collection()`.

### Design decisions
- **Default visibility:** new watchlist entries default to **public**
  (`public=True`). CineLog is a community film-tracking app, so a watchlist is
  its natural discovery surface; users who want a private list can set it
  explicitly. (Full reasoning under Comment 4.)
- **Sort order:** `get_watchlist()` returns films **newest-first (by date added)**
  rather than alphabetically, because users treat a watchlist as a queue/backlog
  of what they currently want to watch — and this matches how the collection is
  already sorted. (Full reasoning under Comment 5.)

### How to test it manually
There's no frontend (visiting `/` returns 404 — expected); test the API with
`curl`. There are no user/film-creation endpoints, so seed one of each first.

1. **Start the app** (from the repo root, venv active):
   ```
   python app.py          # serves at http://127.0.0.1:5000
   ```
2. **Seed a user and a film** (in a second terminal, venv active) and copy the
   printed UUIDs:
   ```
   python -c "
   from app import create_app, db
   from models import User, Film
   app = create_app()
   with app.app_context():
       u = User(username='alice', email='alice@example.com')
       f = Film(title='Paddington 2', year=2017, genre='Comedy')
       db.session.add_all([u, f]); db.session.commit()
       print('USER_ID=', u.id); print('FILM_ID=', f.id)
   "
   ```
3. **Add the film to the watchlist** → expect `201` and `"public": true`:
   ```
   curl -X POST http://127.0.0.1:5000/watchlist/<USER_ID>/add \
     -H "Content-Type: application/json" -d '{"film_id": "<FILM_ID>"}'
   ```
4. **View the watchlist** → expect a JSON list containing the film with
   `date_added` and `public`:
   ```
   curl http://127.0.0.1:5000/watchlist/<USER_ID>
   ```
5. **Deduplication** — run the same POST from step 3 again → expect `409` with an
   "already in this user's watchlist" message.
6. **Nonexistent film** → expect `404`:
   ```
   curl -X POST http://127.0.0.1:5000/watchlist/<USER_ID>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'
   ```
7. **Sort order** — seed a second film, add it, then GET the watchlist and
   confirm the most recently added film appears first.

Automated tests also cover the service layer:
```
pytest tests/ -v        # 5 passing
```
