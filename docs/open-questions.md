# Open questions — minimal presentation template

**Status:** Private discussion draft. These are questions to refine with the
team; this file does not establish CSWG policy or modify the existing full
workshop template.

## Template relationship

- How should the minimal template be named so it is clearly distinct from the
  existing `workshop-YYYY-MM-DD-template`?
- What is the exact flowchart wording that directs a presenter to the full
  workshop template versus the minimal template?
- Should both template paths use the same CSWG repository naming and metadata
  conventions, even though their authoring overhead differs?

## Minimal template structure

- Is this the correct initial four-slide baseline?
  1. Title
  2. Template/content slide
  3. Resources
  4. Thank You
- What should the reusable content-slide layout contain beyond a title, a main
  content area, and an optional source/URL/attribution footer?
- Should Resources and Thank You remain as separate default slides in every
  generated deck, or should an LLM remove/reorder them when the material makes
  that clearer?
- What information belongs on the Title slide by default: title, presenter,
  date, organization, topic tags, or something else?
- Should the Title slide include CSWG by default, alongside the title,
  presenter, date, and an optional subtitle or summary?
- For a live demo or discussion, should the title-slide purpose line be
  optional free text, or should the template visibly label it as a Demo or
  Discussion?
- How should a presentation describe sources and attribution consistently
  without making a short deck visually heavy?

## Supported presentation forms

- How should the template make a live demo clear: a URL, launch instructions,
  a screenshot, a statement of what to notice, or some combination?
- How should the template frame a discussion: question, minimal context,
  alternatives, requested decision, or some combination?
- What accessibility requirements should apply to presentation content,
  screenshots, diagrams, contrast, and links?

## HTML/CSS and navigation

- Can the minimal template reuse the existing full template's click-to-advance
  and visible navigation controls cleanly while staying simple and maintainable?
- What is the smallest HTML/CSS-only navigation implementation that preserves
  that familiar behavior without a build system or framework?
- Should the default slide view be widescreen with responsive narrow-screen
  reflow, or should the same content be presented as a normal scrolling page
  first?
- Which visual properties should be editable through a small CSS-variable theme
  block, and which should remain stable for a recognizable CSWG style?

## LLM-facing authoring

- What exact README instruction helps an LLM preserve the HTML/CSS structure,
  navigation, accessibility, and resources while changing presentation content?
- What must an LLM be forbidden from inventing—facts, citations, claims about
  project status, image provenance, or links?
- How should an LLM add, remove, and reorder content slides while preserving a
  usable presentation?
- Should the README include no hypothetical examples and instead link only to
  real presentations created by dogfooding this template?

## Publishing and preservation

- Should the minimal template be a self-contained `index.html` that can be
  opened locally, committed to a repository, and optionally published with
  GitHub Pages?
- What minimal metadata must be preserved outside the slides: title,
  presenter, date, summary, links, source material, and optional recording?
- Where should that metadata live: README, front matter, a small data file, or
  the HTML page itself?
- When should a presentation become a CSWG workshop repository, and when is a link to
  an existing repository or GitHub Pages site sufficient?
- How should optional videos be referenced without making recording, editing,
  storage, or hosting a requirement for ordinary meetings?

## Adoption and iteration

- Which upcoming real presentations will dogfood the minimal template?
- What feedback should be collected from presenters and viewers before changing
  the template?
- When is the draft ready to show the team, and what wording makes clear that
  it is a proposed process rather than a finished policy?
