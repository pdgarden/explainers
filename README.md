# Explainers

Visual and interactive material to understand (and explain) gen AI, ML, statistics, and the numbers behind them.

Built with [Quarto](https://quarto.org) and meant to be published at <https://pdgarden.github.io/explainers>.

## Work on it locally

Requires [Quarto](https://quarto.org/docs/get-started/) and [uv](https://docs.astral.sh/uv/).

```sh
uv sync
uv run quarto preview
```

## Theme

Colours and fonts live in `theme/`: `site.scss` for pages, `slides.scss` for slides, `explainers.mplstyle` for Python charts. Change a colour in all three.

## Add an explainer

1. Create `<topic>/<name>/index.qmd`, for example `stats/p-values/index.qmd`, with a `title`, `description`, `date` and `categories`. It then appears on the home page. The `date` is only used to sort that page, newest first; it is not displayed.
2. Optionally add a `slides.qmd` next to it using the header of `genai/temperature/slides.qmd`, which loads the slide theme.
3. For estimates, list the sources and assumptions on the page.
4. Run `uv run quarto render` and commit the changes, **including `_freeze/`**.

`_freeze/` holds the results of the Python code. CI renders from it and does not run Python, so a page whose code changed without a local render makes the build fail.

The cache only tracks the page itself. After changing a file the page depends on, such as `_widget.qmd` or `theme/explainers.mplstyle`, render that page by name to refresh it:

```sh
uv run quarto render genai/temperature/index.qmd
```

Stop `quarto preview` before a final render: running both at once can save outdated results.

## License

© 2026 pdgarden

- **Content** (text, figures, slides): [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you give credit.
- **Code** (including code blocks and interactive widgets): [MIT](LICENSE-CODE).

Third-party libraries under `_freeze/site_libs/` keep their own licenses.
