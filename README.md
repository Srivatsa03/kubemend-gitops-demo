# kubemend-gitops-demo

The GitOps repository for a live [kubemend](https://github.com/Srivatsa03/kubemend)
deployment. **Argo CD reconciles this repository into a Kubernetes cluster**, and
kubemend is given write access to it and nothing else.

This repo exists so the central claim can be checked rather than taken on trust:

> kubemend holds no cluster credentials and issues no write to the Kubernetes
> API. Its only write surface is a commit here.

## What you are looking at

```
clusters/prod/     the desired state of the cluster — Argo CD syncs this
argocd/            the Argo CD Application that watches it
```

## The commits

Commits authored by `kubemend` were written by the agent, unattended, in
response to something breaking in the cluster. Each one carries the evidence
that produced it, the blast radius, and the instruction to undo it:

```
rollback payments/deployment/checkout

Observed:
  [critical] cannot pull image nginx:1.27-alpine-typo for checkout-...

Changed:
  restored clusters/prod/checkout.yaml to <sha>
    reason: image_pull: cannot pull image nginx:1.27-alpine-typo

Blast radius: 2 pod(s) across 1 workload(s).
Undo: git revert this commit.
```

A `Revert "..."` commit means the agent watched its own fix, saw the workload
had not recovered, and withdrew the change itself.

Pull requests opened by the agent are plans its policy holds at `propose` —
changes it is not trusted to apply unattended.

---

Apache-2.0 · the agent lives at [github.com/Srivatsa03/kubemend](https://github.com/Srivatsa03/kubemend)
