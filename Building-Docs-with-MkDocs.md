## Context

Here are some notes about how we started to move from RST/sphinx to MD/MkDocs, specifically while still maintaining a monolithic PDF documentation build target.

Also called:

**How I learned to love WeasyPrint and SquidFunk one Monday Morning in August**

- init

`mkdocs new laserdocs`

This step is likely unnecessary if you already know what files are folders are the minimum viable system for mkdocs.

- yaml

This mkdocs.yaml seems to be what works.

```
site_name: LASER
theme:
  name: material

nav:
  - Home: readme.md
  - Installation: installation.md
  - Usage: usage.md
  - Architecture: architecture.md
  - Migration: migration.md
  - Pyramids: pyramids.md
  - KM Estimator: kmestimator.md
  - Example: example.md
  - VD Example: vdexample.md
  - Spatial Example: spatialexample.md
  - EULA: eula.md
  - Performance: performance.md
  - Calibration: calibration.md
  - Contributing: contributing.md
  - Authors: authors.md
  - Changelog: changelog.md

plugins:
  - search
  - pdf-export:
      verbose: true
  - with-pdf:
      output_path: site/documentation.pdf
      cover_title: "My Project Docs"
      cover_subtitle: "Generated from MkDocs"
      toc_title: "Table of Contents"
      exclude_pages:
        - changelog.md  # (if you want to skip any pages)

```

- Dockerfile

Getting everything installed natively for a PDF build on a machine you don't have full control over is a problem. I used a Docker solution instead. It turns out there was not an existing, OTS docker image -- or at least not one that the AI could help me discover in an efficient way -- so we built our own from this Dockerfile.

```
FROM squidfunk/mkdocs-material:latest

# Install WeasyPrint dependencies (Alpine packages)
RUN apk add --no-cache \
    build-base \
    pango \
    cairo \
    gdk-pixbuf \
    gobject-introspection \
    libffi-dev \
    ttf-dejavu \
    ttf-freefont

# Install modules for building pdfs.
RUN pip install mkdocs-pdf-export-plugin mkdocs-with-pdf

```
- Build Docker

Now we're ready to build our Docker image.

```
docker build -t mkdocs-pdf .
```

- Build Docs!

This now gave us a docker image which served as a complete runtime environment to build our docs (a single PDF file):

```
docker run --rm -v "$PWD:/docs" mkdocs-pdf build
```

- Observe Result

```
./site/site/documentation.pdf
```

## GitHub
The above files will be moved to this website (GitHub) soon and links will be added.

## Notes

Obviously the above can be tidied up but as a technology demonstrator, everything important is there.