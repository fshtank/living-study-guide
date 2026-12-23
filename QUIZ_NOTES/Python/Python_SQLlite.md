Yes — using SQLite locally is not just acceptable, it's a first-class, widely-standard pattern in Python development. It's the default choice for:

## Where SQLite is the standard/canonical choice

- **Local desktop tools & CLIs** — anything that needs persistence without making the user install a database server
- **Prototypes and MVPs** — SQLite ships with Python (zero setup) and can hold millions of rows before it matters
- **Data science / research** — `pandas.to_sql()`, DuckDB-style analytics workflows, Jupyter notebooks
- **Testing** — in-memory SQLite (`sqlite3.connect(':memory:')`) is the standard way to test DB-backed code fast
- **Small single-user apps** — including real shipped software: Firefox, Chrome, Spotify use SQLite as an embedded store

The "production app needs Postgres/MySQL" instinct only applies to multi-client, concurrent-write, server deployments. For everything else, SQLite is a legitimate production answer.

## The standard layering in Python

There are three tiers, and professionals pick based on scale:

| Tier | What it looks like | When |
|---|---|---|
| **stdlib `sqlite3`** (your `db.py`) | Raw SQL, hand-rolled connection handling | Learning, small tools — exactly what you're doing |
| **ORM: SQLAlchemy / Flask-SQLAlchemy** | Models as classes, DB-agnostic | Most real apps; also future-proofs you for Postgres |
| **Django ORM** | Models + built-in migrations, SQLite default | Django projects (SQLite is Django's default dev DB) |

Your challenge's approach — a `db.py` module wrapping connection + queries — is actually the right micro-pattern: it isolates all SQL behind a couple of functions (`get_num_clicks`, `get_connection`), so swapping raw SQL for SQLAlchemy later touches one file. That's the standard structural idea regardless of tier.

## Standard local-dev hygiene for SQLite

- DB file lives in the project (or a `data/`/`instance/` dir), **not** in `.venv` — covered earlier
- `.gitignore` the `*.db` file; commit schema/init code only
- Parameterized queries (`?` placeholders) — your code already does this correctly ✅
- Use context managers / `with sqlite3.connect(...)` so connections close even on errors (raw stdlib doesn't auto-close; your current code leaks connections per call — fine for a learning app, worth tightening)
- Enable foreign keys explicitly (`PRAGMA foreign_keys = ON`) if you add FK constraints, since SQLite has them off by default

**Bottom line:** local SQLite is a standard, respected pattern — it's Python's built-in "database in a file." Your `db.py` structure mirrors what professional codebases do at small scale; the main upgrades as you grow are an ORM and migrations, not a different database.