# TP5 answers

Team members: Hamami Soundous Asma, Kouidri Aicha, Teachtine Safa

## Exercise 1

(a) The connection goes from the inside of the cluster to the outside. Argo CD (its repo-server) reads the GitHub repository over HTTPS and applies what it finds. Nothing connects into the cluster, so it does not need a public address.

(b) If a GitHub Actions job ran `kubectl apply`, GitHub would need credentials for the cluster (a kubeconfig or a token with write rights, stored as a secret in GitHub), and the Kubernetes API would have to be reachable from the internet. With Argo CD, the credentials stay inside the cluster, and the repository is public, so it needs no password to read it.

(c) Argo CD is the smaller target. No cluster API is exposed, and no cluster credential is stored outside. If the GitHub secret is stolen, in the push model the attacker gets write access to the cluster.

## Exercise 2

(a) After 20 seconds there was 1 replica (`READY 1/1`, `UP-TO-DATE 1`, `AVAILABLE 1`) and only one pod.

(b) The setting `selfHeal: true` in `syncPolicy.automated` of the Argo CD Application. Argo CD saw that the cluster differs from Git and brought it back.

(c) A change made by hand in production is cancelled automatically after a few seconds, so the repair does not last.

(d) The engineer must make the change in Git (a commit on the `deploy` branch, normally through a reviewed pull request) and let Argo CD apply it.

## Exercise 3

(a) 0.5 % of 30 days: 30 x 24 x 60 = 43200 minutes, and 43200 x 0.005 = 216 minutes (3.6 hours) of total failure.

(b) After 200 requests, `/metrics` showed `status="5xx"` 41 and `status="2xx"` 159 for `/scoreboard`. The error ratio is 41 / 200 = 0.205, very close to the 0.2 that we injected.

(c) The budget is a ratio of 0.005, and we were at about 0.2, so the budget is spent about 40 times faster than allowed. A month is 720 hours, and 720 / 40 = 18 hours. (Another way: 216 minutes / 0.2 = 1080 minutes = 18 hours.)

(d) The metric is `scoreboard_http_requests_total`. An alert for an error ratio above the objective: `sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m])) / sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m])) > 0.005`

## Exercise 4

(a) `git revert` leaves a new commit in the Git history of the `deploy` branch: `Revert "deploy: inject 20% errors on /scoreboard"` (6b24cc2), with an author and a date, that everybody can read and review. `kubectl rollout undo` only leaves a new revision in the rollout history of the Deployment, inside the cluster (in lab sheet 4 it went from 1, 3, 4, 5, 6 to 1, 3, 4, 6, 7), and nothing in Git.

(b) The files of `main` did not contain the `ERROR_RATE` line, so at that moment they were the same as `deploy` after the revert, and `kubectl apply -f k8s/` would change nothing. In general, Argo CD with `selfHeal` brings the cluster back to what `deploy` says within seconds, so a manual apply of different files would not last. We did not test this case.

## Exercise 5

(a) Out of 20 answers: 19 `decay` and 1 `static`.

(b) The number of pods behind the Service. The Service sends each request to one of the pods that have the label `app: scoreboard`: 3 normal pods and 1 canary pod, so about 1 request out of 4 (25 %, around 5 of 20) should be `static`. The choice is random, and our small sample gave 1 out of 20.

(c) 9 normal replicas and 1 canary replica (`replicas: 9` in `k8s/deployment.yaml` and 1 in the canary file), so the canary receives 1 request out of 10.

(d) With `prune: true` and `selfHeal: true`, a canary deleted with `kubectl delete` would be created again by Argo CD, because its file is still in Git. With `git rm`, the canary is removed from Git, Argo CD deletes it, and the decision stays in the history.

(e) The metric is the error ratio of the canary (5xx divided by all requests, for example from `scoreboard_http_requests_total`). The rule: if the canary's error ratio is above the objective (0.5 %) or clearly worse than the stable version's during a time window, the program stops the canary and rolls back. Otherwise it increases its traffic.

## Notes

The image is `linux/amd64` only and our kind node is `arm64`, so we built an `arm64` image locally with the same name and tag and loaded it into the node with `kind load docker-image`. The files in Git point to the published image.
