# TP4 answers

Team members: Hamami Soundous Asma, Kouidri Aicha, Teachtine Safa

## Exercise 1

Three pods of `kubectl get pods -A` that we did not create (all in `kube-system`):

- `etcd-scoreboard-control-plane`: it stores the whole state of the cluster. Without it the API server has no database, so nothing can be read or changed. (Our first cluster stopped working when etcd crashed with an input/output error.)
- `kube-apiserver-scoreboard-control-plane`: it is the entry point of the cluster. `kubectl` and all the other components talk through it, so without it nobody can read or change anything.
- `coredns-...`: it gives DNS names to the Services. Without it the pods cannot find a Service by its name.

## Exercise 2

(a) A Service has a label selector, and it sends traffic to the pods whose labels match this selector. The EndpointSlice lists the addresses of these pods, and Kubernetes keeps this list up to date.

(b) With `selector: { app: scoreboard-v2 }` no pod has the label `app: scoreboard-v2`: our pod has `app: scoreboard`. So `get endpointslices` showed `PORTS <unset>` and `ENDPOINTS <unset>`, and the Service had nobody to send traffic to.

## Exercise 3

(a) After `set env` with `sqlite:////nonexistent/x.db`, the new pod `scoreboard-7f56955859-msm8x` was `READY 0/1`, `STATUS Running`, `RESTARTS 0`. The old pod `scoreboard-6d6cd774f6-mncxk` stayed `1/1 Running`: the rolling update does not remove the old pod until the new one is ready.

(b) After the patch (liveness probe on `/readyz`), the new pod `scoreboard-7c5c65dffd-7x6gm` had `RESTARTS 5` when we looked, about 3 minutes after the patch (pod age 3m20s). It was still `0/1`.

(c) In the first change, the startup and liveness probes read `/healthz`, which checks nothing outside the process, so they answered 200 and the container was not restarted. The readiness probe reads `/readyz`, which checks the database, so it answered 503: the pod was not ready, and the application log said that the database is not reachable and that the service stays up and reports not ready. In the second change the liveness probe also reads `/readyz`. It got 503, so the events said "Liveness probe failed: HTTP probe failed with statuscode: 503" and "Container app failed liveness probe, will be restarted", and the kubelet restarted the container again and again.

(d) When the database is down, a restart does not repair it. The second configuration kills a process that was healthy enough to answer and that would become ready alone when the database comes back. The pod restarts in a loop (5 restarts in about 3 minutes), loses time at each start, and never becomes ready. With the first configuration the pod stays alive and is only kept out of the traffic.

## Exercise 4

(a) The smoke test passed because the new pod `scoreboard-85f5f79759-9tl45` was `READY 0/1` with `STATUS ImagePullBackOff` (the tag `does-not-exist` is not found in ghcr.io), and the old pod stayed `1/1 Running`. The behaviour of the Deployment is the rolling update: it keeps the old pod until the new pod is ready. So the old pod answered the smoke test, and `/version` still showed `ac5309c0f26353e5ff5ada3ff7bb68f80044a83f`.

(b) `rollout undo` leaves a record only in the cluster, in the rollout history of the Deployment. Before the undo the revisions were 1, 3, 4, 5, 6. After it they were 1, 3, 4, 6, 7: revision 5 disappeared and revision 7 appeared. `CHANGE-CAUSE` is `<none>`. Nothing is committed to Git, and `kubectl` also warned that the `last-applied-configuration` annotation is not updated.

(c) `k8s/deployment.yaml` still says `image: ghcr.io/a-kouidri/devops-project:ac5309c0f26353e5ff5ada3ff7bb68f80044a83f`. The file never changed: `set image` and `rollout undo` only touched the cluster. After the undo, the image in the cluster is the same as in the file.

## Exercise 5

(a) None of the four changes. `set env`, `patch`, `set image` and `scale` were made directly on the cluster. The repository still says `sqlite:////data/scoreboard.db`, the liveness path `/healthz`, the image `ac5309c...` and `replicas: 1`. Only `kubectl diff` showed the difference for `scale` (`replicas` 2 in the cluster and 1 in the file).

(b) Argo CD (GitOps). It watches a Git repository, compares it with the cluster, shows what is out of sync, and can bring the cluster back to what Git says, so a change made by hand is visible and can be reverted.

## Notes

The image published by the pipeline is `linux/amd64` only, and our kind node is `arm64` (Apple Silicon). The pod first showed `ImagePullBackOff` with the message "no match for platform in manifest". To test locally we built an `arm64` image from the same code, with the same name and tag and with `BUILD_SHA` set to the same commit, and loaded it into the node with `kind load docker-image`. The files in Git are not changed and point to the published image.
