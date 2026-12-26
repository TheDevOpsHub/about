# Deployment Guide

## Local development

```bash
npm install
npm run dev
```

`npm run dev` renders from whatever is already in `data/github.json` (committed to the
repo) -- no `GITHUB_TOKEN` needed for day-to-day frontend work.

## Build

```bash
npm run build          # fetches live GitHub data, then next build
npm run build:nofetch  # renders from the committed data/github.json only
```

`npm run build` needs a `GITHUB_TOKEN` env var to avoid the unauthenticated GitHub API rate
limit (60 requests/hour is enough for one run, but not for repeated local builds):

```bash
GITHUB_TOKEN=$(gh auth token) npm run build
```

The token only needs public-repo read access -- the workflow's built-in
`secrets.GITHUB_TOKEN` is sufficient in CI, no PAT required.

## GitHub data refresh

`scripts/fetch-github-data.mjs` fetches the `TheDevOpsHub` org repos (paginated) and the 7
curated `tungbq` repos (individually, by name), merges them against
`content/projects.ts`, and writes `data/github.json`.

- A curated repo that no longer exists on GitHub (renamed, deleted, made private) **fails
  the build** -- `MissingCuratedRepoError`. This is a content bug: fix the `repo`/`owner` in
  `content/projects.ts`.
- A transient failure (network, 5xx, rate limit) falls back to the committed
  `data/github.json` and the build continues with a warning.
- `.github/workflows/build.yml` runs the fetch weekly (`schedule`, `0 5 * * 0` UTC) and
  commits the refreshed `data/github.json` if it changed.

## Publishing

This repository does not publish the site. [`tungbq/devops-hub`](https://github.com/tungbq/devops-hub)
checks out `main`, runs the tests and the build, and publishes to
https://devopshub.tungbq.dev with GitHub Pages. It runs daily; to publish a merge right away,
run its *Publish devopshub.tungbq.dev* workflow.

The publisher lives there because `tungbq.dev` is verified on a personal account, so this
organization's repositories cannot use its subdomains on GitHub Pages. DNS is a `CNAME` at
Cloudflare, DNS only, and GitHub issues the certificate.

`.github/workflows/build.yml` here builds every push to `main`, so a broken change shows up
before the publisher picks it up.

## Verifying a release

After publishing:

```bash
for r in "" projects/ learning-paths/ about/ sitemap.xml robots.txt; do
  echo "$(curl -s -o /dev/null -w '%{http_code}' https://devopshub.tungbq.dev/$r)  /$r"
done
curl -s https://devopshub.tungbq.dev/ | grep -cE 'probely-verification|insight-app-sec|G-42PBMZ1BRC'
```

Also check that Google Analytics (`G-42PBMZ1BRC`) registers a pageview.

`index.html` is still in the tree as a content fallback. It is harmless (the publisher serves
`out/`, not the repo root) and can be deleted whenever there is confidence in the new site.

## Rollback

```bash
git revert <squash-commit>
git push origin main   # then run the publish workflow in tungbq/devops-hub
```

To go back to the pre-Next.js page, revert the PR #14 squash commit, which restores
`index.html` as the site root.
