# Provenance — Node.js (`26.14.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/nodejs/node
- Revision built: `v26.14.0` (commit `193c052e408b17c35a6c867858c16bcdfe89f5da`)
- Source tree: `47ac80bb8551dae3363bd34d818ea17906cb06d8459ae9cef34eb8cd4f8e0bf3` over 52490 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796095379` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/nodejs:26.14.0-CE-ubuntu24.04-r1` — index digest `sha256:976db6eed1f88437b1264c8627c97123ffb08cf08c833324d1a894c969ec7845` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:04bb0b509204eaccf97f06bd551d0120d9b819b832a01220de3b6b0683edfddd` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nodejs:26.14.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 15 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 1, dependency versions readystack sets 2, components from other repositories 2, pins in the kit's dockerfiles 2, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-nodejs-26.14.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-nodejs-26.14.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/nodejs/trail/26.14.0-CE-ubuntu24.04-r1.

