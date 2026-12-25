---
name: inventory-before-create
description: >-
  Provisions nothing before auditing what already exists. Use BEFORE starting,
  deploying, launching, or configuring ANY server, service, API, daemon,
  database, port, seed, config file, or launcher: discover the canonical
  instance from specs/docs/settings, probe it live, and only then consider
  creating anything new — with the owner's explicit approval. Trigger words:
  start server, deploy, run service, "the balance is 0", "it doesn't work",
  set up an environment, open a port, generate keys/seeds/configs.
---

# Inventory before create

A running system is usually already somewhere. Starting a parallel instance
of something that exists is not "helping" — it is a second source of truth,
and it will be found. Prove absence before creating.

## Hard rule

Never provision (start/launch/deploy/create/seed/configure) any of:
server, service, daemon, HTTP endpoint, database, port binding, wallet/seed
key, config file, launcher, scheduled job — until steps 1–3 are DONE and,
if anything is ambiguous, the owner has approved. Skipping discovery because
"it's faster to just run one" is exactly the failure mode this skill exists
for.

## Step 1 — the answer is already written somewhere

Grep the canonical places FIRST, in this order, for the service name,
domain, port, and product word:

1. `specs/`, `docs/`, `README.md`, `AGENTS.md`, `ONBOARDING*.md`, runbooks.
2. The app's own defaults — GUI source, `app.py`, client modules
   (a default URL string in the UI is the canonical deployment address).
3. Persisted settings of the running app (`%APPDATA%`/config files).
4. Git history and `.gate/`, `build/` notes of past waves.

The grep that finds a canonical URL takes seconds and settles the question.

## Step 2 — probe the found instance live

`curl` its health/endpoint (`/healthz`, `/api/info`, banner). A live
`{"ok": true}` from the documented URL means: it exists, use THAT, and point
everything else at it. Record the exact evidence in the report.

## Step 3 — inventory what is already running

On each known host: processes and listeners
(`tasklist` + `netstat -ano | grep LISTEN` on Windows; `ps aux`,
`ss -ltnp` on Linux). Check for systemd/ssh/nohup leftovers. A port you are
about to bind may already belong to something.

## Step 4 — only then create, and create small

If the audit proves the thing genuinely does not exist, say so with the
evidence, state what will be created and where, and get owner approval for
anything outward-facing or long-lived. Never silently create: dev configs
that shadow production ones, seeds/keys for already-seeded services,
launchers, extra databases.

## If you already created a duplicate

Kill it immediately, delete every artifact you added (configs, seeds,
launchers, logs), leave the legitimate instance untouched, and report
plainly what was wrong and what the canonical thing is.

## Incident lesson (2026-12-25, Octet)

Wallet said "exchange balance 0" → the fix started a local exchange server
on PC1 with a fresh dev config and seed. The production exchange was
already live at `https://octethq.store` — documented in `specs/
WALLET-EXCHANGE.md` and set as the GUI default in `app.py` one grep away.
Two minutes of Step 1 would have prevented the entire duplicate. "Balance
is 0" almost always means "you are not logged into / funded on the EXISTING
service" — not "the service is missing".
