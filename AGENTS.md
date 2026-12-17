# AGENTS.md — Postroom

Instructions for coding agents working in this repo. Humans start at `README.md`; this file is the
canonical agent guide (`CLAUDE.md` imports it).

## What this is

- A hand-rolled mail server + webmail for **d3cloud.io only**: SMTP in/out, submission, IMAP,
  CalDAV/CardDAV, ManageSieve and every auth check (SPF, DKIM, DMARC, ARC) written from scratch.
- A public Apache-2.0 **learning build**: the point is to understand every part, so protocols,
  parsers and auth checks are written here, not wrapped. `demers.dev` stays on Outlook and is out of
  scope forever. Live since 2026-09-28 (see README).
- Stack: Node 22 (ESM, TS strict) · pnpm 10 workspaces · Express · Prisma + PostgreSQL 16 ·
  React 19 + Vite + `@d3cloud/ui` · Vitest · fast-check · Jazzer.js (nightly) · Playwright ·
  Docker Compose · Shipyard deploys · AWS Lightsail edge (us-east-1) + WireGuard · Cloudflare Tunnel
  (web/DAV), Worker (canary, not written yet).
- Monorepo (`pnpm-workspace.yaml`): `apps/*`, `packages/*`, `workers/*`, `e2e`, `security/*`.

## Setup

Prerequisites (from `.nvmrc`, `package.json` `engines`/`packageManager`, CI):

- Node `22.13.0` (`.nvmrc`; `engine-strict=true` in `.npmrc` refuses other versions)
- pnpm 10 (`packageManager: pnpm@10.34.5`)
- PostgreSQL 16 only for integration tests; Docker only for the composed stack / e2e

```bash
pnpm install --frozen-lockfile   # as CI does; runs `prisma generate` for @postroom/db
pnpm build                       # = pnpm -r build, topological: a clean build works in one command
```

Verify: `pnpm lint && pnpm typecheck && pnpm test` passes.

- `pnpm-workspace.yaml` enforces a supply-chain policy: nothing published in the last 7 days
  (`minimumReleaseAge`), no provenance downgrades, no exotic transitive sources. Only `esbuild`,
  `argon2` and `@prisma/engines` may run install scripts. A fresh dependency version will be refused
  — that is the policy working, not a bug to bypass.
- Workspace packages export a `source` condition pointing at `src/`: tests, typecheck and `tsx`
  resolve siblings from source; `tsc -p tsconfig.build.json` (and the image) resolve built `dist`.

## Environment

Never invent or commit values. `.env`/`.env.*` are git-ignored; `.env.example` lists names only.
Every daemon reads env through `@postroom/daemon`'s `envString`/`envInt`: **blank or missing means
the default**, never zero or empty string.

Dev / test / CI (safe to set locally):

| Var | Used by |
|---|---|
| `DATABASE_URL` | Prisma, every daemon, `pnpm test:integration` (needs a PostgreSQL 16 role that can `CREATE DATABASE`: each suite makes and drops a throwaway `pst_test_*` DB) |
| `SHADOW_DATABASE_URL` | CI's migration drift check (`prisma migrate diff`) |
| `POSTGRES_PASSWORD` | compose's postgres service (defaults to a dev value) |
| `E2E_KEK` | required by `docker-compose.e2e.yml` (base64 of 32 random bytes; CI: `openssl rand -base64 32`) |
| `POSTROOM_URL` | Playwright base URL (default `http://127.0.0.1:3300`) |
| `POSTROOM_E2E_SEED` | mounts `POST /api/admin/dev/seed`; **e2e only, never set anywhere else** |
| `IMAGE_PROXY_ALLOW_PRIVATE` | e2e only, together with `POSTROOM_E2E_SEED` |
| `RELAY_ALLOW_LOOPBACK_HTTP` | allows an http push relay on loopback; CI's mock relay only |
| `FUZZ_SEED`, `FUZZ_SECONDS` | fuzz smoke / nightly scripts |

