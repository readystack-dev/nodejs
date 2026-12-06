# Node.js 26.14.0 — ReadyStack release `26.14.0-CE-ubuntu24.04-r2`

Generated 2026-12-06 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/nodejs:26.14.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:666092160f176bd64a72c7ecbd5dc9919eb083e3dfd1b5e31d013631d39e1493` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:284ad9db76e991d23653ada9c609d00277393483866e75ae759b4acd8533cf67` [`TARGET_DIGEST.txt`].
- **Upstream:** Node.js 26.14.0 built from source at `v26.14.0` of https://github.com/nodejs/node — upstream notes: https://github.com/nodejs/node/releases/tag/v26.14.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `node`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `26.14.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (26.14.0); ReadyStack rebuild.
- Node.js 26.14.0 is unchanged from the release this supersedes (26.14.0-CE-ubuntu24.04-r1); this release rebuilds it. Changes: the image is rebuilt on the current ubuntu:24.04 image (sha256:261d8cb462e9…), which its maintainers updated after 26.14.0-CE-ubuntu24.04-r1 was built on sha256:9c7f200c07e3…. Settings are those of 26.14.0-CE-ubuntu24.04-r1. The image keeps no data and uses no volumes: run this image in place of the old one with the same arguments. Known open findings: 20 high CVEs in tar 7.5.22, the copy npm bundles inside its own package (CVE-2026-140229 to CVE-2026-140252); npm 12.2.3, the newest npm, still bundles it, so no npm release carries the fixes yet. This release is graded below A for them.

## Security status at release (measured 2026-12-06)

- **Docker Scout:** 20 fixable critical/high vulnerabilities; runs as `node` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nodejs:26.14.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** not passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Documented residual (release check not passed):** CVE-2026-140229, CVE-2026-140230, CVE-2026-140231, CVE-2026-140234, CVE-2026-140235, CVE-2026-140236, CVE-2026-140238, CVE-2026-140239, CVE-2026-140240, CVE-2026-140241, CVE-2026-140242, CVE-2026-140244, CVE-2026-140245, CVE-2026-140246, CVE-2026-140247, CVE-2026-140248, CVE-2026-140249, CVE-2026-140250, CVE-2026-140251, CVE-2026-140252 — tar 7.5.22 (20 high CVEs, 0 critical: 18 fixed only in tar 8.0.0 (CVE-2026-140229 added 2026-12-06, found by chain 1345's rebuilt verdict), CVE-2026-140240 in 8.0.2, CVE-2026-140242 in 7.5.24) is the copy npm bundles inside its own package (lib/node_modules/npm/node_modules/tar). npm 12.2.3, the newest npm (checked 2026-12-06), still bundles tar 7.5.22 and declares tar ^7.5.22, so no npm release carries any of the fixes; replacing a bundled dependency of npm would ship an npm upstream never released. The revision fixes every other finding the live 26.14.0-r1 carries (USN-9466-1 OpenSSL and the Ubuntu updates), so it ships with these highs disclosed rather than leave r1 on sale.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:284ad9db76e991d23653ada9c609d00277393483866e75ae759b4acd8533cf67`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 10 of 10 use cases passed (10 authored) against a container of this image started with `node -e setInterval(() => {}, 1 << 30)` after the image name instead of the image's default command (`node`) [`docs/validation/test-results.json`]. A container started the default way can answer differently.

## Known issues

- None recorded.

## Differences from upstream (by design)

- The upstream source is modified before the build (1 patch step) [`RSD-nodejs-457392fd2a`]

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nodejs:26.14.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

