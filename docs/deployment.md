---
title: Deployment
summary: Two environments on Netlify and Neon: main deploys to devel, the newest release branch to production.
related: [architecture, image-cleanup, emails, notifications]
code: [.github/workflows/release.yml, netlify/functions/]
---

# Deployment

There are two environments. Each one has its own Netlify site and its own Neon branch.

| Environment | URL                    | Deployed from           | Netlify production branch | Neon branch |
| ----------- | ---------------------- | ----------------------- | ------------------------- | ----------- |
| Devel       | app.devel.geekpower.cz | `main`                  | `main`                    | `devel`     |
| Production  | app.geekpower.cz       | the newest `release/NN` | `production`              | `main`      |

Real data lives only in production. `devel` and local development (`.env.local`) use the Neon `devel` branch, a copy of production that "Reset from parent" in Neon refreshes.

## Branches

- Feature branches merge into `main` through a PR. Every push to `main` deploys devel.
- A release is a new `release/NN` branch made from `main` (`release/01`, `release/02`, …, numbered with two digits so they sort). Creating it deploys production.
- A fix to the current release is a PR into the newest `release/NN`. Merging it deploys production again. Merge the fix into `main` too.

## Flow: a release

```mermaid
sequenceDiagram
  participant D as Developer
  participant G as GitHub
  participant A as release.yml (Actions)
  participant P as Netlify production site
  participant V as Netlify devel site
  D->>G: push main
  G->>V: build main → app.devel.geekpower.cz
  D->>G: create release/04 from main (or merge a PR into it)
  G->>A: push to release/**
  A->>A: newest release branch, and still its newest commit?
  A->>G: force-push that commit to `production`
  G->>P: build production → app.geekpower.cz
```

Netlify can publish only one fixed branch per site, so `release.yml` moves the `production` branch to the release commit instead. Never commit to `production` by hand. A push to an older release branch, or a re-run of an old run, is ignored (the run shows a warning), so it can't roll production back. A run that moved `production` says so on its summary page. To roll back, use "Publish deploy" on an earlier deploy in Netlify.

## What differs on devel

Set in the devel site's environment variables (see the list in `AGENTS.md`):

- `DATABASE_URL`: the Neon `devel` branch. `AUTH_SECRET`: its own value. `APP_URL`: https://app.devel.geekpower.cz.
- `EMAIL_REDIRECT_TO`: always set. The copied data holds real people's email addresses.
- `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`: left out, or keys of its own. The copy holds real users' push subscriptions, which production's keys would reach.
- Cloudinary: a separate account. Without one, leave `CRON_SECRET` unset: both sites' production deploys run the daily [image-cleanup](image-cleanup.md), and devel's would delete production images its database doesn't mention.
- `PUBLIC_API_ALLOWED_ORIGINS`: empty unless a website test copy calls it. The public website always talks to production.

Schema changes from `db/` run on the Neon `devel` branch first and on production when the release that needs them goes out.

The `lang` and `gp-theme` cookies live on geekpower.cz, so devel shares them with production and the website. Sign-in sessions are per host.
