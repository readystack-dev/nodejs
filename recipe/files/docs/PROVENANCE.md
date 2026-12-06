# Provenance — Node.js (`26.14.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/nodejs/node
- Revision built: `v26.14.0` (commit `193c052e408b17c35a6c867858c16bcdfe89f5da`)
- Source tree: `47ac80bb8551dae3363bd34d818ea17906cb06d8459ae9cef34eb8cd4f8e0bf3` over 52490 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796194211` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/nodejs:26.14.0-CE-ubuntu24.04-r2` — index digest `sha256:666092160f176bd64a72c7ecbd5dc9919eb083e3dfd1b5e31d013631d39e1493` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:284ad9db76e991d23653ada9c609d00277393483866e75ae759b4acd8533cf67` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nodejs:26.14.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 17 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 1, dependency versions readystack sets 4, components from other repositories 2, pins in the kit's dockerfiles 2, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-nodejs-26.14.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-nodejs-26.14.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/nodejs/trail/26.14.0-CE-ubuntu24.04-r2.

