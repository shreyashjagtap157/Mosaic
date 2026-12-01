# Contributing

## Licensing and contribution status

This repository currently has no root software licence or contributor-rights policy. Until explicit terms are published, it is **review-only**: no code, documentation, model-pack, language-pack, detector-pack, ABI or asset pull requests are being accepted. Public visibility does not grant permission to reuse, redistribute or create derivative works.

Technical feedback is welcome through GitHub issues/discussions. Identify the exact candidate version, source revision, platform and reproduction commands.

## Useful review areas

- Exact arbitrary-byte round trips and source-byte authority.
- Unicode segmentation, malformed UTF-8 and normalization provenance.
- Deterministic tokenization, Viterbi behavior and incremental equivalence.
- Pack validation, ABI compatibility and C/C++ interoperability.
- Fuzzing, Miri, sanitizer and cross-platform qualification.
- Benchmark methodology and release reproducibility.

The current candidate is not fully release-qualified. A passing subset of platform checks must not be described as complete qualification.

## AI-assisted review disclosure

Disclose AI tools/models where practical, assisted areas and human verification. Do not submit fabricated benchmarks, unverified Unicode/security claims, generated bulk content or material with unknown provenance.