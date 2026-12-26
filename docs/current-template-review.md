# Current template — review and local instruction correction

**Reference:** local clone of
[`ciwg/workshop-YYYY-MM-DD-template`](https://github.com/ciwg/workshop-YYYY-MM-DD-template)
at commit `d1cccdd` (`Quickstart add line break`, 2025-11-10).

## Verified current capability

The template is a basic Remark.js and Go workshop slide-deck starter. Its
root-level README describes creating a repository from the GitHub template in
the `ciwg` organization, naming it `workshop-YYYY-MM-DD-workshop-name`,
editing `README.md`, running `make`, and publishing GitHub Pages from the main
branch/root.

The reference contains root-level `README.md`, `USAGE.md`, `Makefile`,
`main.go`, `index.thtml`, and generated `index.html`. Its Makefile currently
exposes an `all` target.

## Documentation inconsistency corrected locally

The original `USAGE.md` instructed the reader to edit `slides/slides.md`, run
`make` inside `slides`, and publish GitHub Pages from that folder. The current
reference clone has no `slides/` directory; the same document records that
slide files were moved to the repository root.

On 2026-12-26, this tracked repository corrected the active `USAGE.md`
instructions to use root-level `README.md`, run `make` from the repository
root, and publish Pages from the `main` branch/root. Its historical TODO entry
now also names `fetch(\`README.md\`)`. The generator already used those paths;
`go test ./...` passed after the documentation correction. This local change
does not establish that the external source repository has been updated.

## Not provided by the current template

The template does not provide a workflow for:

- Existing slide files or decks generated elsewhere.
- Existing Git repositories or GitHub Pages sites.
- Workshop/presenter metadata and discovery.
- Public-link privacy review.
- Legacy-material backfill.
- Video linking, recording, editing, retention, or hosting.

Those are workflow questions for the proposed authoring guide; they are not
evidence that the template itself is defective.
