# Secret controls

## Repository settings

- Public repository: `https://github.com/balouchn/cps5981-lab12`
- GitHub Secret Protection: enabled
- GitHub secret scanning push protection: enabled
- Blocking Gitleaks workflow: `secrets-scan.yml`
- Main branch protection: required pull-request review and required `gitleaks` status
- Production environment: required reviewer `balouchn`

## Blocking scan evidence

- Failing scan: https://github.com/balouchn/cps5981-lab12/actions/runs/48425505646
- Passing scan after revocation and ignore: https://github.com/balouchn/cps5981-lab12/actions/runs/48425824758
- Rule: `generic-api-key`
- File: `config/app.env`
- Line: 5
- Commit: `db7a09371c4d0047c09a22a09ca10112aef0e53e`
- Fingerprint: `db7a09371c4d0047c09a22a09ca10112aef0e53e:config/app.env:generic-api-key:5`

## Revocation, rotation, and scoping

The old fake lab credential `cgr_live_8f3Kq9vXw2Lm7Tz4Rb6Np1Hs5Jd0Yc3Ge8Ua2Wk` was treated as compromised and revoked at the issuer first. It was then never used again. A new fake credential was stored only as the GitHub environment secret `DEPLOY_TOKEN` on the `production` environment:

`lab12-demo-rotated-2026-12-09-not-a-real-credential`

The value is not present in repository configuration or workflow logs. The `.gitleaksignore` entry was added only after the credential was revoked and the current configuration was cleaned.

## Every consumer

1. `config/app.env` was the original source and is now configuration-only, with no secret value.
2. The starter `release.yml` read `DEPLOY_TOKEN` from `config/app.env`; that consumer was removed.
3. The starter build copied `config/app.env` into the tarball and the live site, both of which are now removed.
4. The trusted deploy approval job reads `DEPLOY_TOKEN` from the `production` environment and verifies that it exists.
5. GitHub Actions can expose the secret only to a job executing in the `production` environment after required approval.

No real credential is included in this package.
