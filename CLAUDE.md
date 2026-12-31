# CLAUDE.md

Landing page for `espenhk.github.io`: plain `index.html`, no build step.
The page lists repos from the GitHub API at runtime. Don't hard-code project links:
turn on Pages in the repo instead (or add the `unlisted` topic to hide one).
Standalone pages in subfolders of this repo (the API can't see them) are the
exception: they get a card by hand under "Pages" in `index.html`.

How all the espenhk repos fit together (who publishes where, who may write to which repo):
[`ARCHITECTURE.md`](ARCHITECTURE.md). Update it when a repo's role or publishing changes.
