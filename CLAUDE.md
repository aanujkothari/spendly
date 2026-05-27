# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the development server (port 5001)
python app.py

# Install dependencies
pip install -r requirements.txt

# Run tests
pytest

# Run a single test file
pytest tests/test_auth.py

# Run a single test by name
pytest -k "test_login"
```

## Architecture

**Spendly** is a step-by-step teaching project — a Flask expense tracker that students build incrementally. Many routes in `app.py` are stubs returning placeholder strings; they are meant to be implemented in numbered steps.

### Stack
- **Backend**: Flask 3.1.3, Python, SQLite (via stdlib `sqlite3`)
- **Templates**: Jinja2 with a single `base.html` layout (navbar + footer baked in)
- **Frontend**: Vanilla JS in `static/js/main.js`, single CSS file in `static/css/style.css` with CSS custom properties defined in `:root`
- **Fonts**: DM Serif Display (headings) + DM Sans (body) from Google Fonts

### Key files
| File | Purpose |
|------|---------|
| `app.py` | All Flask routes; `debug=True`, runs on port 5001 |
| `database/db.py` | **Not yet implemented** — must define `get_db()`, `init_db()`, `seed_db()` |
| `templates/base.html` | Shared layout: navbar, main content block, footer, script block |
| `static/css/style.css` | Single stylesheet; extend here rather than adding new CSS files |
| `static/js/main.js` | Entry point for all custom JS |

### Planned route steps (from `app.py` comments)
- Step 1 — `database/db.py`: SQLite connection, schema creation, seed data
- Step 3 — `/logout`
- Step 4 — `/profile`
- Steps 7–9 — `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`

`get_db()` should return a `sqlite3.Connection` with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`. The `register` and `login` routes currently only handle GET; POST handling is part of the auth step.
