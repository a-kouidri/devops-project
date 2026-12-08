# TP5 answers

Team members: Hamami Soundous Asma, Kouidri Aicha, Teachtine Safa

## Exercise 1

(a) The connection goes from the inside to the outside. Argo CD runs in the cluster (namespace `argocd`) and opens an outgoing HTTPS connection to GitHub to read the repository, which polls every 3 minutes. GitHub never connects to our cluster, so the cluster needs no public address and no open port.

(b) With Argo CD, the only credential is the read access to the repository. Our repository is public, so it needs no password at all. The rights on the cluster stay inside the cluster, in the service account of Argo CD. With a GitHub Actions job that runs `kubectl apply`, GitHub must reach the API server of the cluster, so the cluster needs a public address. The job also needs a kubeconfig with write rights (a certificate or a token), stored as a secret in GitHub.

(c) The Argo CD method is the smaller target. No credential with write rights on the cluster leaves the cluster, and no port of the API server is open to the Internet. With the other method, whoever steals the secret from GitHub, or compromises a workflow, can change our production cluster directly.

## Exercise 2

(a) 1 replica. After `kubectl scale ... --replicas=5` and `sleep 20`, `kubectl -n scoreboard get deploy scoreboard` showed `1/1` ready, `UP-TO-DATE 1`, `AVAILABLE 1`. The pod was still `scoreboard-6d6cd774f6-mncxk`, and `kubectl -n argocd get application scoreboard` showed `Synced` and `Healthy`.

(b) The setting is `selfHeal: true` in `syncPolicy.automated` of `cluster/argocd-app.yaml`. Argo CD compares the cluster with Git all the time. When it sees a difference (here 5 replicas in the cluster and 1 in the file), it brings the cluster back to what Git says.

(c) A repair made by hand does not last. Argo CD cancels it after a few seconds, so the engineer cannot fix production with `kubectl`. If the repair is not in Git, it will be removed.

(d) The engineer must make the repair as a commit: change the file (or `git revert` the bad commit), push it on the `deploy` branch and, for `main`, open a pull request. Then Argo CD applies it. This also leaves a record of who changed what and why.

## Exercise 3

(a) 30 days = 30 × 24 × 60 = 43 200 minutes. The objective allows 100 % − 99.5 % = 0.5 % of failures, so 43 200 × 0.005 = **216 minutes** of total failure (3.6 hours).

(b) The loop sent 200 requests to `/scoreboard` and gave `ok=<OK> err=<ERR>` (to fill with our output). The error ratio is `<ERR> / 200 = <RATIO>`. The injected value was `ERROR_RATE=0.2` (commit `6749a33`), so we expect about 0.2. With only 200 requests, a small difference from 0.2 is normal, because the errors are random.

(c) The budget is 0.5 % of the requests of the month. With an error ratio r, we spend it r / 0.005 times faster than allowed (the burn rate). The time to spend the whole month budget is 720 h × 0.005 / r = 3.6 h / r. With r = 0.2: burn rate = 0.2 / 0.005 = 40, so 720 h / 40 = **18 hours**. (With our measured ratio, replace r by `<RATIO>`.)

(d) The metric found with `grep` is `requests_total` (with a label for the path `/scoreboard` and a label for the status). An alert on the objective, on the error ratio over 5 minutes:

```
sum(rate(requests_total{path="/scoreboard", status=~"5.."}[5m]))
/
sum(rate(requests_total{path="/scoreboard"}[5m]))
> 0.005
```

The label names (`path`, `status`) must be the ones printed by the `grep` command. A better alert for a real service uses a burn rate, for example `> 14.4 * 0.005` over 5 minutes and over 1 hour, so that we are warned when the budget burns quickly and not for every small error.

## Exercise 4

(a) `kubectl rollout undo` leaves a record only in the cluster: a new revision in the rollout history of the Deployment. Nothing is committed and the file in Git does not change. `git revert` leaves a record in Git: the commit `6b24cc2 Revert "deploy: inject 20% errors on /scoreboard"`. It has an author, a date and a message, it can be reviewed, and it stays in the history after the next deployment.

(b) After `rollout undo`, the cluster and the file are different. `kubectl apply -f k8s/` from `main` applies the file again, so the rollback is cancelled and the bad version comes back, and nothing in the cluster says why. After the `git revert`, the correct version is already in Git (without `ERROR_RATE`), so the same `kubectl apply` gives the same state and nothing changes. Moreover, with Argo CD and `selfHeal`, a manual `kubectl apply` that differs from the `deploy` branch is cancelled by Argo CD anyway.

## Exercise 5

(a) Distribution of the 20 answers of `/version`: `<N_DECAY>` decay and `<N_STATIC>` static (to fill with our output of `sort | uniq -c`). We expect about 15 decay and 5 static, which is 75 % and 25 %.

(b) The number of pods behind the Service decided the ratio. The Service selects the label `app: scoreboard`, which is on the 3 stable pods and on the canary pod (`app: scoreboard, track: canary`). So there are 4 pods, and the traffic is spread between them: 1 pod out of 4 is the canary, so about 25 % of the requests. The spreading is random, so with 20 requests the count can differ a little.

(c) To send about 10 % to the canary, we keep 1 canary pod and put `replicas: 9` in `k8s/deployment.yaml`: 1 pod out of 10 is 10 %. (The Service does not know the weights, so the ratio can only be changed with the number of pods.)

(d) The file `k8s/deployment-canary.yaml` is in Git (commit `49ec233`) and Argo CD has `prune: true` and `selfHeal: true`. If we run `kubectl delete`, Argo CD sees a difference with Git and creates the canary again. With `git rm` and a commit (`fe41dc4 deploy: reject the canary`), the resource is removed from the source of truth, so Argo CD deletes it from the cluster (prune). It also leaves a record in the history of Git.

(e) A tool such as Argo Rollouts or Flagger can do this. The metric is the error ratio of the canary (for example the share of `5xx` answers in `requests_total`), often with the latency (p99). The rule compares the canary with the stable version over a time window: if the canary error ratio is higher than the stable one by more than a threshold (for example 1 %) during 5 minutes, the canary is rejected and rolled back. Otherwise the traffic to the canary is increased step by step until it is promoted.

## Notes

The CI pipeline of the merge of pull request #16 (`ec4d6fe` on `main`) passed: the jobs `verify` and `image` were green (total 1m 14s). The commits of this lab sheet on the `deploy` branch are: `b68ffde` (Argo CD application), `6749a33` (inject 20 % errors), `6b24cc2` (revert), `49ec233` (canary with static scoring), `fe41dc4` (reject the canary) and `0a4b39c` (docs). The values between `<...>` in Exercises 3 and 5 are the outputs of our terminal and must be replaced before the hand in.
