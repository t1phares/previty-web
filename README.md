# previty-web

Built pages for previty.co, served by GitHub Pages.

- `guidance-map/` — PREVITY™ Prevention Guidance Map.

Do not edit these files by hand. Source lives in the private `previty-evidence` repo
(`web/guidance-map/`); rebuild with `python web/guidance-map/build.py --live --out <this repo>/guidance-map/index.html`.

The Supabase key in the built page is the project's publishable key: it can only read the
public Guidance Map tables and call `guidance_lookup()`, as row-level security allows.

PREVITY™ is a trademark. © 2026 Previty.
