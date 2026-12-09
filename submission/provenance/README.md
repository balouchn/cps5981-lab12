# Provenance record

Release `v1.0.0`, artifact `cougar-advising.tar.gz`, SHA-256:

`79f1fe011e836a7ff478ecb9f11c7d23aff2a6d96dfd19aa20ce0a6e3fb2fdc4`

Run P: https://github.com/balouchn/cps5981-lab12/actions/runs/48426751797

| Case | File | Expected | Actual result |
|---|---|---|---|
| Released artifact, signer constrained to `release.yml` | `verify-pass.txt`, `verify-pass.json` | PASS | PASS, exit code 0, predicate `https://slsa.dev/provenance/v1` |
| Same artifact plus one byte | `verify-fail-tampered.txt` | FAIL | HTTP 404 for a digest with no attestation |
| Correct bytes, wrong builder `hotfix.yml` | `verify-fail-wrong-builder.txt` | FAIL | Verification refused the builder constraint |

`attestation-bundle.jsonl` is the downloaded signed attestation bundle.

This evidence proves the released artifact came from the named `release.yml` workflow and source commit and was unmodified since signing. It does not prove that the source commit was correct, that tests were meaningful, or that the build environment was uncompromised.
