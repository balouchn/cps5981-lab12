# Analysis Memo 12

**CPS 5981 Software Assurance**  
**Noorulain Balouch**

## 1. Replacement After Approval

In the starter version of this repository, a developer could replace the artifact attached to the `latest` release after approval. Run A published the weak release, and Run H used a hotfix workflow to rebuild and overwrite that asset. Both release entries used the mutable name `latest`, and the hotfix commit was never pushed to `main`. Run H also redeployed the replacement through the starter workflow. There was no hash, immutable version, provenance check, or approved-digest gate in that path.

The trusted design removes this replacement mechanism. Release `v1.0.0` was created from a versioned tag that the workflow refuses to reuse, and the artifact has SHA-256 `79f1fe011e836a7ff478ecb9f11c7d23aff2a6d96dfd19aa20ce0a6e3fb2fdc4`. GitHub attestations bind provenance and the SBOM to these exact bytes. Deployment downloads that version, verifies the supplied digest and the signer workflow, waits for a named production approval, and deploys only the verified archive.

## 2. Evidence That Production Is the Approved Build

The strongest evidence is the actual post-deployment record from Run C. It shows:

- production release.json reported version `v1.0.0`;
- production release.json reported the approved SHA-256;
- the live tarball hashed to the same SHA-256;
- every live file matched the corresponding file in the approved tarball;
- provenance verification accepted the live tarball with `release.yml` as the signer workflow;
- the aggregate post-deploy script exited successfully.

This is stronger than a green deployment job alone because it asks the running Pages site what it serves and compares the live bytes with the approved release. The live record also ties deployment to run 48427259080 and deployment approval by `balouchn`.

## 3. Detection and Revocation of a Signing or Deployment Credential

In this lab, the historical exposure was a fake deployment credential committed to `config/app.env`, copied into the build, printed in public workflow logs, and served in the weak live site. Gitleaks detected it in commit `db7a09371c4d0047c09a22a09ca10112aef0e53e` with fingerprint `db7a09371c4d0047c09a22a09ca10112aef0e53e:config/app.env:generic-api-key:5`. GitHub secret protection and push protection were enabled, and the blocking Gitleaks workflow failed on the finding. This repository uses GitHub keyless signing rather than a long-lived signing private key, so the direct signing credential is not stored as a normal repository secret. An attacker who wanted to forge a GitHub Actions attestation would still need control of the repository or ability to execute as the approved workflow under GitHub's identity issuer.

The fake deployment credential was revoked at the issuer before the historical Gitleaks fingerprint was listed in `.gitleaksignore`. It was replaced with a rotated fake environment secret named `DEPLOY_TOKEN`, scoped to `production`. GitHub audit records show the production reviewer and deployment run. Actual revocation of a real signing key or token would require disabling the credential at the issuer, invalidating sessions or tokens, reviewing issuer audit logs, checking every consumer, rotating replacement credentials, and verifying old credentials no longer authenticate.

## 4. Unverified Hop and Cost to Close It

The unverified hop is the source-review hop. Provenance proves that GitHub Actions executed `release.yml` for commit `b4d0e40758af3fc9446e719697acd781622dabba`, but it does not prove that the source at that commit was correct or free of defects. A malicious or accidental change merged to `main` could be fully and validly attested. Closing this hop requires meaningful branch protection, independent code review, a required and current status check, tested builds, dependency and license review, and a policy tying approved source changes to the build commit. It may also require signed commits or a governance process that verifies reviewer identity.

The marginal cost in a public GitHub repository is low: branch protection, required reviewers, CI tests, Gitleaks, Dependabot or an equivalent advisory process, and provenance verification are all available at no direct license cost. Organizational cost is larger: reviewer capacity, test maintenance, security triage, incident response, and policy administration. The technical proof is still limited; it can demonstrate a reviewed process but cannot prove that every source change was logically correct.

## Reading Limitation

Text 1, Chapter 7 was not available as a separate local reading in this session. This memo therefore does not fabricate quotations or page numbers from it. The claims above are grounded in the instructor lecture, lab instructions, and the actual repository evidence. If the course requires a citation to Text 1, Chapter 7, the separate reading is essential to add the specified citation and align the memo with its wording.
