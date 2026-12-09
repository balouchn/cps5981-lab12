# Pipeline runs

Repository: https://github.com/balouchn/cps5981-lab12  
Pull request: https://github.com/balouchn/cps5981-lab12/pull/1  
Production: https://balouchn.github.io/cps5981-lab12/

| Run | Workflow | Run ID | URL | Actual evidence |
|---|---|---|---|---|
| A | `release` starter | 48425159931 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425159931 | Released mutable `latest`; starter log loaded the fake token and deploy used mutable tag |
| H | `hotfix` starter | 48425364228 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425364228 | Replaced the `latest` asset from an unpushed hotfix commit and deployed it |
| Secrets fail | `secrets-scan` trusted branch | 48425505646 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425505646 | Gitleaks blocked on the historical credential and reported the fingerprint |
| Secrets pass | `secrets-scan` trusted branch | 48425824758 | https://github.com/balouchn/cps5981-lab12/actions/runs/48425824758 | PASS after revocation and removal of the secret |
| B | `release` trusted | 48426101961 | https://github.com/balouchn/cps5981-lab12/actions/runs/48426101961 | Built `v1.0.0`, generated and bound the SBOM, and created provenance and SBOM attestations |
| P | `provenance-check` | 48426751797 | https://github.com/balouchn/cps5981-lab12/actions/runs/48426751797 | PASS plus required tamper and wrong-builder FAIL cases |
| C | `deploy` | 48427259080 | https://github.com/balouchn/cps5981-lab12/actions/runs/48427259080 | Approved by `balouchn`; digest and provenance checks passed; post-deploy verification passed |

The digest tying Run B, P, and C together is `79f1fe011e836a7ff478ecb9f11c7d23aff2a6d96dfd19aa20ce0a6e3fb2fdc4`.
