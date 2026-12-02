# AGENTS.md

This file provides guidance to AI coding assistants working with code in this repository.

## Project Overview

Infrahub AI/DC Solution — a reference implementation for automated data center network management. Provides generators, transforms, and artifact definitions for creating network fabrics, pods, and racks using the Infrahub platform.

## Commands

All commands use `invoke` (aliased as `inv`). Dependencies managed with `uv`.

```bash
uv sync --all-packages          # Install dependencies

inv start                       # Start Infrahub stack (docker compose)
inv stop                        # Stop containers
inv destroy                     # Stop and remove everything including volumes
inv restart [--component=NAME]  # Restart all or specific service
inv build [--no-cache]          # Build Docker image

inv load                        # Full load: schema → menu → objects → repository
inv load-schema                 # Load schemas only
inv load-menu                   # Load menus only
inv sandbox-setup               # Public sandbox entry point: register the repository, wait for its import, load triggers.yml

inv lint                        # Run all linters (rumdl, yamllint, ruff, mypy) — mirrors CI
inv lint-ruff / lint-mypy       # The two python-lint gate steps, separately
inv lint-yaml / lint-markdown   # The yaml-lint and markdown-lint gates
inv format                      # Format with ruff

inv test-unit                   # Everything that needs no deployment — the fast gate
inv test-integration            # --tier=core (default) or --tier=full
inv test                        # Run pytest over everything

inv test-version --version=X    # Integration suite against one Infrahub version
inv compare-versions            # Two full stacks, sequentially, then diff the results
```

Run a single test: `pytest tests/unit/test_computed_attribute.py`

### Version testing

The integration suite runs against any Infrahub release; `INFRAHUB_BASE_VERSION` is the only knob.
A release older than the repo targets needs no hand-edited config — the stack clones a version-adapted
copy of the repo. Full guide: `dev/guides/compare-infrahub-versions.md`.

Set `PYTEST_DEBUG_TEMPROOT` to a disk-backed path before a long session. Pytest's default temp root is
often tmpfs, and three of the four integration classes clone a repo per class.

## Architecture

### Core Library (`src/infrahub_solution_ai_dc/`)

- `checksum.py` — `Checksum`: the digest a generator stamps on a `GeneratorTarget` to drive the next tier. Two id sources (`over_session` / `over_contents`), one stamping rule (write only on change; the caller decides group tracking)
- `protocols.py` — Auto-generated typed node definitions from Infrahub schemas
- `cabling.py` — Cabling plan algorithms
- `addressing.py` — IP addressing utilities
- `sorting.py` — Device/interface sorting utilities
- `overlay.py` — Overlay helpers: route-target/route-reflector logic, iBGP EVPN session upserts, segment-to-leaf placement
- `servers.py` — Server helpers: least-utilized rack + free-port selection, fail-loud service/placement validation, eBGP (`ipv4_unicast`) session upserts
- `vendors.py` — Vendor resolution: maps a device's manufacturer to its `{vendor}_devices` group (fail-loud)
- `clusters.py` — Cluster peering: turns plain per-member values (`MemberFacts`) into ordered Cilium peering records; owns eligibility and the ordering across members (by `node_selector`); pure, no client, no SDK node shapes

### Generators (`generators/`)

Five generators that create infrastructure objects via `InfrahubGenerator`:

- `generate_fabric.py` — Creates super-spine devices for a fabric; allocates the overlay ASN
- `generate_pod.py` — Creates spine devices for a pod; materializes iBGP EVPN sessions
- `generate_rack.py` — Creates leaf devices for a rack; allocates VTEP loopbacks
- `generate_tenant.py` — `OverlayGenerator` (registered as `generate-tenant`, targets the `tenants` group): allocates overlay identifiers (VNI/VLAN/ASN/route target) and materializes tenant/VRF/segment placement
- `generate_server.py` — `ServerGenerator` (registered as `generate-server`, targets the `server_services` group): connects an L2/L3 `NetworkServerService` to a leaf — picks rack/port, cables it, and for L3 allocates a /31 + server ASN and upserts paired eBGP sessions

