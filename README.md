# SirenTO

[![Measured JavaScript lines coverage](https://raw.githubusercontent.com/xtreme-nitin-ravindran/tps-dispatch-dashboard/coverage/lines.svg)](docs/validation.md#test-coverage)
[![Measured JavaScript branches coverage](https://raw.githubusercontent.com/xtreme-nitin-ravindran/tps-dispatch-dashboard/coverage/branches.svg)](docs/validation.md#test-coverage)
[![Measured JavaScript functions coverage](https://raw.githubusercontent.com/xtreme-nitin-ravindran/tps-dispatch-dashboard/coverage/functions.svg)](docs/validation.md#test-coverage)

## Overview

Fire and police calls, road restrictions, and transit alerts across Toronto.

SirenTO is an independent dashboard for exploring public Toronto Fire Services (TFS)
and Toronto Police Service (TPS) calls on a map, finding recent calls nearby, and
checking City of Toronto road restrictions and TTC service alerts. It brings these
sources together with searchable call history.

⚠️ **Locations are approximate, and the dashboard is intended for public curiosity—not
emergency decisions or real-time safety guidance.**

### ⚠️ Important data caveats

> [!WARNING]
> A public dispatch record:
>
> - is **not** proof that a crime occurred;
> - may be delayed, revised, reclassified, or cancelled;
> - may use an approximate/public location description;
> - may omit sensitive calls for privacy or operational reasons.
>
> **Do not combine this feed with other datasets to try to identify an individual, household, business, victim, caller, or suspect.**

### What it does

- Maps public Toronto Police and Fire calls.
- Shows TTC service alerts.
- Lets you search and filter calls, save locations, and share views.
- Finds recent calls nearby with **Hear sirens?** and **Near me** quick searches.
- Uses [public data sources](docs/product-and-sources.md#data-sources) from Toronto services and geographic reference providers.

**Malformed source data:** When the City road-restrictions feed contains an illegal JSON escape, SirenTO repairs only that escape so the feed can be read, and clearly identifies the repair as a SirenTO alteration. See the [source warning](docs/product-and-sources.md#malformed-source-data).

## Run locally

### Preview with live public data (recommended)

The public dispatch feed does not send a CORS header that permits a localhost
origin, so a plain static server cannot load live data in a browser. Use the
bundled preview server, which serves the repository and proxies only the two
public JSON feeds through the same origin:

```bash
cd tps-dispatch-dashboard
python3 scripts/preview-server.py
```

For a preview using saved feeds, place `current.json` and `ttc-diversions.json` in a local directory and run:

```sh
python3 scripts/preview-server.py --feed-dir .cache/preview-feeds
```

The preview reads those files on each request. Their timestamps and contents remain the saved snapshot until you replace the files.


Then open:

```text
http://localhost:8766
```

This is a development-only path; it binds to loopback and does not change any
deployed configuration. Pass `--port` to use a different port. Loopback origins
bypass the service worker, so every reload serves the working tree (no cache
bump or double reload during visual review).

### Static server (no live data)

For UI-only work that does not need the live feed, any static server works:

```bash
cd tps-dispatch-dashboard
python3 -m http.server 4173
```

or:

```bash
cd tps-dispatch-dashboard
npx serve . --listen 4173
```

Then open:

```text
http://localhost:4173
```

## Development

For contributions to this repository:

Develop on **`dev`** and run the [required checks](docs/validation.md#run-all-required-checks) before committing.
Before starting new work, synchronize your branch:

```bash
git switch dev
git pull --ff-only origin dev
```

### Pre-push checklist

Before pushing, run `npm run verify` (the canonical full-verification command) and confirm the checklist below. See [Testing and Validation](#testing-and-validation) below for full testing details.

- [ ] `npm run verify` passes end to end. (`npm run verify:fast` is an inner-loop aid only
      and does not satisfy this checklist.)
- [ ] The coverage command reports 100.00% lines.
- [ ] The coverage command reports 100.00% branches.
- [ ] The coverage command reports 100.00% functions.
- [ ] Regression-contract tests relevant to the changed code pass.
- [ ] Applicable Playwright browser suites pass; required device-specific validation is complete.
- [ ] Lint and syntax checks pass as applicable.
- [ ] `git diff --check` passes.
- [ ] `data/current.json` is unchanged unless intentionally modified.
- [ ] For changes to the TTC GTFS-RT vehicle-capture stack, the host-level
      deployment test passes.

## Testing and Validation

Tests check behavior, live data compatibility, coverage, and code quality. Fast mode gives feedback during development; before pushing, the full required checks and any applicable browser regressions must pass, with exactly 100% line, branch, and function coverage. Changes affecting Concourse tasks also require validation on the real worker.

A typical feature, update, or fix follows these testing steps:

- Add or update tests for the behavior you change.
- Run `npm run verify:fast`, using a targeted test file when useful, and iterate until it passes.
- Run `npm run verify` when the change is ready. Its coverage check must reach 100% for lines, branches, and functions.
- For UI layout or interaction changes, add or update Playwright regressions and run `npm run test:browser`.
- Before pushing, confirm all required checks pass for the final changes using the [pre-push checklist](#pre-push-checklist).

The checks and test suites are outlined below:

- **Fast feedback:** `npm run verify:fast` runs lint, syntax, and offline tests during development. It does not replace full verification. See [fast mode](docs/validation.md#fast-inner-loop-verification).
- **Docker test environment:** Use the pinned Docker toolchain to validate the current working tree. See [Docker setup and image freshness](docs/validation.md#docker-test-wrapper).
- **Unit and regression tests:** Deterministic offline tests check application behavior in UTC and America/Los_Angeles. See [offline suites](docs/validation.md#offline-suites) and [regression guidance](docs/regression-contracts.md).
- **Python tests:** Fixture-based tests check geographic-data preparation and coverage badges. See [Python tests](docs/validation.md#python-tests).
- **Live-source integration tests:** Check that external feeds remain compatible with the application. See [live-source tests](docs/validation.md#live-source-integration-tests).
  - **⚠️ Requires internet access 🌐**
  - **⚠️ Tests may fail because upstream data is unavailable or malformed 🚫**
- **Browser tests:** Playwright checks rendered layout and interaction; device-specific issues also need testing on the reported device. Assert against actual rendered DOM, geometry, or state where possible — computed geometry (padding, edge offsets, stacking), not only DOM text, is visible-acceptance evidence, because a shared chrome class can be silently overridden by a later equal-specificity rule in another context (Story 74: `.disruption-item` padding overrode `.closure-detail` inside Leaflet popups). See [browser testing](docs/browser-tests.md).
- **Deterministic fixture URLs:** [fixtures](docs/fixtures.md) catalogs every loopback-only fixture query parameter (incident audit states, TTC fixture modes, UX reliability delays) used by the rendered-browser suites and visual review.
- **Visual probe:** `node scripts/visual-probe.js [fixture-url]` prints the computed popup geometry a rendered-browser acceptance needs (headless Chromium against the preview or deterministic server).
- **Coverage:** JavaScript line, branch, and function coverage must each reach 100%. See [coverage requirements](docs/validation.md#test-coverage).
- **Linting and syntax:** ESLint, Ruff, ShellCheck, and JavaScript syntax checks catch code errors. See [linting](docs/validation.md#individual-linters) and [syntax checks](docs/validation.md#javascript-syntax-checks).
- **Before pushing:** `npm run verify` runs the required full checks. Applicable browser tests run separately and must also pass. See [full verification](docs/validation.md#run-all-required-checks) and the [pre-push checklist](#pre-push-checklist).
- **Test inventory:** Browse the [test inventory](docs/validation.md#test-inventory) for what the suites cover and how test membership is determined.
- **Requirement traceability:** Every test is classified as either a `STORY-*` delivery increment or an explicit `INFRA-*` area, with the ID in the test name and in `test/requirements.map.json`. `scripts/check-requirement-coverage.js` enforces this as part of `npm run verify`. Prefix test names with bracketed IDs (for example `[STORY-4]`), and register every ID in the file's map entry. Infrastructure tests use one of the enumerated `INFRA-*` areas rather than an invented story ID; bounded legacy exemptions live only in `test/requirements.pending.json`.

  | `INFRA-*` area | Covers |
  |---|---|
  | `INFRA-DOCKER` | Docker test image and the working-tree wrapper |
  | `INFRA-VERIFY` | The `npm run verify` orchestration |
  | `INFRA-CI` | CI strategy, promotion, and pipeline configuration |
  | `INFRA-PUBLISH` | Data publication and the R2 sink |
  | `INFRA-BROWSER` | Playwright browser suites and the runner |
  | `INFRA-ASSETS` | Frontend asset versioning and cache busting |
  | `INFRA-PWA` | PWA metadata, manifest, and install scope |
  | `INFRA-WATCH` | Watch backend and notification delivery |
  | `INFRA-TTC-PIPELINE` | TTC capture and geometry pipeline |
  | `INFRA-LINT` | ESLint, Ruff, ShellCheck, and syntax checks |
- **Frontend asset bumps:** Run `npm run bump:asset-version -- --asset <tag> --cache <sirento-shell-vN>` on the host because it mutates source files; the Docker wrapper mounts those files read-only. Then run the asset-version agreement test through the Docker wrapper and inspect the diff. Repository validation remains in Docker.
- **Development snapshot:** Generate local data for manual testing. This is not a validation check. See [snapshot generation](docs/validation.md#generate-a-development-snapshot).
- **Concourse worker validation:** The incident `update-and-publish` task and its scheduler configuration moved to the deployment repository in Story 79 (single-writer ownership). To verify a producer change, run it against the real worker with `fly execute` before promotion.
- **TTC GTFS-RT vehicle-capture test:** Deploy the TTC capture stack to an SSH-reachable host and verify it end-to-end. The deploy orchestration and its host-level e2e test live in the deployment repository since Story 79 (single-writer ownership).

## Web Notifications

Watch a chosen area for new or meaningfully updated calls.

- Enable **Watch this area** to opt in; notification permission is requested only after your action.
- Notifications identify the service and incident, with an approximate distance when available. Opening one reveals the incident in the dashboard.
- Routine refreshes do not trigger repeat alerts. Notifications exclude saved-location labels, watch coordinates, and subscription credentials.
- See [notification behavior, setup, and testing](docs/watch-api.md).

**Limitations:**

- Notifications require HTTPS, browser support, permission, and a configured notification service. On iOS/iPadOS, an installed Home Screen app is required.
- Matching runs every five minutes, so alerts may be delayed. Stale or unavailable feeds do not trigger notifications; an expired incident may no longer be available when opened.
- An alert does not indicate severity or confirm that a call is still active. Do not rely on notifications for emergency or safety decisions.

## CI and Data pipelines

Automation validates code changes and keeps the dashboard’s public data current. These are the pipelines used by this repository; other deployments can choose their own hosting and automation.

### Concourse

- Runs the primary data updates approximately every three minutes (serialized runs may take longer), fetching feeds and preserving call history.
- Publishes the incident snapshot (`data/current.json`) to R2; TTC geometry (`data/ttc-diversions.json`) is owned by the continuous capture stack (Story 79). Code validation runs in the protected promotion gate.
- See [data pipeline details](docs/data-pipeline.md).

### GitHub Actions

- Tests pushes to **`dev`**. Passing checks promote the tested commit to **`main`** through a protected pull request; GitHub Pages then publishes the site.
- Documentation-only changes can skip expensive application tests when the conservative CI classifier confirms they are safe. Required status checks still finish. See [documentation-only checks](docs/data-pipeline.md#documentation-only-changes).
- Failed checks stop promotion. Do not bypass protection or push application code directly to **`main`**.
- Publishes coverage badges and reports to the generated **`coverage`** branch; do not use it for development.
- See [data pipeline details](docs/data-pipeline.md) and [coverage reporting](docs/validation.md#test-coverage).
- Dependabot watches `npm`, the Docker test image (`docker/Dockerfile.test`), and the pinned GitHub Actions. Minor and patch bumps for `npm` and `github-actions` auto-merge through `.github/workflows/dependabot-auto-merge.yml`, while major bumps stay open for manual review; the `docker` ecosystem never auto-merges. The Ansible collection for the TTC deploy role, the Concourse scheduler, and its task moved to the deployment repository in Story 79 (single-writer ownership), so this repo no longer carries a Concourse Node image tag or a node-drift guard.

### Data storage

- Both data pipelines use code from **`main`** and publish to Cloudflare R2, an **S3-compatible object store**. R2 is the only publication target; the git `data` branch was retired.
- The dashboard reads the published incident and TTC data directly; data refreshes do not require a site deployment.
- Failed sources retain their last successful data and are marked unavailable. Keep generated snapshots out of code commits.
- See [storage and publication details](docs/data-pipeline.md#published-data-and-the-r2-sink).

## Deployment

The continuous TTC GTFS-RT vehicle-capture collector/processor runs as a Docker
Compose stack on a Linux host. Story 79 (single-writer ownership) split the
concerns: this repo owns the producer code, the build definition
(`deploy/Dockerfile`), and the consumer; the deployment repository owns the
orchestration (Compose + Ansible), credentials, and the host-level e2e test,
referencing this repo by contract paths.

## Windows WSL operator box

The Surface's Ubuntu WSL2 box is a **dev/edit/gate machine** for this repo:
git + the Docker-backed validation wrapper + the host-side rendered-browser
suites. Docker here is native `docker-ce` inside WSL (no Docker Desktop or
Rancher Desktop needed). Host Node only drives the `npm` entrypoints — the
canonical test toolchain runs inside the pinned Docker test image, and the
Playwright browser suites run on the host (see
[docs/browser-tests.md](docs/browser-tests.md)).

### One-time setup

```sh
# 1. User-local PATH for the pinned Node toolchain (no sudo toolchain).
cat >> ~/.bashrc << 'EOF'
# tps-dispatch-dashboard user-local Node (host-side browser suites + asset bumps)
export PATH="$HOME/.local/node/bin:$PATH"
EOF
mkdir -p ~/.local/node
```

### Toolchain (user-local, version-pinned to the repo)

```sh
# Node: the exact major the Docker test image pins (node:26-bookworm) —
# here pinned to the latest 26.x LTS, checksum-verified against the dist
# SHASUMS256.txt.
curl -fsSL -o /tmp/node.tar.xz https://nodejs.org/dist/v26.13.1/node-v26.13.1-linux-x64.tar.xz
curl -fsSL -o /tmp/node-shas https://nodejs.org/dist/v26.13.1/SHASUMS256.txt
expected=$(grep ' node-v26.13.1-linux-x64.tar.xz$' /tmp/node-shas | cut -d' ' -f1)
[ "$expected" = "$(sha256sum /tmp/node.tar.xz | cut -d' ' -f1)" ] || exit 1
rm -rf ~/.local/node && mkdir -p ~/.local/node && tar -xJf /tmp/node.tar.xz -C ~/.local/node --strip-components=1

# Playwright + Chromium: test-only, installed once without touching
# package.json or package-lock.json (docs/browser-tests.md).
npm install --no-save --package-lock=false playwright
npx playwright install chromium
```

The only sudo step is Playwright's Chromium system libraries
(`libnspr4`/`libnss3`/...); run it in an interactive shell because it asks
for your password:

```sh
npx playwright install-deps chromium
```

Then prove the box: `npm run verify:fast` (the first run builds the Docker
test image), then `npm run test:browser` for the rendered-browser suites.

### WSL gotchas

- **Broken credential helper from the Windows-side Rancher Desktop (or Docker
  Desktop) install.** Its `linux/bin` dir leaks into WSL's PATH via interop,
  including a `docker-credential-secretservice` that can't load `libsecret`
  here; docker then fails registry metadata loads with
  `error getting credentials - err: exit status 127`. Shadow it with a no-op
  helper (docker falls back to anonymous access; already applied on this box):

  ```sh
  cat > ~/.local/bin/docker-credential-secretservice << 'EOF'
  #!/bin/sh
  cat > /dev/null
  exit 0
  EOF
  chmod +x ~/.local/bin/docker-credential-secretservice
  ```
- **VPN MTU breaks image pulls and builds.** With the VPN up, `eth0` drops to
  MTU 1280 while the docker bridges stay at 1500, so container TLS handshakes
  time out. Pin the daemon's default MTU once (harmless when the VPN is off;
  already applied on this box):

  ```sh
  sudo tee /etc/docker/daemon.json > /dev/null << 'EOF'
  { "mtu": 1280 }
  EOF
  sudo systemctl restart docker
  ```
- **Transient registry EOFs on the first image build.** With the VPN up, the
  initial `scripts/docker-test.sh --ensure-image` can fail per-image with
  `failed to resolve source metadata for <image>: EOF`. `docker pull` each
  named image once and rerun — the retries succeed and the build then layers
  fine. Registry flakiness, not a repo defect.
- **PATH in fresh shells:** the terminal tooling may spawn non-login shells
  that skip `.bashrc` — prefix `PATH="$HOME/.local/node/bin:$PATH"` if
  `node` or `npm` doesn't resolve.
- **VPN interference + the dpkg lock:** NordVPN's DNS/proxy can serve stale apt
  indexes, and `unattended-upgrades` holds `/var/lib/dpkg/lock-frontend` while
  it runs — pause the VPN for apt fetches, and wait out `unattended-upgrades`
  rather than removing the dpkg lock.

## Attribution

SirenTO uses public feeds and geographic data from Toronto Fire Services, Toronto Police Service, the City of Toronto, TTC, GeoNames, and OpenStreetMap contributors. See [provider credits and source terms](docs/attribution.md).

## License

The [Spaghetti License](LICENSE) applies to original repository software. Third-party data, services, and assets retain their own terms. `LicenseRef-Spaghetti` is a custom SPDX reference, not an official SPDX License List identifier.
