# Conformance kit

One suite, any facade. `conformance.mjs` asserts the **intersection** of what
every implementation of the frozen apiproxy contract guarantees — currently
[ohdsh-api-facade](https://github.com/litestartup-com/dsh-api-gateway) (DSH
runtime, this repo) and
[pi-api-facade](https://github.com/litestartup-com/pi-api-facade) (Pi runtime).
It is deliberately not a copy of either repo's own suite: implementation-specific
extras (host fields, typewriter chunks, card chains) stay in `docker/smoke.mjs`,
`docker/probe-cards.mjs`, and each facade's tests.

Zero dependencies (it reuses `docker/probe-lib.mjs`, which carries its own
minimal RFC 6455 client); Node >= 20.

## Run it

```bash
SMOKE_BASE=http://127.0.0.1:8090 SMOKE_KEY=<api-key> node conformance/conformance.mjs
```

The kit itself is DSH-version-agnostic; the host line is chosen when the
standalone stack is built. To run the same assertions against a specific DSH
corridor, bake that version into the node image first:

```bash
DSH_VERSION=0.2.2-rc.5 bash docker/gen-env.sh   # writes .env with that version
docker compose up -d --build                     # image tag + profile = that DSH line
SMOKE_BASE=http://127.0.0.1:8090 SMOKE_KEY=<api-key> node conformance/conformance.mjs
```

Verified corridors (`DSH_VERSION` with a committed `docker/profile-lock` entry):
`0.2.0-rc.2` (default), `0.2.1-rc.5`, `0.2.2-rc.5`.

| Knob | Meaning |
| --- | --- |
| `SMOKE_BASE` / `--base` | front door or facade base URL (defaults from the repo `.env`, like the other probes) |
| `SMOKE_KEY` / `--key` | API key (defaults to `GW_KEY` from the repo `.env`) |
| `--cwd` / `CONFORMANCE_CWD` | host-side cwd for `session.create` (default `/workspace/conformance`; on a compose stack it is auto-created under the writable `/workspace` mount) |
| `--prompt` / `RUN_PROMPT=1` | additionally run one real turn: needs provider credentials on a real engine (spends tokens); free against the pi facade's fake engine |

## What it asserts

Carrier level: health open; missing/wrong key 401 (the body is NOT asserted —
this facade's provisioning flow advertises `POST /key` in its 401 while
pi-api-facade must never carry that hint; each repo asserts its own body
policy); whitelist fail-closed 403; malformed envelope and envelope/path
method mismatch are non-200.

Envelope level: `host.describe` version + `allowFullAccess`; `session.models`
catalog shape; create/list/history/pending/respond receipts; sandbox-mode
semantics (live pin ok, unknown session 409, bad mode rejected); mux refuses a
wrong key before the upgrade; uplink data frames close 1008 (downstream-only);
whitelisted-but-unimplemented methods answer with well-formed envelopes
(implemented **or** an honest error code — both pass).

With `--prompt`: one full turn — mux envelopes obey
`method === payload.type`; history contains `user/message`,
`assistant/message`, `turn/end`; the billing invariant (usage carries the DSH
field names `inputTokens`/`outputTokens`, `cost` never rides the wire — the
manager prices runs itself); a session that has run is listable. Note: a
**fresh, never-prompted** session is NOT required to appear in `session.list` —
DSH persists on create while Pi writes the session file only once the first
message exists (upstream design), and the manager never lists before prompting.

## CI

- This repo (GitHub mirror): the `docker` job runs the kit against the live
  gateway stack (wiring mode) as a matrix over every verified corridor —
  `DSH_VERSION ∈ {0.2.0-rc.2, 0.2.1-rc.5, 0.2.2-rc.5}`. Each row bakes its
  `DSH_VERSION` into the node image (`docker/Dockerfile`) from the committed
  `docker/profile-lock/<DSH_VERSION>.package-lock.json`, boots the compose
  stack, and runs the kit — the same contract assertions against three host
  lines. The 0.2.0 row keeps the existing default path intact.
- pi-api-facade: its `demos-stack` job clones this repo (pinned by commit) and
  runs the kit against the Pi facade with `RUN_PROMPT=1` (fake engine — free).

### Gitea CI (`.gitea/workflows/ci.yml`) — the PR gate on gitea.ohdsh.com

The `conformance` job runs the same pinned gate as a `matrix.dsh` over
`{0.2.0-rc.2, 0.2.1-rc.5, 0.2.2-rc.5}` (0.2.0 = default-corridor regression
guard; 0.2.1/0.2.2 = the two pinned corridors each run once). Each row: generate
`.env` with that `DSH_VERSION` → `docker compose build` (bakes the version and
installs from the committed profile lock) → `docker compose up -d --wait` → stack
smoke → conformance kit → tear down.

**Known limitation — the `dev` Gitea runner has no Docker daemon.** The runner is
a bare container (it must `apt-get install git` just to clone), so the conformance
gate cannot boot the compose stack in CI. The job therefore does a **loud** skip —
it emits a workflow annotation and a banner with the exact local command — it never
silently passes without running the kit. Until the runner gains a Docker daemon,
run the pinned gate locally before merging:

```bash
DSH_VERSION=0.2.2-rc.5 bash docker/gen-env.sh   # and 0.2.1-rc.5; 0.2.0-rc.2 for the regression row
docker compose build
docker compose up -d --wait --timeout 420
node docker/smoke.mjs
node conformance/conformance.mjs
docker compose down -v --remove-orphans
```

(`smoke.mjs` / `conformance.mjs` default their base URL and API key from the
`.env` that `gen-env.sh` writes — `HTTP_PORT` and a generated `GW_KEY` — so no
model key is required: wiring mode covers health/auth/whitelist/envelopes/mux.)

A red kit in either repo means the two facades have drifted apart on the frozen
contract. Fix the drift, not the kit — unless the contract itself moved, which
is a manager-side decision first.