Each generator has a paired `.gql` query file and a `*_query.py` generated query model file. Configured in `.infrahub.yml`.

### Transforms (`transforms/`)

- `cabling_plan.py` — CSV cabling plan generation (`InfrahubTransform`)
- `computed_interface_description.py` — Interface description transform
- `cilium_manifest.py` — `CiliumManifest` (`InfrahubTransform`): renders a Kubernetes cluster's Cilium BGP manifest as multi-document YAML — one `CiliumBGPClusterConfig` per eligible L3 member plus one shared `CiliumBGPPeerConfig` and `CiliumBGPAdvertisement`. The transform reads the query result into `MemberFacts`: it selects the member's `ipv4_unicast` session and the leaf port it is cabled to, walking the server's interfaces in name order so `peerAddress` stays stable when a member has more than one cabled port (do not drop that sort). `clusters.py` then decides eligibility and orders across members; the rest of this module only maps to Cilium field names. `.infrahub.yml` wires it to an `application/yaml` artifact (`Cilium BGP Manifest`) targeting the `kubernetes_clusters` group.
- `templates/startup_config_{cisco,arista,dell,juniper}.j2` — Per-vendor Jinja2 templates for device startup configs. `.infrahub.yml` wires one Jinja2 transform and one artifact definition per vendor, each targeting the matching `{vendor}_devices` group.

### Tests (`tests/`)

- `unit/` — pure-Python tests, no containers; the fast gate.
- `integration/` — four classes, each spinning its own Infrahub stack via `infrahub-testcontainers`.
  Expect ~35 min for the full suite: three of the four classes drive the whole fabric → pod → rack
  cascade, because the overlay and server-service assertions need real leaf devices.
- `integration/stack_config.py` — resolves the stack image and tag from the environment and the installed `infrahub-testcontainers`.
- `integration/cascade.py` — the shared cascade machinery (`provision_fabric_cascade`,
  `load_trigger_rules`, condition-based `wait_until`/`stays_false`). Use it rather than re-deriving the
  setup: `triggers.yml` is loaded by neither `inv load` nor repository sync, and every rule is
  `branch_scope: other_branches`, so nothing cascades on `main`.
- `integration/repo_source.py` — builds the version-adapted copy of the repo that the stack clones
  (strips `watch:` for pre-1.11 targets, keeps virtualenvs out of the copy).
- `perf.py` — local-only timing capture, inert unless `AI_DC_PERF_OUT` is set. Deliberately not the
  bundled testcontainers performance plugin, whose `send_results` POSTs to a public URL by default.

`dev/compare_runs.py` diffs two result files; `dev/compare_versions.sh` drives a full two-version run.

### Data Files

- `schemas/` — Infrahub schema definitions (YAML), including `overlay.yml` (Tenant/VRF/Segment), `routing.yml` (BGP sessions) and `kubernetes.yml` (Kubernetes cluster)
- `objects/` — Object data files loaded in numbered order (01-12) by `inv load`
- `queries/` — Standalone GraphQL queries that belong to no generator or transform: `artifact_ids.gql` (registered as `ArtifactIDs`), which external consumers poll at `/api/query/ArtifactIDs` for artifact id, storage id and checksum
- `triggers.yml` — Top-level trigger rules (`CoreGeneratorAction` + `CoreNodeTriggerRule`); **not** loaded by `inv load`, loaded manually after repository sync, or by `inv sandbox-setup`
- `data/` — Supplementary data **not** loaded by `inv load`: `permissions.yml` (operator account/roles) and `tenant-red.yml` (a second, day-two overlay tenant); load manually with `infrahubctl object load`
- `menus/` — UI menu definitions
- `.infrahub.yml` — Registers all generators, transforms, queries, and artifact definitions

### Editions

