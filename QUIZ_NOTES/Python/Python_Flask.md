Yes, that's exactly how Flask works — it's a deliberate convention, not magic.

## The convention

When you create `app = Flask(__name__)`, Flask looks at where `app.py` lives and assumes a standard project layout:

```
challenge_7_web_app/
├── app.py          ← your code
├── templates/      ← HTML files Flask renders  ← render_template looks HERE
└── static/         ← CSS, JS, images served as-is
```

`render_template('index.html')` doesn't mean "find index.html relative to the current file" — it means "look inside the app's **template folder**, which defaults to a directory named `templates/` next to your app." Flask does the same thing for other conventions: `static/` for files served directly by the browser, `instance/` for config, etc.

## Why a convention?

Because it lets everyone who reads a Flask project know where things live without looking at config. It's the same idea as:
- Django requiring `templates/` and `static/` folders
- Python requiring `__init__.py` for packages
- Git looking for `.git/` by walking up directories

Conventions reduce decisions: 99% of Flask apps use the defaults, so Flask optimizes for them.

## You can change it (but rarely should)

If you ever *needed* templates somewhere else, you could tell Flask explicitly:

```python
app = Flask(__name__, template_folder='my_html_files')
```

Or serve files from an arbitrary path with an absolute route... but for a learning project, the default is the right choice.

## The takeaway for your project

That stray `index.html` next to `app.py` is the source of your earlier confusion — it sits where a *newbie* would expect HTML to go, but Flask intentionally ignores it. Once you know the rule — **"render_template only looks in `templates/`"** — the layout makes sense. You could safely delete that stray file, or keep it if your challenge instructions asked for it.