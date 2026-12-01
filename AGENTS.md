# Agent instructions

This repo is a collection of small, independent browser experiments, published as a GitHub Pages site.

## Structure

- `index.html` (root): the landing page. A hand-written list of every experiment with a short description and a link to its folder.
- `<experiment>/`: one folder per experiment, kebab-case name, with its own `index.html` and `README.md`.
- `.nojekyll`: keeps GitHub Pages from running Jekyll. Don't remove it.

## Rules

- **Self-contained.** An experiment never imports from another experiment or from the root. No shared CSS or JS. Copy instead of sharing.
- **Static only.** Plain HTML, CSS and JavaScript that work when served as static files. No build step and no committed `node_modules`. If an experiment ever needs a build, commit the built output in its folder and document how to rebuild in its README.
- **Relative paths.** The site is served from a sub-path (`/<repo>/`), so never use root-absolute URLs like `/style.css`.
- **No secrets or real internal data.** The site is public. Use placeholder URLs and IDs (`example.nl`, `123456789012`); real data belongs in the user's browser (for example `localStorage`) or an import file that is not committed.
- **Keep the index in sync.** When you add, rename or remove an experiment, update the list in the root `index.html` and the table in the root `README.md` in the same change.

## Changes

`main` is protected and deploys the site. Every change goes through a pull request from a feature branch; never push to `main`.

## Style

- Boring, explicit code; no frameworks or dependencies unless the experiment is about them.
- Support light and dark mode (`prefers-color-scheme`).