`INFRAHUB_EDITION` (`community`, the default, or `enterprise`) is the single knob selecting which
Infrahub edition the stack runs. `tasks.py` derives the compose file URL, the base image the
`Dockerfile` extends, the runtime user that image expects, and the name of the image this project
builds (`opsmill/infrahub-solution-ai-dc` vs `opsmill/infrahub-enterprise-solution-ai-dc`) — the
compose file and `Dockerfile` only read the variables it exports. Every Compose-driving task also
accepts `--edition`. `docker-compose.yml` is committed per edition; the tasks fail loud rather than
run a mixed stack when it does not match.

### Agentic Layout

- `.agents/skills/` — vendor-neutral source of truth for AI agent skills: the `infrahub-*` skills (installed from `opsmill/infrahub-skills`, pinned in `skills-lock.json`) and the `speckit-*` skills
- `.claude/skills` — committed symlink view of `.agents/skills` for Claude Code discovery
- `.mcp.json` — committed MCP client config for the `infrahub-mcp` sidecar in `docker-compose.override.yml`: how agents reach live Infrahub data (`mcp__infrahub__*` tools; token from `INFRAHUB_API_TOKEN`)
- `.specify/` — spec-kit workflow engine (constitution, templates, scripts)
- `dev/` — human-facing reference: `adr/` (MADR decision records), `guides/`, `guidelines/`, `knowledge/`.
  Read `guides/compare-infrahub-versions.md` before qualifying a release, and
  `knowledge/generator-cascade-troubleshooting.md` before concluding anything from a half-built fabric —
  the usual causes are configuration or host pressure, not the platform.

## Code Style

- Python >=3.11, target 3.12
- Ruff with `select = ["ALL"]`, key ignores: D (docstrings), CPY (copyright), PT (pytest), FBT, PLR
- Line length: 120 (ruff), 150 (pycodestyle max)
- mypy strict mode (`disallow_untyped_defs = true`)
- Double quotes, 4-space indent
- Async/await throughout generators and transforms
- yamllint with 140 char line length

## Key Patterns

- Generators inherit `InfrahubGenerator` and implement `async def generate(self, data: dict)`
- Transforms inherit `InfrahubTransform`, implement `transform()` returning artifact content
- Change detection goes through `checksum.Checksum`, never a hand-rolled hash: the digest is order-independent over an id set, and a stamp is written only when it changes (re-stamping an identical value re-fires the generator's own trigger). `RackGenerator` stamps nothing — the rack is the last tier of the cascade
- GraphQL queries live alongside their Python files as `.gql` files
- Query response models (`*_query.py`) are generated — do not edit manually

## Changelog and releases

Record release-worthy changes as Towncrier fragments under `changelog/`: `<issue>.<type>.md`, or `+<slug>.<type>.md` without an issue. Types are `security`, `removed`, `deprecated`, `added`, `changed`, `fixed`, and `housekeeping`. Preview with `uv run towncrier build --draft --version X.Y.Z`. Use `ci/skip-changelog` only when no entry is needed.

Ordinary pull requests to `main` carry exactly one `changes/major`, `changes/minor`, or `changes/patch` label. Those labels calculate the next release version. A pull request labelled `ci/skip-changelog` needs none and does not change the version. Generated release pull requests are exempt.

Dispatch **Auto bump version** on `main` to prepare a release. The first release needs an explicit version because no release tag exists yet; later versions can come from merged PR labels. The workflow updates `pyproject.toml` and `uv.lock`, assembles `CHANGELOG.md`, and opens a `chore(release)` pull request. Add a release-notes page and sidebar entry to that PR. A human reviews and merges it; the merge creates the `v<version>` tag and GitHub Release. Do not bump, build, tag, or publish directly on `main`.

Release-notes pages belong under `docs/docs/solution-ai-dc/release-notes/` and are listed explicitly in `docs/sidebars/sidebars-solution-ai-dc.ts`. Dependabot pull requests use `changes/patch`. The Infrahub and infrahub-sdk bump pull requests that `update-infrahub.yml` opens carry `ci/skip-changelog` and `dependencies`, so they need no fragment and do not change the next version.
