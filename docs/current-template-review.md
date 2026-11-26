# Current template — read-only review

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

## Verified documentation inconsistency

`USAGE.md` instead instructs the reader to edit `slides/slides.md`, run `make`
inside `slides`, and publish GitHub Pages from that folder. The current
reference clone has no `slides/` directory; the same document records that
slide files were moved to the repository root.

This inconsistency should be reconciled in a proposal and reviewed before any
template change is made.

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
