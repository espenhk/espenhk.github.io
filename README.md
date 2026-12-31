# espenhk.github.io

Landing page at <https://espenhk.github.io/>. `index.html` lists every public
repo under `espenhk` that has GitHub Pages turned on, by calling the GitHub API
from the browser, so a new Pages site shows up without editing this repo.

- Link target: the repo's **Website** field if set, otherwise
  `https://espenhk.github.io/<repo>/`.
- Description: the repo's GitHub description.
- Hide a repo: add the topic `unlisted` to it.
- Standalone pages in subfolders of this repo (e.g. `claude-wrapped-2026/`) are
  not repos, so the API list can't see them. They are listed by hand under
  **Pages** in `index.html`.
- The list is cached in the browser for 15 minutes (`FRESH_MS` in `index.html`),
  because unauthenticated GitHub API calls are limited to 60 per hour per
  visitor. After that it is revalidated with the GitHub `ETag`; a 304 reply does
  not count against the limit. The page shows when the list was last updated
  and keeps the cached list if a refresh fails.
- Styling uses the Starfleet design system: `design/tokens.css` is generated
  from `design/tokens.json` by the `design-sync` skill. Don't edit those files;
  re-sync instead. `python3 -m unittest discover -s design` fails on drift.
