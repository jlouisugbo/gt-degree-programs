# GT Degree Programs

Community-maintained degree requirement data for [GT Planner](https://gtplanner.vercel.app).

Each JSON file represents one GT degree program and its full requirement tree. Changes go through pull request review before going live — no special access needed.

## Edit a program

**Easy way (no git required):** Use the [CMS editor](https://gt-degree-programs.netlify.app/admin) — log in with GitHub, find your program, edit the form, hit Save. It opens a PR automatically.

**Direct way:**
1. Fork this repo
2. Edit the JSON file for your program (e.g. `computer-science-intelligence-media-bs.json`)
3. Open a pull request — CI validates the schema automatically
4. A maintainer reviews and merges; changes go live within minutes

## Add a missing program

Copy `docs/program-template.json` to a new file named `<slug>-bs.json` and fill it in. See `docs/schema.md` for field definitions.

## File naming

`<major>-<thread1>-<thread2>-<degree>.json` all lowercase, hyphens only.

Examples:
- `computer-science-intelligence-media-bs.json`
- `aerospace-engineering-bs.json`
- `electrical-engineering-signal-information-processing-circuit-technology-bs.json`

## Schema validation

Every PR runs `import_degree_requirements --dry-run` against the changed files. If your JSON is malformed or references unknown fields, the check fails with a clear error message before any reviewer sees it.

## Programs included

165 GT undergraduate degree programs across all colleges. See the full list in [docs/programs.md](docs/programs.md).
