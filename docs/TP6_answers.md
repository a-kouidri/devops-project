# TP6 Answers

**Team members:** TIACHTINE Safa, KOUIDRI Aicha, HAMAMI Soundes Asma

## Exercise 1

(a) The SBOM contains 126 SPDX package entries. Syft reports 13 `binary`, 87 `deb`, and 25 `python` artifacts; `requirements.txt` contains 7 non-comment entries. The type counts total 125 because the SBOM also includes the container image itself.

(b) `requirements.txt` lists only the application's declared Python dependencies. The image also contains transitive Python dependencies, Debian operating-system packages, and binaries from the base image. Syft inventories the whole image, not just the requirements file.

(c) The `pip-audit` gate checks Python dependencies and Python advisories. It does not audit Debian packages or other binaries in the container image.

## Exercise 2

(a) Grype reported 0 critical and 82 high findings for the SBOM of the deployed image. The TP3 Trivy results recorded 0 critical and 2 high findings. The scanners therefore agree on the critical count but disagree on the high count.

(b) Scanners can use different vulnerability databases, package matching methods, and severity mappings. Their results can also differ when their database versions or scan dates differ.

(c) A saved SBOM records the components and versions in the image. When a new advisory is published, it can be rescanned to identify affected components without rebuilding the original image.

## Exercise 3

(a) The verified GHCR image tag used commit `4d4eb383929ba25ef9af8cbd692c8ed4948ada81` and resolved to digest `sha256:ed02b784b8e9fcdc539b2100bd659c9dd8773caf4c4bff037b1f6fa7b61b6736`. The matching SLSA provenance identifies `a-kouidri/devops-project` as the build and signer repository, `.github/workflows/ci.yml` on `main` as the workflow, and GitHub Actions as the OIDC issuer.

(b) Provenance does not prove that the image is safe or free of vulnerabilities.

(c) `id-token: write` lets the workflow request a short-lived identity token from GitHub Actions. The attestation action uses that workload identity for keyless signing, so the repository does not need a stored long-lived signing key.

## Exercise 4

(a) A tag can be moved to point to different image contents. A digest identifies the exact image bytes, so changing a tag cannot change what the digest-pinned Deployment runs.

(b) Keep the commit tag beside the digest, either as a YAML comment or in the image reference as `name:tag@sha256:digest`. The digest remains the authoritative pin while the tag helps people recognize the version.

## Exercise 5

(a)

- **Deployment frequency:** The history contains 5 commits whose subjects start with `deploy:` across December 3, 4, 5, and 7. This is a commit-based estimate; it assumes each such commit corresponds to a deployment. The Git history alone does not confirm that every one completed successfully in production.
- **Lead time for changes:** It cannot be calculated reliably from these outputs. The logs do not link when each change began or was merged to the time its production rollout completed.
- **Change failure rate:** The history shows an intentional error-injection change followed by a revert. A rough estimate would be 1 failure out of 5 deploy-labelled commits (20%) only if all five commits represent deployments and the injected-error change is the only failed deployment. The history does not establish those assumptions, so this is not a reliable DORA rate.
- **Time to restore:** The error-injection commit and its revert are 4 minutes 12 seconds apart by commit timestamps. This is only a commit-to-revert proxy, not a measured time from incident detection to service recovery.

The `gh run list` command showed 10 successful CI runs in the returned sample. CI success is not, by itself, evidence that a production deployment succeeded.

(b) The clearest number that cannot be measured honestly from this history is time to restore: the team would need to record when the incident began or was detected and when service was confirmed healthy again. Lead time also needs timestamps linking a change's start or merge to its successful production rollout.

(c) Skipping tests or deploying unreviewed changes can increase deployment frequency while making the software worse. Skipping canary checks or monitoring can also allow regressions to reach users more often.
