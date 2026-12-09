# Trusted Release Package - CPS 5981 Lab 12

Repository: https://github.com/balouchn/cps5981-lab12  
Live production: https://balouchn.github.io/cps5981-lab12/

| Path | Evidence |
|---|---|
| `secret-controls/` | GitHub secret protection configuration, actual gitleaks PASS/FAIL runs, revocation and rotation record |
| `artifact-hash.txt` | SHA-256 of the immutable `v1.0.0` release artifact |
| `release-sbom.json` | CycloneDX SBOM generated from the exact release artifact and bound to its digest |
| `cougar-advising.tar.gz` | Copy of the released artifact used for verification |
| `provenance/` | PASS verification, tamper FAIL, wrong-builder FAIL, JSON output, and attestation bundle |
| `post-deploy.md` | Actual post-deployment digest, file, tarball, provenance, and result checks |
| `pipeline-run.md` | Actual run IDs and URLs for Runs A, H, B, P, and C |
| `independent-vv/` | Independent verification and validation evidence |
