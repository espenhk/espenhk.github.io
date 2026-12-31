# How the espenhk repos fit together

The single map of the personal repos. Each repo's CLAUDE.md / AGENTS.md
links here; keep this file current when a repo's role or its publishing changes.

## Repos

| Repo | What it is | Publishes to | Who writes to it |
|---|---|---|---|
| `espenhk.github.io` | Landing page: lists every public repo with Pages on (GitHub API, in the browser). Also hosts standalone pages in subfolders: `ki-strategi/`, `claude-wrapped-2026/` | `espenhk.github.io/` (its own Pages) | you |
| `espenhk-portfolio` | Portfolio / CV (React, Lovable, Supabase CMS) | `espen.hk` via Lovable, not GitHub Pages | you, Lovable |
| `espenhk-hobby-projects` | Independent hobby projects, shared Poetry env | `espenhk.github.io/espenhk-hobby-projects/` from `docs/` | you |
| `season-scheduler` | Football season fixture scheduler (Eliteserien + Toppserien) | `espenhk.github.io/season-scheduler/`, report built and deployed by Actions | you |
| `espenhk-skills` (private) | Claude skills; CI builds one ZIP per skill, installed by hand in the Claude app | nothing | you |
| `brann-away` | Encrypted output of the `brann-away-trip` skill: no code, no CI | `espenhk.github.io/brann-away/` from the repo root | **only** the `brann-away-trip` skill |
| `oda-ukeshandel` (private) | Encrypted weekly shopping pages from the `oda-ukeshandel` skill: no code, no CI | Pages is not on yet (the skill targets `espenhk.github.io/oda-ukeshandel/`); never listed on the landing page, which sees only public repos | **only** the `oda-ukeshandel` skill |

The table covers repos that publish, are published to, or take part in a rule
below. Other repos have no Pages site and no cross-repo links, so they are not
mapped: `gamer-ai` and `random-twitch-clip` (standalone projects), and `espenhk`
(the GitHub profile README, whose Action writes only to its own `output` branch).

```
   espenhk.github.io ── lists ──►  every public repo with Pages on
          ▲                         ├─ espenhk.github.io/brann-away/
          │ linked from             ├─ espenhk.github.io/espenhk-hobby-projects/
          │                         └─ espenhk.github.io/season-scheduler/
   espen.hk (portfolio)
     repo list marks repos with a live page

   espenhk-skills/brann-away-trip ── renders, encrypts, pushes ──► brann-away
   espenhk-skills/oda-ukeshandel  ── renders, encrypts, pushes ──► oda-ukeshandel
   Claude Design systems ── synced one way ──► repos that use them
     Starfleet → portfolio, espenhk.github.io (landing page)
     Command   → espenhk.github.io/ki-strategi/ (own copy in ki-strategi/design/)
     Bortebane → brann-away-trip templates
```

## Rules

1. **Each repo deploys only itself.** No workflow commits into another repo.
   Generated output isn't committed: build it in CI and deploy with Actions.
2. **Two cross-repo writers, on purpose:** the `brann-away-trip` skill pushes
   to `brann-away`, and the `oda-ukeshandel` skill to `oda-ukeshandel`, both
   content-only repos. Nothing else writes to either, and
   they're never edited by hand. The `brann-away` pages embed their own trip
   data, so template changes reach them with a re-render (see the skill's
   `references/publish.md`), not by re-planning trips.
3. **Design systems live in Claude Design**, not in any repo. A repo that uses
   one commits a verbatim `tokens.json` plus generated `tokens.css`, with a test
   that fails on drift, and pulls updates itself. No repo reads tokens from
   another repo.
4. **Two sites, two jobs.** `espen.hk` presents all your work, most of which
   has no frontend. `espenhk.github.io` indexes only the repos that do. The
   portfolio marks repos with a live page and links to the index.
   A repo with the `unlisted` topic is hidden from both.

## Live URL rule

A repo's live page is its GitHub **Website** field if set, otherwise
`https://espenhk.github.io/<repo>/`. Both the index and the portfolio use
this rule, so they always agree.
