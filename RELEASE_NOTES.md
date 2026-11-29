# PostHog master-20261022-b904ac8 — ReadyStack release `master-20261022-b904ac8-CE-ubuntu24.04-r6`

Generated 2026-11-29 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r6` (linux/amd64). Index digest `sha256:cd0029d7fd5fd5a9e9689a8ae1bc564b476ac5ce31cf7811c09aaecf09dbaf96` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:0a7b2792e92662c3267ec09d77b64f7da494447507f7452ea73cfe251ea72fe8` [`TARGET_DIGEST.txt`].
- **Upstream:** PostHog master-20261022-b904ac8 built from source at `b904ac8008e531c8aaeaf58e523cf97cff9fba41` of https://github.com/PostHog/posthog — upstream notes: https://github.com/PostHog/posthog/releases/tag/b904ac8008e531c8aaeaf58e523cf97cff9fba41 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `posthog`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `master-20261022-b904ac8-CE-ubuntu24.04-r5`.

## What changed in this release

- Upstream version unchanged (master-20261022-b904ac8); ReadyStack rebuild.
- PostHog master-20261022-b904ac8 is unchanged from the release this supersedes (master-20261022-b904ac8-CE-ubuntu24.04-r5); this release rebuilds it. Changes: CPython 3.14.10 is built with upstream's fix commit 7d9da92 for CVE-2026-119170, and the release's OpenVEX states it fixed (scanners that match on the version still list it); Node.js moves from 24.22.1 to 24.22.3 (CVE-2026-123828, CVE-2026-123863, CVE-2026-123864, CVE-2026-123865, ...); soupsieve moves from 2.9 to 4.0 (CVE-2026-126190, CVE-2026-126191); dnspython moves from 2.9.0 to 2.9.2 (CVE-2026-128089); langgraph moves from 1.2.4 to 1.2.14 and langgraph-sdk from 0.4.4 to 0.4.6 (CVE-2026-118667), with langchain-core from 1.4.6 to 1.4.7; in the Caddy entry point, OpenTelemetry Go moves from 1.46.0 to 1.47.0 (go.opentelemetry.io/otel, otel/sdk and otel/trace: CVE-2026-128086, CVE-2026-128085), its log SDK from 0.22.0 to 1.47.0 with the log exporters from 0.22.0 to 0.23.0, and github.com/go-chi/chi/v5 from 5.3.2 to 5.4.0 (CVE-2026-114437); the image is rebuilt on the current ubuntu:24.04 image, which its maintainers updated after master-20261022-b904ac8-CE-ubuntu24.04-r5 was built on sha256:fe81560990fa…, with Ubuntu's current security updates (among them glibc 2.39-0ubuntu8.12, USN-9065-1). Settings, ports and data volumes are those of master-20261022-b904ac8-CE-ubuntu24.04-r5: replace the container with this image on the same volumes.

## Security status at release (measured 2026-11-29)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `posthog` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r6` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Runs as the non-root user posthog (uid 10001) in every role; the image declares USER posthog.
- **Before exposing this service:** The first user to sign up on an instance with no users becomes the owner: create it before the port is reachable by others.
- **Before exposing this service:** Production needs your own SECRET_KEY and ENCRYPTION_SALT_KEYS (the image's examples are not secrets); keep them, PostHog encrypts integration credentials with ENCRYPTION_SALT_KEYS.
- **Before exposing this service:** No PostHog Enterprise code is present (ee/ removed); /code/ee is ReadyStack's MIT CE compatibility package.
- **Before exposing this service:** CVE floors: the Python, npm and Go dependencies with fixable critical, high or medium advisories at build time are raised to the lowest fixed version (product-kits/posthog/build/py-floors.txt, npm-floors.json; Caddy and the Go UDFs build on Go 1.27.3).

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:0a7b2792e92662c3267ec09d77b64f7da494447507f7452ea73cfe251ea72fe8`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against a container of this image started with `allinone` after the image name instead of the image's default command (`allinone`) [`docs/validation/test-results.json`]. A container started the default way can answer differently.
- The cases are `GET /` (200), `GET /_health` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it needed credentials the build's check does not have (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-11-29).

## Differences from upstream (by design)

- Enterprise / non-open-source components are removed from the source before the build: ee [`RSD-posthog-844670f4a3`]

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r6
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

