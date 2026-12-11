# mslides

Quarto formats for slides: `mslides-revealjs` for the deck and
`mslides-beamer` for a PDF handout of the same source, `handout.pdf`.

## Use

```sh
quarto add camillemndn/quarto-mslides
```

```yaml
format:
  mslides-revealjs:
    footer: "..."
  mslides-beamer: default

filters:
  # After the filters that build figures (TikZ).
  - mslides
```

The `mslides` filter puts the speaker notes of `notes.qmd`, next to the
document, after the titles of their slides, and turns the reveal.js classes
of the slides into Beamer for the handout.
