# Provenance — PostHog (`master-20261022-b904ac8-CE-ubuntu24.04-r6`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/PostHog/posthog
- Revision built: `b904ac8008e531c8aaeaf58e523cf97cff9fba41` (commit `b904ac8008e531c8aaeaf58e523cf97cff9fba41`)
- Source tree: `f891353fb4511d2e73ff287c2eaf25af3d55335185787f784cf4ce68a361004b` over 59938 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1794484102` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r6` — index digest `sha256:cd0029d7fd5fd5a9e9689a8ae1bc564b476ac5ce31cf7811c09aaecf09dbaf96` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:0a7b2792e92662c3267ec09d77b64f7da494447507f7452ea73cfe251ea72fe8` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r6`

## Pinned inputs, and why

- 44 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 3, language runtimes and toolchains 2, dependency versions readystack sets 5, files the vendor stage downloads 1, pins in the kit's dockerfiles 23, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 4).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r6.trail.json`, published beside this archive and signed with the release key (`ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r6.trail.json.sigstore`), and readable at https://readystack.dev/products/posthog/trail/master-20261022-b904ac8-CE-ubuntu24.04-r6.

