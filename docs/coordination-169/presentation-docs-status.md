# Presentation documentation status

**Stream and coordination TODOs:** 26-09 TODO 169, covering TODOs 121, 125,
and 137.

**Status:** Ready for coordinator review. This is evidence from local,
disposable checks; it is not team adoption, publication, or a JJ review.

## Scope

This note records the documentation state in `presentation-template`. It does
not adopt a CSWG workflow or select a publication policy.

## Checkouts and preserved work

| Checkout | Branch / revision | State used for this report |
| --- | --- | --- |
| `presentation-template` | `main` / `03e500d` | Existing edits to `docs/README.md` and `index.html`, plus the separate Workslides draft, were preserved. Current documentation edits remain uncommitted. |
| Workslides (read-only dependency) | `jj/reusable-slides-tool-direction` / `084949f` | Pre-existing untracked `presentation.pdf` preserved; no source file changed. |
| datatracker-artifact-mapper (read-only dependency) | `main` / `b62185b` | Clean; no source file changed. |

## Findings

- The active draft authoring guide is
  [`../workshop-0000-authoring-README.md`](../workshop-0000-authoring-README.md).
  Its active decision-flow source is
  [`../authoring-flow.dot`](../authoring-flow.dot).
- The existing fresh-deck path remains the tracked snapshot at
  [`../../current-template/workshop-YYYY-MM-DD-template/`](../../current-template/workshop-YYYY-MM-DD-template/).
  It uses Remark.js and Go, with instructions to create a repository from the
  public template and to run `make` locally.
- The template's `README.md` correctly identifies root-level `README.md` as
  the slide source and `make` as the local command. On 2026-12-26, this
  repository corrected the tracked `USAGE.md` to use those same paths and
  changed its stale historical fetch entry to `fetch(\`README.md\`)`. The
  original mismatch remains documented in `current-template-review.md`; this
  local correction does not claim an external-source update.
- [`../authoring-flow-workslides-draft.dot`](../authoring-flow-workslides-draft.dot)
  is a separate discussion draft. It does not supersede the guide, active
  flowchart, or template.
- The supplied Workslides checkout at `084949f` provides a local Remark
  Markdown workflow. Its documented `make export DECK=...` command writes
  audience HTML, audience PDF, presenter-notes PDF, and `presentation.json`
  beside a selected deck, then validates recorded hashes.
- The separate mapper checkout at `b62185b` consumes `presentation.json` and
  an explicitly selected artifact. `dtmap plan` is offline; it produces a
  reviewable plan but does not upload, approve, or publish. `dtmap upload`
  requires login and an explicit confirmation to create a pending proposal;
  publication is a later, separate approval operation.

## Verified commands and results

All Workslides and mapper commands below used the fictional fixture
`/tmp/jj169c-workslides.ds4AR2/README.md` and only wrote under `/tmp`. No
login, network-dependent target check, upload, approval, publication, or AI
summary command was run.

| Source checkout / revision | Working directory | Exact command | Observed result | Limitation |
| --- | --- | --- | --- | --- |
| presentation-template / `03e500d` | `current-template/workshop-YYYY-MM-DD-template` | `go test ./...` | Exit 0: `? slides [no test files]`. | Compiles/tests the preserved template only; it does not correct stale `USAGE.md`. |
| presentation-template / current local worktree | `current-template/workshop-YYYY-MM-DD-template` | `go test ./...` after editing `USAGE.md` | Exit 0: `? slides [no test files]`; active instructions now name root `README.md`, root `make`, and Pages from `main`/root. | Confirms the local generator still compiles; it does not prove an external template repository was updated. |
| presentation-template / `03e500d` | repository root | `dot -Tsvg docs/authoring-flow.dot -o /tmp/authoring-flow.svg` | Exit 0. | Syntax/render check only; no visual acceptance claim. |
| Workslides / `084949f` | presentation-template root | `make -C /home/jj/lab/cswg/workslides export DECK=/tmp/jj169c-workslides.ds4AR2/README.md` | Exit 0; wrote `index.html`, `presentation.pdf`, `presentation-notes.pdf`, and `presentation.json`; reported `artifact validation passed`. | Fictional fixture only; no repository source changed. |
| Workslides / `084949f` | Workslides root | `go run . metadata --review /tmp/jj169c-workslides.ds4AR2/README.md` | Exit 0; title and three artifact keys reported; summary status was `generated-outline-needs-human-review`. | No human approval was asserted or recorded. |
| Workslides / `084949f` | presentation-template root | audience/notes text checks using `rg` and `pdftotext` | Exit 0: audience HTML/PDF excluded the fixture's private note; notes PDF contained it. Both PDFs were 2 pages. | Verifies this fixture, not every deck/theme/browser combination. |
| mapper / `b62185b` | mapper root | `go build -o /tmp/jj169c-dtmap ./cmd/dtmap` | Exit 0; temporary CLI built. | Build is not an integration test against a Datatracker service. |
| mapper / `b62185b` | presentation-template root | `/tmp/jj169c-dtmap plan --manifest /tmp/jj169c-workslides.ds4AR2/presentation.json --kind slides --artifact pdf --meeting jj169c-meeting --session 16901 --output-dir /tmp/jj169c-dtmap-plan` | Exit 0; wrote `submission-plan.json` and `.md`, selected `presentation.pdf`, and made no network request. `eligible_for_upload` was `false` because the summary was not `human-approved`. | Fictional target identifiers; plan does not verify target existence, identity, permissions, or server acceptance. |

