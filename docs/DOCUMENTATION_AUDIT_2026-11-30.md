# Mosaic-µ Documentation Audit — 2026-11-30

Scope: documentation-only audit performed through a connector-based repository scan on 2026-11-30. No build, qualification, or test command was executed by this audit. Observations come from the repository's own documentation, commit history, and CI records referenced by documentation, as observed on this date. Treat skipped stages as unverified, not passing.

## Purpose

Mosaic-µ is a universal tokenization and token-native processing project built on one rule: source bytes remain authoritative, and every higher-level interpretation must map back to them exactly. Evidence-first; exact arbitrary-byte behavior, deterministic pack execution, Unicode conformance, differential testing, and explicit release gates before ecosystem breadth. Working project name remains provisional. Repository layout: native/ (C runtime, public header, Make/CMake), conformance/ (C/C++ clients, malformed-input tests), crates/ (intended primary Rust implementation and reference crates), fixtures/packs/, tools/, docs/spec/, docs/adr/, docs/implementation/, .github/workflows/.

## Release position recorded by README (as of 22 October 2026)

- Candidate tokenizer 0.1.3.8; full release qualification BLOCKED. Latest inspected nightly run 39741624362 failed several gates: Rust Clippy item-ordering failure in the mosaic-core exactness test target; fuzzing sanitizer flags rejected by the selected stable Rust compiler; Miri unavailable for the pinned toolchain; native normalization sanitizer comparison mismatch aborting with exit code 134; Windows artifact validation finding zero native libraries where exactly one was expected; native C compilation failure caused by -Werror=format-truncation. No GitHub release found in the audit.
- Capability surface (0.1.3.8): exact arbitrary-byte encode/decode with mandatory 256-byte fallback; deterministic integer-cost Viterbi segmentation with exact byte spans; deterministic validated self-contained model packs; pinned Unicode 17.0 grapheme segmentation with malformed UTF-8 preserved as opaque bytes; one integrated mosaic_tokenizer handle; external composable language packs (reference English, Hindi, Japanese) and detector packs with fail-soft document/span routing; pack-independent representability; order-independent tokenizer fingerprint; Unicode 16.0.0 normalization pack (ICU 76.1-generated; NFD/NFC/NFKD/NFKC/NFKC-casefold shadow views with source span mappings; runtime itself ICU-free); exact online survivor-prefix Viterbi streaming with caller-defined pending-byte ceiling (MOSAIC_ERROR_RESOURCE_LIMIT fail mode; raw-BPE models unsupported by that API); callback/visitor Unicode-security scanning; exact incremental and checkpoint-resynchronizing documents; immutable TokenDocument/Core IR snapshots; deterministic release packaging; mosaic-author CLI; compression-first baseline vocabulary training; raw-byte BPE execution and .tiktoken mergeable-rank import/export (intentionally narrower than full tiktoken semantics); bounded parallel executor; Ed25519 publisher trust (libmosaic_trust, OpenSSL-free core); content-addressed SQLite/WAL pack registry with hash-pinned lockfiles (mutable latest never canonical); cold TokenDocument format (endian-defined, identity-bound); runtime sealing and lock-free counters; Python wheel over the native C ABI; low-memory defaults for 4 GB-class desktops; mosaicd service wrapper with --print-config, /v1/config, /openapi.json; mosaic-compress-compare harness; Windows installer MosaicCompressorSetup-<version>-x64.exe with mosaic-desktop-selftest.exe.
- Contract versions independent of product version: C ABI 1.1.0 (0.1.3.0+), optional trust ABI 1.0.0, canonical tokenization semantics version 2; four-part S.M.N.P product versioning per docs/VERSIONING_POLICY.md; historical 0.13-0.24 line and three-component tags preserved.
- Rust status: stable Rust intended primary language; Windows workspace pinned to Rust 1.97.1 and passing rustfmt, strict Clippy, workspace tests, mosaic-core no-default-features gate; bounded nightly Miri coverage on mosaic-core and mosaic-pack passing via tools/validate_miri.py; bounded nightly fuzz smoke across four harnesses passing via tools/validate_fuzz.py; full cargo-fuzz campaigns, macOS, ARM64, race-detector support-matrix jobs remain separate stable-generation gates.

## Observed activity (commit history)

- 2026-10-22 794e768 docs: remove duplicate README title heading; e4a656c docs: keep project title above current status section (README status section itself updated 2026-10-22).
- 2026-10-19 221ea67 feat(tokenization): implement beam search tokenization algorithm
- 2026-08-23 desktop archive-editing hardening and picker default-folder persistence fixes.
- Latest push observed 2026-11-17.

## Documentation inventory (code search, path:docs, 213 matches; principal entries)

- Policies: docs/VERSIONING_POLICY.md, docs/DEPRECATION_POLICY.md, docs/DEPRECATION_POLICY_1.0.md, docs/COMPATIBILITY_POLICY.md, docs/COMPATIBILITY_POLICY_1.0.md.
- Status and plans: docs/implementation/STATUS.md, docs/implementation/M0_PLAN.md, docs/implementation/M2_PLAN.md, docs/implementation/CI_TOPOLOGY.md, docs/implementation/SUPPORT_MATRIX.md, docs/implementation/CURRENT_VS_ROADMAP.md, docs/implementation/COMPATIBILITY_0.6.md, docs/implementation/INTEGRATION_GUIDE.md.
- API history: docs/implementation/API_C_0.1 through API_C_1.1 observed (eleven C-API increment documents), plus ONLINE_STREAMING_0.9, REGISTRY_v1, TOKEN_DOCUMENT_SERIALIZATION_v1, PARALLEL_EXECUTOR_0.23, TRUST_v1, RUNTIME_POLICY_v1, SERVICE_v1, AUTHORING_0.5.
- Specs and ADRs: docs/spec/ARCHIVE_PRODUCT_SPEC.md, docs/spec/CONVERGENCE_ADDENDUM.md, docs/spec/SPACE_GRADE_SPEC.md, docs/adr/ADR-011-c-abi-opacity.md (among others).
- Release evidence: docs/release/README.md index and per-release qualification reports (e.g., QUALIFICATION_0.1.3.8_WINDOWS_PACKAGE.md).

## Observations and recommended documentation actions

1. The README's verified-status block is dated 2026-10-22 while the latest observed push is 2026-11-17; refresh the status date and re-run or re-reference the failing nightly gates so the block reflects the current commit, since the six concrete failures it lists gate the whole candidate.
2. The beam-search tokenization commit (2026-10-19) predates the README status date but is not reflected in the README's capability narrative; document its status (experimental/qualified/not-qualified) in docs/implementation/STATUS.md so the feature is not silently assumed into the qualified surface.
3. Windows Clang preset and pinned Rust 1.97.1 workspace gates pass per README, while macOS/Miri/fuzz/race-detector matrix jobs remain open; SUPPORT_MATRIX.md is the right place to keep the per-platform gate table current.
4. The README notes the enterprise freeze and ABI/format contracts stay enforced during the candidate period; keep docs/VERSIONING_POLICY.md and the abi/ contracts synchronized whenever the C ABI moves again.
5. Keep treating skipped qualification stages as unverified in release notes; docs/release qualification reports should name exact runs, as the existing evidence notes already do.
