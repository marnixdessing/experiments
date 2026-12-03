# Experiments

Small tools and experiments, published with GitHub Pages. The root `index.html` lists them all.

Each experiment lives in its own folder and is self-contained: open its `index.html` in a browser, or browse to `/<folder>/` on the published site. There is no build step.

## Projects

| Project | What it is |
|---|---|
| [Launcher](launcher/) | A quick, keyboard-driven launcher for opening applications and AWS accounts. |
| [Home jobs](home-jobs/) | A tracker for jobs around the house, with rooms, sizes, a shopping list and jobs that wait on each other. |
| [Motif](https://motif.aws.marnixdessing.nl/) | An app for uploading dance videos, with searching, filtering and playback. Hosted on its own site. |

## Publishing

GitHub Pages serves this repo from the root of the `main` branch (Settings → Pages → Deploy from a branch → `main` / root). The empty `.nojekyll` file turns off Jekyll, so every file is served as is.

## Adding an experiment

1. Create a folder with a kebab-case name and put an `index.html` in it.
2. Keep everything it needs inside that folder, and use relative paths only.
3. Add a `README.md` to the folder.
4. Add the experiment to the list in the root `index.html` and to the table above.
