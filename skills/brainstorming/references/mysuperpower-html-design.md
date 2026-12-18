# mySuperpower: writing the HTML design doc

Read this before you write the design document.

## Format rules

- One `.html` file with an inline `<style>` block (inline `<script>` only if genuinely
  needed). No external assets, fonts, or CDN links — the document must render from
  `file://` with no network.
- Use `frontend-design` so the document is polished and readable, not generic AI
  boilerplate: styled headings, `<pre><code>` blocks, real `<table>`s.
- Cover what The Written Design asks for: intent and the why; goals, non-goals,
  anti-goals; constraints; approaches; the parts of the how they decided; what's left
  to the builder. A short design covers the same points in a line or two each. HTML
  changes the rendering, not the content.
- This applies to NEW documents. Existing `.md` specs are not migrated. Everything
  else in the repository stays markdown.

## Layout: one measure

The template already sets a single reading measure: body text (`p`, `ul`, `ol`) is
capped just under the width of the widest full-width block (tables, `pre`, callouts),
so the right edge of the page varies by tens of pixels, not hundreds. When
`frontend-design` adds body styles, **do not narrow `p`/`ul`/`ol` below the template's
measure** and do not widen any block past the wrap. A document whose widest code line
needs more room widens the wrap, and the body-text measure moves with it.

Check it before sign-off — two greps settle it:

- every `grid-template-columns` rule, resolved last-wins with `@media` blocks stripped —
  confirms no later per-document rule has captured an earlier grid;
- the widest line inside each `<pre><code>` — confirms nothing scrolls horizontally.