Host secrets and config (from `.env.example` and `docs/runbooks/`; production values live only on the host — **ask the user, never
fabricate**): `POSTROOM_KEK`, `SESSION_SECRET`, `PASSWORD_PEPPER`, `D3AUTH_ISSUER`,
`D3AUTH_CLIENT_ID`, `D3AUTH_CLIENT_SECRET`, `WG_PRIVATE_KEY`, `WG_EDGE_PUBLIC_KEY`,
`WG_EDGE_ENDPOINT`, `EDGE_PEER_ADDRESS`, `ACME_DNS_TOKEN` + `ACME_DOMAINS` + `ACME_CHALLENGE_ZONE`
(see `docs/runbooks/acme.md`), `SPAMHAUS_DQS_KEY`, `SES_SMTP_USER`, `SES_SMTP_PASSWORD`,
`SES_REGION`, `SES_SNS_TOPIC_ARNS`, `SES_SNS_REGION`, `BACKUP_BUCKET`, `BACKUP_KMS_KEY_ID`,
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `BACKUP_KEK_PASSPHRASE`, `MAIL_RELAY_URL`,
`MAIL_RELAY_TOKEN`, `ALERT_TO`. Hostnames: `MX_HOSTNAME`, `WEB_ORIGIN`, `USERCONTENT_ORIGIN`,
`DAV_ORIGIN`.

Everything else (timeouts, caps, sweep intervals, ports — e.g. `SMTP_*`, `IMAP_*`, `DELIVERY_*`,
`DAV_*`, `BACKUP_*`, `ACME_*`, `ACCOUNT_PURGE_MS`, `DELIVERY_SES_DOMAINS`) is optional with a
default; read it in the daemon's `src/main.ts` / `src/config.ts` before changing behaviour.

## Commands

Exactly as CI runs them (`.github/workflows/ci.yml`):

```bash
pnpm lint                                   # eslint (strictTypeChecked) in every package; web adds d3-check-usage
pnpm typecheck                              # tsc --noEmit everywhere
pnpm --filter @postroom/api openapi:check   # apps/api/openapi.json matches the routes
pnpm check:corpus                           # no private corpus / stray .eml tracked
pnpm test                                   # unit (vitest project `unit`), all packages except e2e
pnpm build
pnpm test:integration                       # needs DATABASE_URL → PostgreSQL 16; one file at a time
pnpm fuzz:smoke                             # after `pnpm build`: seeded fast-check per parser + fixture replay
```

Single package / single test (vitest projects `unit` and `integration` come from `vitest.shared.ts`):

```bash
pnpm --filter @postroom/smtp-proto test
pnpm --filter @postroom/smtp-proto exec vitest run --project unit test/unit/command.test.ts
pnpm --filter @postroom/api exec vitest run --project integration test/integration/<file>.test.ts
```

Other scripts:

```bash
pnpm --filter @postroom/api openapi         # regenerate apps/api/openapi.json after route changes
pnpm --filter @postroom/db db:migrate       # prisma migrate dev — creates a new migration (needs DATABASE_URL)
pnpm --filter @postroom/<daemon> dev        # tsx --watch on src (unverified locally: needs DATABASE_URL + that daemon's env)
pnpm --filter @postroom/web dev             # Vite on :5373, proxies /api /auth /health to :3300
node scripts/fuzz-replay.mjs                # replay every fuzz fixture
node scripts/fuzz-nightly.mjs <target> [--seconds=60]   # Jazzer by hand, after pnpm -r build
```

Composed stack + e2e (what CI does; the app services have no `build:` key, so build the image first):

```bash
export E2E_KEK="$(openssl rand -base64 32)"
export COMPOSE_FILE=docker-compose.yml:docker-compose.e2e.yml
docker build -t ghcr.io/d3cloud-io/d3-postroom/server:local .
docker compose build wireguard
docker compose up -d --wait postgres
docker compose run --rm migrate
docker compose run --rm migrate seed
docker compose up -d --wait
./scripts/compose-smoke.sh
pnpm --filter @postroom/e2e exec playwright install --with-deps chromium
pnpm e2e                                    # Playwright against http://127.0.0.1:3300
docker compose down -v
```

## Definition of done

A change is finished when everything CI gates on would pass:

