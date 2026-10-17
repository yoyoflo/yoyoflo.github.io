# Yosime Flood — Mathematics

My academic website, with lecture notes, projects, seminar talks, selected solutions, and my curriculum vitae.

**Website:** [yoyoflo.github.io](https://yoyoflo.github.io/)

## Repository structure

- `index.html` — homepage
- `about/` — academic background and research interests
- `notes/` — lecture notes and PDFs
- `projects/` — mathematical projects
- `talks/` — seminar talks and PDFs
- `solutions/` — selected solutions
- `thesis/` — bachelor's thesis
- `cv/yosime-flood-cv.pdf` — academic CV
- `assets/` — shared styles and images

## Development

The site uses static HTML and CSS and is hosted on GitHub Pages. No build step is required.

To preview it locally, run:

```sh
python3 -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000/). Use a local server so that links relative to the site root resolve correctly.

To update a document while preserving its links, replace the PDF at the same path. When adding a new document, add an entry to the relevant index page. Shared navigation and profile information are repeated across the HTML pages and should be updated consistently.