## Roles and state transitions

`Workslides` generates local artifacts and editable metadata. A presenter (or
other responsible person) supplies/reviews meaning such as presenters, date,
links, and summary status. The mapper is a separate tool: it maps a selected,
reviewed artifact and explicit target to a Datatracker plan. A submitter may
then explicitly create a **pending proposal** with `dtmap upload`; that is not
publication. Publication is a separate manager-facing approval operation.

The factual local sequence is therefore:

```text
Remark Markdown source → Workslides artifacts + presentation.json
→ human metadata review → dtmap offline plan
→ optional explicit pending upload → separate approval/publication
```

Neither tool moves a deck from a personal computer, personal repository, or
team repository by itself. An existing source can stay where its owner keeps
it; a presentation record or selected artifact can refer to it when the group
agrees that is appropriate.

## Current and proposed workflows

| Topic | Current workflow | Separate Workslides draft |
| --- | --- | --- |
| Status | Draft guide with a tracked template snapshot | Discussion-only alternative |
| Fresh-deck path | Existing Remark.js and Go template | Evaluate standalone local authoring/presentation |
| Commands and files | Documented by the template README; its USAGE file has stale paths | Workslides `export` produces HTML/PDF/notes/metadata; dtmap maps a selected artifact separately |
| Public page | Current guide describes optional GitHub Pages | Workslides can generate audience HTML; host/publishing choice remains separate |
| Archival output | PDF is an import format for existing decks | Workslides can generate an audience PDF; dtmap plans a supported selected file, but archive/publication policy remains separate |
| Effect on current guide | Authoritative draft for this repository | None; no replacement is proposed |

## Remaining questions

1. Should the group adopt the verified Workslides `084949f` workflow, and if
   so, which revision/version becomes the documented baseline?
2. Which local source layout and commands should the active guide prescribe if
   that optional workflow is adopted?
3. Should the group publish through GitHub Pages, use another service, or keep
   presentations local until a public workflow is agreed?
4. What archival destination assigns the identifier and revision described in
   the draft?
5. Should the external template repository receive the same `USAGE.md`
   correction, if its maintainers want to keep it aligned?

## Evidence, changes, and handoff

- Active guide: [`../workshop-0000-authoring-README.md`](../workshop-0000-authoring-README.md)
- Active flowchart: [`../authoring-flow.dot`](../authoring-flow.dot), rendered
  [`../authoring-flow.svg`](../authoring-flow.svg)
- Separate Workslides draft: [`../authoring-flow-workslides-draft.dot`](../authoring-flow-workslides-draft.dot), rendered
  [`../authoring-flow-workslides-draft.svg`](../authoring-flow-workslides-draft.svg)
- This report: `docs/coordination-169/presentation-docs-status.md`

Temporary directories `/tmp/jj169c-workslides.ds4AR2` and
`/tmp/jj169c-dtmap-plan`, plus `/tmp/jj169c-dtmap`, were created for the
checks and were removed after the report was finalized. Documentation commit
`89ce07c` (`Document presentation workflow verification`) was pushed to
`origin` on `main` (`computerscienceiscool/presentation-template`). The next
step is coordinator review of these factual instructions and the remaining
adoption/publication questions; the active guide and flowchart remain in
place.
