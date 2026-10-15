# Development

## Repository layout

| Path | What |
|---|---|
| `hub/` | Flask hub (Python) |
| `hub/static/js/`, `hub/templates/` | Vanilla JS and Jinja templates |
| `hub/locales/` | `en.json`, `de.json`, `es.json` |
| `agent/`, `agent-linux/`, `agent-android/` | C#/.NET agents |
| `app/` | Flutter client |
| `tests/` | Hub Python test suite |
| `turn/` | coturn relay configs |
| `deploy/docker/` | Compose file and the hub's release notes (`release-notes/`) |
| `agent*/release-notes/` | One release-please-style note per agent release |
| `tools/build_css.ps1` | Tailwind standalone CLI build |
| `install.ps1` | Unified installer |

## Running tests

**Hub:**

```bash
python tests/run_all.py        # full suite
python tests/run_all.py -q     # summary only
pytest tests/test_x.py         # a single module
```

`run_all.py` runs **each module in its own interpreter on purpose**. Modules set up a temp DB, import
`app` (which starts a `db_writer` daemon and in-memory caches) and check wall-clock online/offline
state. Running everything with plain `pytest tests/` in one process becomes flaky.

**Agents:**

```bash
dotnet test agent/TempMonitorAgent.slnx
dotnet build agent/TempMonitorAgent.slnx -p:EnableWindowsTargeting=true   # compile-check from Linux
dotnet test agent-linux/FleetHubAgent.slnx
dotnet test agent-android/FleetHubAgent.Android.slnx                       # the Core tests; the app project needs the android workload
```

> **No CI runs these tests.** Only CodeQL and an automated PR review run. If you didn't run the
> tests, nobody did.

## Hub conventions

- Feature areas are pairs: **`x.py`** (model, Flask-free, pure functions over SQLite) and
  **`x_web.py`** (a `create_<x>_blueprint(...)` factory registered in `app.py`). A new feature gets
  a new pair, not a route in `app.py`.
- **Authorization:** `access.require(cap)` for capability-only routes, and
  **`access.require_machine(cap)`** for any route naming a machine. Scope reads with
  `access.in_scope()` / `filter_rows()` / `filter_machines()`. `hub/wake_web.py` is the reference.
- **Frontend:** vanilla JS, IIFE + `'use strict'`, no framework, no bundler, no npm. Tailwind is
  built with the standalone CLI (`tools/build_css.ps1`), and the compiled `hub/static/css/app.css`
  is committed. Rebuild after changing classes.
- **Bump `HUB_VERSION`** on every push touching `hub/`. See [[Versioning and Releases]].

## i18n (enforced by tests)

All user-facing strings go in `hub/locales/en.json`, and `de.json` + `es.json` must be updated **in
the same change**. `tests/test_i18n.py` fails on missing or extra keys and on placeholder mismatches.
Use literal `t('key')` calls. Computed keys are invisible to the test. New settings, capabilities and
enum choices also need catalog entries.

## House style

- Comments explain **design rationale**, not what the code does. Module docstrings say why the module
  exists and what silent failure it prevents, often citing a roadmap number.
- Record rejected alternatives and history ("this has bitten twice").
- Use `--`, not em dashes, in Python/C# source. Never put `--` inside XML comments (`.csproj`), because
  MSBuild refuses to load the project.
- No linter or formatter config, on purpose. Match the surrounding file.
- Commit messages: a plain-language title, and a body explaining **why**.
- Durable decisions go in `ROADMAP.MD`, not new top-level `.md` files.

## Things that look like mess but are load-bearing

- `Temp_Monitor` / `TempMonitorAgent` / `TempMonitorHub` names. Do not rename them.
- The `companion_version` wire field and `companion.log`.
- `-text` pins in `.gitattributes` for signed manifests.

## Before you call it done

```
[ ] Touched hub/?             -> bump HUB_VERSION in hub/app.py
[ ] New user-facing string?   -> en.json + de.json + es.json, same change
[ ] Changed Tailwind classes? -> tools/build_css.ps1, commit app.css
[ ] python tests/run_all.py -q  (+ dotnet test if agent/ changed)
[ ] Ran agent tests?          -> git status for rewritten tests/fixtures/*.fhb
[ ] New machine route?        -> access.require_machine(), not just access.require()
[ ] Feature status changed?   -> ROADMAP.MD
[ ] Commit message says WHY
```
