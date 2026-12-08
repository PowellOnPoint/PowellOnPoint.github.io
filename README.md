# Aaron Powell

Quarto site for [powellonpoint.github.io](https://powellonpoint.github.io). The source is on `main`. GitHub Pages serves the rendered site from `gh-pages`.

## Pages

- Home, with a short bio
- Projects & Research, one list of the course work and papers
- Books
- Army

Project notebooks and the attrition and CLT reports are frozen. `quarto render` republishes those results and does not refit the models.

## Preview

Install [Quarto](https://quarto.org/docs/get-started/), then:

```bash
quarto preview
```

To recompute a notebook after editing it, render that file with execution turned back on and commit the updated `_freeze` directory:

```bash
quarto render projects/attrition.qmd --execute
```

## Publish

A push to `main` renders the site and deploys `docs/` to `gh-pages`. From this machine you can also run:

```bash
quarto publish gh-pages
```
