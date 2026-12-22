# Computing and Research Methods for Climate Data Science

This is the source repository for the course book, published at
https://dmw2166.github.io/comp-res-climate-data-sci/intro.html.

The book is a [Jupyter Book](https://jupyterbook.org/) (version 1). Its source is in `src/`:
`src/_toc.yml` lists the chapters in the order the course is taught, and `src/schedule.md`
maps each class meeting to its chapters and assignment. Keep the two in step.

## Deploying

Push to the `master` branch. A GitHub Actions workflow (`.github/workflows/deploy.yml`)
builds the book and publishes it to the `gh-pages` branch, which GitHub Pages serves.
The site updates a few minutes after the push.

Notebooks are not re-executed during the build. Each page shows the outputs saved in its
notebook, so run a notebook and save it before committing if you want its figures on the site.

## Building locally

```bash
pip install -r requirements.txt
jupyter-book build src
```

Then open `src/_build/html/index.html`.