- `lint` job: corpus check, `pnpm lint`, `pnpm typecheck`, `openapi:check`, `pnpm check:corpus`
- `unit` job: `pnpm test`, `pnpm build`
- `integration` job: migration drift check (`schema.prisma` and `migrations/` agree) + `pnpm test:integration`
- `e2e` job: the composed stack, no host `ports:` in `docker-compose.yml`, `compose-smoke.sh`, Playwright (8 shards)
- `fuzz-smoke` job: `pnpm fuzz:smoke`
- `conformance` (d3-app-contract suite) when the suite image is pullable; skipped otherwise, never green
- `security.yml`: gitleaks over full history and semgrep (`p/typescript`, `p/nodejs`,
  `p/owasp-top-ten`, `p/jwt`, `.semgrep/postroom.yml`) with **zero findings**

Plus the repo's own rules: a parser change ships fast-check properties beside it; a wire-protocol
change (`smtp-in`, `submission`, `imap`, `dav`) includes a test proving bare LF/CR is still refused.

## Layout

| Path | What |
|---|---|
| `apps/` | daemons `smtp-in`, `submission`, `imap`, `managesieve`, `delivery`, `dav`, `api`, `worker`, `edge`; webmail `web` (served by `api`) |
| `packages/` | parsers and shared libs (`smtp-proto`, `mime`, `imap-proto`, `dav-proto`, `ical`, `vcard`, `sieve`, `auth-checks`, `crypto`, `db`, `daemon`, `push`, …) |
| `packages/db/prisma/` | `schema.prisma` and `migrations/` |
| `bin/postroom.mjs` | the image entrypoint: `postroom <daemon>`, `migrate`, `seed`, `backup`, `drill`, `acme` |
| `edge/` | Lightsail provisioning + cloud-init for the stateless forwarder |
| `fuzz/` | Jazzer.js targets, `corpus/` and `fixtures/` per parser; `fuzz/targets.json` is the registry |
| `fixtures/golden` | synthetic calibration mail — the only mail corpus ever committed |
| `security/adversarial` | adversarial test suite (the security gate) |
| `e2e/` | Playwright specs + `fake-issuer` |
| `docs/` | runbooks, DNS, security gate, `shipyard/postroom.yml`, `install/compose.host.yml`, D3 Auth manifest |
| `.semgrep/`, `zap/`, `.gitleaks.toml` | security scanner config |

Never hand-edit: `**/dist/`, `packages/db/src/generated/` (Prisma client), `apps/api/openapi.json`
(regenerate with `openapi`), applied migrations under `packages/db/prisma/migrations/`.

## Non-negotiables

- **Strict CRLF.** Only `<CRLF>.<CRLF>` ends DATA; bare LF/CR is a 5xx (PST-REQ-049, SMTP smuggling).
- **Stream everything.** 100 MB messages; no parser buffers a whole message (PST-REQ-050).
- **250 only after fsync + commit** (PST-REQ-060). `kill -9` after 250 never loses mail — a gating test.
- **No relay, ever**, from any source (PST-REQ-053).
- **Protocols accept app passwords only**, never the account password (PST-REQ-027).
- **PROXY v2 only from the edge's WireGuard peer**, and required on that path (PST-REQ-016).
- **Nothing public until the gate passes**; MX is published after it (PST-REQ-086). Outbound may go first.
- **The edge holds no mail and no keys.** TLS terminates at home.
- **Every mutation is audited** (PST-REQ-009). **No telemetry, no third-party scripts** (PST-REQ-159).
- **Sorting decisions always store their reasons.** No LLM in v1 (PST-ADR-007).
- **Postroom's own alerts go through the D3 Auth relay**, never its own queue (PST-REQ-096).
- **Dual login**: app-native (Argon2id + pepper + TOTP) and D3 Auth; identities link by (iss, sub), never email.
- **The private corpus is never committed** (PST-REQ-108). Only `fixtures/golden` (synthetic) is.

## Conventions

- One image, one entrypoint per daemon; the protocol daemons share the wireguard sidecar's netns.
- Parsers live in `packages/*` with fast-check properties beside them and a fuzz harness in `fuzz/`.
  A fuzzer crasher becomes a regression fixture before it is fixed (`docs/runbooks/fuzz-crasher.md`).
- Stay hand-rolled: no new dependency without a reason stated in the PR (what it replaces, why
  writing it is out of scope). The default answer is "write it" (`CONTRIBUTING.md`).
