# AGENTS.md: Neon Drift

## What it is
Quick arcade game: steer a neon ship, grab amber orbs, dodge magenta shards.
Live URL: https://neon-drift-team-think.vercel.app/ · Vercel project `neon-drift`, team `team-think`.
Static site (`index.html`); high scores in browser `localStorage`.

## Branches
- Live branch: `main`. Never push to it directly; open a PR.
- Agent branches: `<agent>/<topic>`.
- One active agent per project: check latest commit, open PRs and Status below before starting.
- GitHub Issues is the shared to-do list; comment "taking this" and link the PR.

## How production deploys
Vercel project is Git-linked; production deploys from `main`. Production moves only when
Burak asks: merge the reviewed PR, then verify the live URL. Every PR should carry a
Vercel preview link so Burak can try the change first.

## Rollback
`git revert` the merge commit and redeploy, or Vercel instant rollback to the previous
deployment ID recorded in the PR. Each PR records the current live deployment ID.

## Hard rules
- Keep it dependency-free static unless Burak agrees otherwise.
- No accounts, tracking or external services without Burak's OK.

## Secrets
None known. Never commit secret values.

## Status (update at the end of every session)
- Last change: 2026-12-13, Muse, commit `8da1845bf9e11f87b1a85f7d963d10ffd5224a27` (initial game)
- In progress: AGENTS.md addition, branch `muse/agents-md` (2026-12-14)
- Waiting on Burak: PR review/merge
