[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fposthog-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/posthog) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/posthog)](https://hub.docker.com/r/readystack/posthog) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-A%20%2894%25%29-2ea44f)](https://readystack.dev/products/posthog) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# PostHog: ReadyStack build kit

The offline build kit for the Docker image `readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r7`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [master-20261022-b904ac8-CE-ubuntu24.04-r7](https://github.com/readystack-dev/posthog/releases/tag/master-20261022-b904ac8-CE-ubuntu24.04-r7)
- Image: [`docker.io/readystack/posthog:master-20261022-b904ac8-CE-ubuntu24.04-r7`](https://hub.docker.com/r/readystack/posthog/tags), manifest digest `sha256:2821ffa0c9e5bcf6385defdbe6517c117a6b4e67dbd6276c66cb05d7ee74deb9`
- Product page: https://readystack.dev/products/posthog
- Source and build recipe: https://readystack.dev/products/posthog/recipe
- Build trail: https://readystack.dev/products/posthog/trail/master-20261022-b904ac8-CE-ubuntu24.04-r7
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=posthog

## The image

One image, one PostHog role per container (the command argument), all as the non-root user posthog (uid 10001): allinone (default) runs every PostHog process in one container for a single host: Caddy on :8000 (the one HTTP port), the Django web app (granian) and Celery worker+scheduler, the Node ingestion server, and the Rust capture, feature-flags, property-defs and personhog services. The roles web, worker, ingestion, plugins, capture, feature-flags, property-defs, personhog-replica, personhog-router, proxy and migrate run the same processes one per container. PostgreSQL, Redis-protocol cache (Valkey), Apache Kafka and ClickHouse are not in the image: you run them (the run command starts all four as containers).

## Who uses PostHog and why

Product teams and developers who want to see how people use their web or mobile app.

PostHog captures events from a product, automatically or through your own instrumentation, and lets you analyse user behaviour with visualisations or SQL.

A typical use: A team ships a new sign-up flow and wants to know where people drop out. PostHog records each step as an event; the team charts how many users reach each step, finds the screen where people give up, and checks the effect after changing it.

From the upstream project's own description: https://github.com/PostHog/posthog.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-12-03 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 115 packages with copyleft licences (GPL, LGPL, MPL), 103 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`posthog`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-03; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/posthog.

PostHog is distributed under its upstream licence (MIT); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [master-20261022-b904ac8-CE-ubuntu24.04-r7 release](https://github.com/readystack-dev/posthog/releases/tag/master-20261022-b904ac8-CE-ubuntu24.04-r7): `ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.tar.gz` (2.9 GB), SHA-256 `1603e070c71bfb068152dd3ade7ea9581f0d02b8f4835bee22454556894b2a4f`.

GitHub limits a release file to 2 GiB, so the kit is published in 2 parts. Download them all and join them:

```sh
cat ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.tar.gz.part-* > ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.tar.gz
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.rebuild.json.sigstore ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.tar.gz
cd master-20261022-b904ac8-CE-ubuntu24.04-r7
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-posthog-master-20261022-b904ac8-CE-ubuntu24.04-r7.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/posthog/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