- Plan of record is Foreman project **PST**. Cite requirements and tasks by human ID in commit
  subjects (`PST-T-20.4: …`, `PST-REQ-049`, `PST-ADR-015`); prose subject saying what is now true.
  Non-task changes use `ci:` / `Fix:` style prefixes.
- A commit that adds a Prisma migration carries a `Shipyard-Migration: expand` trailer (others
  observed with `none`); CI's `images` job reads it into the image label. Schema changes are
  additive, so an image-only rollback stays safe.
- Branches are short topic names (`feat/…`, `fix/…`, `ci/…`, `test/…`, `fleet/…`); work lands on `main` by PR.
- No time estimates anywhere; T-shirt sizes only.
- Every GitHub Action is pinned to a commit SHA and every scanner image to a digest, never a tag.
  CI stays on GitHub-hosted runners: the repo is public.

## Rules / never do

- **Deploy only through Shipyard**, never by SSH, never `docker compose up` against host files
  (`docs/runbooks/deploy.md`; needs operator access to Shipyard). Don't deploy unless the owner asks.
- Merging to `main` publishes `sha-<40hex>` and `latest` images to GHCR (`images` job) — the deploy
  input. It does not deploy by itself; Shipyard does.
- The edge is rebuilt from `edge/`, never patched (`docs/runbooks/edge-rebuild.md`).
- Never edit an applied migration; Postroom never migrates on boot (`postroom migrate` is a
  one-shot Shipyard step).
- Never commit secrets, keys (`*.key`, `*.pem` are ignored), `.env`, or real mail (`corpus/`,
  `fixtures/private/`, `fixtures/spamassassin/`, stray `.eml`).
- `no-reply.d3cloud.io` belongs to Cloudflare Email Service (D3 Auth relay, Sarah Byrne form) and
  has its own DMARC `p=reject`. Never touch it.
- Never set `POSTROOM_E2E_SEED` or `IMAGE_PROXY_ALLOW_PRIVATE` outside e2e.
- Don't add a self-hosted runner, a port to the base `docker-compose.yml`, or a tag-pinned action.

## Gotchas

- DNS: always verify with `dig @1.1.1.1` — the local resolver on the owner's Mac has returned empty
  TXT answers.
- `docker-compose.e2e.yml` fails fast without `E2E_KEK`; `up --build` won't build the server image
  (no `build:` key) — `docker build -t ghcr.io/d3cloud-io/d3-postroom/server:local .` first.
- Without ACME configured (dev, CI) the mail daemons run without STARTTLS and report degraded on `/health`.
- argon2's native build must be allowed (it is, in `onlyBuiltDependencies`); without it hashing segfaults.
- Vitest resolves with conditions `source, node, default` — not `import`/`module`, or `pg` fails
  ("Class extends value [object Module]").
- `.env.example` names `ACME_CF_TOKEN`, but the code and `docs/runbooks/acme.md` read `ACME_DNS_TOKEN`.
- e2e waits out 30-second TOTP steps (the server burns each accepted step); that is why CI shards 8 ways.

## The native app contract (PST-P-19, PST-P-20)

D3 Constellation reaches Postroom through the D3 App contract (`D3Cloud-io/d3-app-contract`,
CON-ADR-003). All of it is `apps/api/src/auth/native.ts`, `native-sessions.ts` and `d3auth-bearer.ts`:

- `GET /.well-known/d3-app.json` — the manifest, endpoints on `webOrigin`. `d3auth` and `link` appear
  only while Sign in with D3 Auth is configured.
- `POST /api/auth/native/signin` — password (`202 {next: "totp", challenge}`), then `{challenge, totp}`
  for tokens, or `{challenge, recoveryCode}` → `403 reenrol_required` with a new secret, then
  `{challenge, enrolTotp}` replaces the authenticator, issues ten codes and ends every other session
  (CON-ADR-014). Throttles, attempt caps, decoy hashing and audit actions are the web sign-in's.
- `refresh` rotates through `native_refresh`; a replaced token presented again ends the session
  (`refresh_reused`). `revoke` and `me` take the Bearer access token. Refusals are problem+json.
- **A native session is a `session` row** with `native = true`, a device name, and a 15-minute
  access token as its `idHash` that never slides. A cookie only ever resolves a browser row and a
  Bearer token only a native one. The sessions screens list a native row while its refresh token is
  live (`liveSessionWhere`), so an idle phone stays visible and revocable.
