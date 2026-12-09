# FINAL-STATUS.md

## Repository

https://github.com/balouchn/cps5981-lab12

## GitHub Pages

https://balouchn.github.io/cps5981-lab12/

## Completed assignment requirements

- Public template repository created from `kennethmelie/cps5981-lab12-template`.
- Release immutability enabled in repository settings.
- GitHub Actions and GitHub Pages configured.
- Secret Protection and push protection enabled.
- Gitleaks fail and pass evidence preserved.
- Historical fake credential documented, revoked first, removed, and replaced with a production environment secret.
- Trusted immutable `v1.0.0` release built and attested.
- SHA-256, SBOM binding, provenance PASS, tamper FAIL, and wrong-builder FAIL verified.
- Production environment named reviewer configured.
- Verified artifact deployed by version and SHA-256.
- Approval recorded for `balouchn`.
- Live Pages files and tarball verified against the approved digest.
- CTOScore assessment created and PDF downloaded: 50/D, 10% answered.
- Submission directory assembled.
- Analysis Memo 12 completed with an explicit limitation about Text 1, Chapter 7.

## Actual workflow runs

| Run | Purpose | Run ID | URL |
|---|---|---|---|
| A | Starter mutable release | 48425159931 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425159931 |
| H | Starter hotfix replacement | 48425364228 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425364228 |
| Secrets fail | Blocking Gitleaks | 48425505646 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425505646 |
| Secrets pass | Revoked finding clean scan | 48425824758 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425824758 |
| B | Trusted release and attestations | 48426101961 | https://github.com/balouchn/cps5981-lab12/actions/runs/48426101961 |
| P | Provenance PASS/FAIL cases | 48426751797 | https://github.com/balouchn/cps5981-lab12/actions/runs/48426751797 |
| C | Approved production deployment | 48427259080 | https://github.com/balouchn/cps5981-lab12/actions/runs/48427259080 |

## Release and verification

- Release: `v1.0.0`
- Artifact: `cougar-advising.tar.gz`
- SHA-256: `79f1fe011e836a7ff478ecb9f11c7d23aff2a6d96dfd19aa20ce0a6e3fb2fdc4`
- SBOM: bound to the SHA-256 and shipped in the release
- Provenance PASS: signed by `release.yml@refs/heads/main`
- Provenance tamper FAIL: changed digest received HTTP 404
- Provenance wrong-builder FAIL: `hotfix.yml` constraint rejected the correct artifact

## Production approval and post-deploy

- Named approver: `balouchn`
- Approval comment: `Approved v1.0.0 after digest and release.yml provenance verification passed.`
- Deployment run: 48427259080
- Post-deploy: PASS
- Live release.json: version `v1.0.0`, approved digest
- Live tarball digest: matched approved digest
- Every live file: matched its file in the approved tarball

## Independent V&V

### CTOScore

- Assessment ID: `asm_2k6z4y2d6s2w1v1s2v44`
- Score: 50
- Grade: D
- Answered: 10%
- PDF: [submission/independent-vv/ctoscore-assessment.pdf](/submission/independent-vv/ctoscore-assessment.pdf)

### ShipShield

ShipShield sign-in and project creation succeeded. Repository scanning was attempted but ShipShield returned an external `429 GitHub rate limit reached` response. No score or SARIF is fabricated.

## Final deliverables

- [submission/README.md](/submission/README.md)
- [submission/secret-controls/README.md](/submission/secret-controls/README.md)
- [submission/artifact-hash.txt](/submission/artifact-hash.txt)
- [submission/release-sbom.json](/submission/release-sbom.json)
- [submission/provenance/README.md](/submission/provenance/README.md)
- [submission/post-deploy.md](/submission/post-deploy.md)
- [submission/pipeline-run.md](/submission/pipeline-run.md)
- [submission/independent-vv/README.md](/submission/independent-vv/README.md)
- [submission/memo12.md](/submission/memo12.md)
- [submission/cougar-advising.tar.gz](/submission/cougar-advising.tar.gz)

## Remaining manual actions

1. Retry ShipShield repository scanning when the external GitHub rate limit clears, then download the genuine SARIF and update `submission/independent-vv/shipshield.sarif` and its README.
2. If the instructor requires Text 1, Chapter 7 quotations or page citations, obtain that reading and add the citations to `submission/memo12.md`.
3. Capture named screenshots manually where the course interface requires image files; actual run and deployment evidence is already preserved as text and workflow URLs.

## 20-point rubric checklist

| Rubric item | Points | Evidence |
|---|---:|---|
| Secret controls | 4 | Secret Protection and push protection enabled; blocking gitleaks fail/pass; `.gitleaksignore` only after revocation; environment secret scoped to production; all consumers documented |
| Artifact hash | 3 | `submission/artifact-hash.txt` with verified SHA-256 `79f1fe011e836a7ff478ecb9f11c7d23aff2a6d96dfd19aa20ce0a6e3fb2fdc4` |
| Bound SBOM | 3 | `submission/release-sbom.json` generated from the exact tarball and bound to the same hash |
| Provenance record | 5 | PASS text/JSON, tamper FAIL, wrong-builder FAIL, and actual attestation bundle |
| Post-deploy verification | 3 | Run C deployed after named approval and live release.json, tarball, files, and provenance all passed |
| Run record and independent V&V | 2 | `submission/pipeline-run.md`, actual Run IDs/URLs, CTOScore PDF/score, ShipShield external rate-limit status documented honestly |
