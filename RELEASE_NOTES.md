# PostHog master-20261022-b904ac8 — ReadyStack release `master-20261022-b904ac8-CE-ubuntu24.04-r7`

Generated 2026-12-03 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r7` (linux/amd64). Index digest `sha256:11181f8e2ca2db3dac2cc066606c5f64d5c8a154b563b5ece13698784649d49a` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:2821ffa0c9e5bcf6385defdbe6517c117a6b4e67dbd6276c66cb05d7ee74deb9` [`TARGET_DIGEST.txt`].
- **Upstream:** PostHog master-20261022-b904ac8 built from source at `b904ac8008e531c8aaeaf58e523cf97cff9fba41` of https://github.com/PostHog/posthog — upstream notes: https://github.com/PostHog/posthog/releases/tag/b904ac8008e531c8aaeaf58e523cf97cff9fba41 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `posthog`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `master-20261022-b904ac8-CE-ubuntu24.04-r6`.

## What changed in this release

- Upstream version unchanged (master-20261022-b904ac8); ReadyStack rebuild.
- PostHog master-20261022-b904ac8 is unchanged from the release this supersedes (master-20261022-b904ac8-CE-ubuntu24.04-r6); this release rebuilds it. Changes: semver (Python) moves from 3.0.4 to 3.1.3 (CVE-2026-140095); the Node ingestion server's dependencies no longer include node-gyp, which re2 required only for its install script, nor tar 7.5.23, which node-gyp brought (CVE-2026-140234, CVE-2026-140235, CVE-2026-140236, CVE-2026-140238, ...); the image is rebuilt on the current ubuntu:24.04 image (sha256:261d8cb462e9…), which its maintainers updated after master-20261022-b904ac8-CE-ubuntu24.04-r6 was built on sha256:9c7f200c07e3…. Settings, ports and data volumes are those of master-20261022-b904ac8-CE-ubuntu24.04-r6: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-03)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `posthog` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r7` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Runs as the non-root user posthog (uid 10001) in every role; the image declares USER posthog.
- **Before exposing this service:** The first user to sign up on an instance with no users becomes the owner: create it before the port is reachable by others.
- **Before exposing this service:** Production needs your own SECRET_KEY and ENCRYPTION_SALT_KEYS (the image's examples are not secrets); keep them, PostHog encrypts integration credentials with ENCRYPTION_SALT_KEYS.
- **Before exposing this service:** No PostHog Enterprise code is present (ee/ removed); /code/ee is ReadyStack's MIT CE compatibility package.
- **Before exposing this service:** CVE floors: the Python, npm and Go dependencies with fixable critical, high or medium advisories at build time are raised to the lowest fixed version (product-kits/posthog/build/py-floors.txt, npm-floors.json; Caddy and the Go UDFs build on Go 1.27.3).

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:2821ffa0c9e5bcf6385defdbe6517c117a6b4e67dbd6276c66cb05d7ee74deb9`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against a container of this image started with `allinone` after the image name instead of the image's default command (`allinone`) [`docs/validation/test-results.json`]. A container started the default way can answer differently.
- The cases are `GET /` (200), `GET /_health` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it needed credentials the build's check does not have (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-03).

## Differences from upstream (by design)

- Enterprise / non-open-source components are removed from the source before the build: ee [`RSD-posthog-549e8f72ba`]

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r7
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