- **D3 Auth tokens** are verified against the issuer's JWKS (issuer, `aud` = this origin, 60 s
  leeway, the SDK's algorithms) and mapped by `(iss, sub)` only. A linked token becomes a native row
  keyed by its own hash, expiring with it — so every route, SSE and step-up work unchanged — and is
  never listed: D3 Auth governs those devices. Unlinked is `identity_not_linked` at `me`;
  `POST /api/auth/native/link` proves the account once with password and code.
- `/api/auth/native/*` is exempt from the CSRF header (no cookie is read or set there), and so is any
  request carrying a Bearer token and no cookie.
- **Push** (PST-T-20.4/20.5, `packages/push`): `POST /api/push/native/register` takes the device's
  P-256 key and its relay registration; the send key is sealed under the KEK. A registration belongs
  to the native session that made it (cascade), or for a D3 Auth token to the identity link; a 410
  from the relay forgets it. Every notification is envelope v1 sealed to the device and signed with
  HMAC-SHA256 over `timestamp.body`. The worker pushes new Priority mail after filing, never awaited.
  Only https relays, except `RELAY_ALLOW_LOOPBACK_HTTP=1` for CI's mock relay.
- **Invites** (PST-T-20.2, `auth/account-lifecycle.ts`, `invite-accept.ts`): an admin invites from
  Admin › People (`/api/admin/people`, step-up) — an address at the primary domain, member or admin —
  and gets `https://<host>/invite/<token>` once (only the hash is stored; 7 days). The web page and
  `POST /api/auth/native/invite` (`endpoints.inviteAccept`) take the same two steps: `{token,
  displayName, password}` makes the account (token spent) → `{challenge, enrolment}`; `{challenge,
  enrolTotp}` enrols TOTP, issues ten recovery codes and a session (cookie, or native tokens +
  `recoveryCodes`). Unknown/used/withdrawn/expired is one `410 invite_invalid`; a policy miss is
  `422 weak_password` with a `detail`. A wrong code keeps the challenge (15 min). An account left
  without its authenticator is finished by the same token with the same password.
- **Deletion** (PST-T-20.3, PST-ADR-016): `POST /api/auth/native/delete-account`
  (`endpoints.deleteAccount`), Bearer only (native session or linked D3 Auth token; a cookie is
  `session_revoked`). Order: session → body → host-name confirmation (`422`) → throttle → TOTP
  (burned; `invalid_code`) → last owner (`409 last_owner`: the last enabled admin who can sign in) →
  `202 {graceUntil}` seven days out. At once: `disabled_at`, every session row, every app password
  revoked, every push registration gone. An admin restores it from Admin › People during the grace
  period. The worker's purge (`apps/worker/src/account-deletion/purge.ts`, `ACCOUNT_PURGE_MS`,
  hourly) then deletes messages releasing each blob reference — the last one crypto-shreds — and
  held sends, uploads, finished outbound mail, then the account row (its DAV data, keys, addresses
  go by cascade). Mail still queued outbound defers the purge.
- **Open in D3 Constellation** (PST-T-20.1, `apps/web/src/components/OpenInConstellation.tsx`): on
  Apple devices only, the reading toolbar's button and the phone bar's ⋯ menu open
  `d3constellation://<host>/postroom/message/<id>`.
- Conformance: `apps/api/test/conformance-server.ts` boots the api on a throwaway database — the
  conformance admin as the only owner, an unused member invite and a disposable member — and writes
  the suite's arguments (CI passes `--main-is-last-owner --invite-token --delete-*`); CI's
  `conformance` job runs `ghcr.io/d3cloud-io/d3-app-conformance:contract-1` against it, with no
  token; when the image cannot be pulled, `contract-suite` writes the reason to its summary and
  `conformance` is skipped, never green (CON-T-002).

## Related

- Foreman project **PST** (plan of record): 21 phases P0–P20, ADRs PST-ADR-001…016, risks
  PST-R-001…012. Phase status is in `README.md`.
- `D3Cloud-io/d3-app-contract` (native contract + conformance suite), D3 Auth (sign-in, alert mail
  relay), Shipyard (deploys), `@d3cloud/ui` (`matdemers1/d3-design-system` release tarball).
