# Presentation-template planning notes

This private repository is the working space for discussing and shaping the
CSWG workshop-authoring and preservation workflow. It is deliberately separate
from the current public CIWG workshop template.

## Purpose

The immediate goal is to make it easy for someone to preserve a workshop in a
way that can later be found. This repository does not yet define a group
process, create a CIWG repository, migrate an old deck, publish a web page, or
change the existing template.

## Thinking process

1. Start from the workflow people actually have: a new talk, an existing deck,
   an existing repository or Pages site, or sometimes a video.
2. Keep the first artifact small: a proposed Graphviz decision flowchart and a
   short checklist.
3. Keep facts, proposals, and decisions separate. A draft does not establish
   CSWG policy.
4. Dogfood one path with a real presentation, gather feedback, and iterate.
5. Address a future public index or broader CSWG dashboard only after the
   smaller authoring path is understandable and useful.

The first draft follows the source discussion's order: it begins with “Do you
have slides?” See [authoring-flow.dot](authoring-flow.dot). It is only a
starting point for team discussion, not a recommended or adopted workflow. It
leaves the external-workshop record policy visibly open rather than choosing it
silently.

## Current working hypotheses — not decisions

- The existing `workshop-YYYY-MM-DD-template` remains the fresh-deck path; it
  is not replaced by this work.
- A proposed authoring guide can explain both template and non-template paths.
- The current flow offers options rather than a decision: import loose
  materials into a dated CIWG workshop repository, or link first to an
  existing durable canonical repository or Pages site. The team should revise,
  replace, or reject either option after discussion.
- Public-facing references should avoid linking directly to MCP material until
  privacy/visibility boundaries are reviewed.
- Video should be treated as an external reference and a separate recording
  policy question, not placed in Git.

## Questions to discuss

1. What is the smallest reliable workshop record: title, date, presenter,
   canonical repository/link, Pages link, notes, and optional video?
2. Does an external presentation need a small CIWG record repository, or can a
   future index link to its canonical external repository safely?
3. Which information can be public, and what must remain out of a public index?
4. What should the first Graphviz flowchart show, and which edge cases can
   wait?
5. What feedback should be collected when the workflow is dogfooded?

## Current-template snapshot

The current public-template content is retained as a tracked snapshot at
`current-template/workshop-YYYY-MM-DD-template/`, based on source commit
`d1cccdd` (`Quickstart add line break`, 2025-11-10). It is included so this
private discussion repository is self-contained; it is not a replacement
template or a request to modify the CIWG source repository. Its review is in
[current-template-review.md](current-template-review.md).
