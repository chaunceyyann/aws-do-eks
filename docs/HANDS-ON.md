# Hands-on session: same kubectl as EKS, local cluster

This session used a **local k3s cluster** named context `learn-local`.
It is not `eks-inference-workshop` and not `eks-learn-lab` on AWS.

There are no `infra-developer` credentials in this environment, so we
could not create a real EKS cluster. The kubectl objects and commands
below are the same ones you will use on EKS.

## What we ran

```bash
# You are talking to the local cluster
kubectl config current-context          # learn-local
kubectl get nodes

# 1. One Pod + one Service
kubectl apply -f docs/learn/hello-pod.yaml
kubectl get pods,svc -o wide
kubectl logs hello-learn
kubectl run curlbox --image=curlimages/curl:8.13.0 --restart=Never --rm -i \
  --command -- curl -sS http://hello-learn:5678
# -> hello from eks-learn-lab

# 2. Replace the lone Pod with a Deployment (2 copies)
kubectl delete pod hello-learn
kubectl apply -f docs/learn/hello-deploy.yaml
kubectl get pods -l app=hello-learn
# Service still works because it selects label app=hello-learn
kubectl run curlbox --image=curlimages/curl:8.13.0 --restart=Never --rm -i \
  --command -- curl -sS http://hello-learn:5678
# -> hello from the learn lab

# 3. Scale, then delete one Pod and watch it come back
kubectl scale deploy/hello-learn --replicas=3
kubectl delete pod <one-of-the-hello-learn-pods>
kubectl get pods -l app=hello-learn
```

## What that proved

| Action | Lesson |
| --- | --- |
| `apply` Pod + Service | Kubernetes stores desired state; kubelet starts the container |
| Pod got IP `10.42.0.4` | A Pod is a real process on a Node, with its own address |
| Service `hello-learn:5678` | Other Pods call a **name**, not a Pod IP |
| Delete Pod, apply Deployment | A lone Pod stays dead; a Deployment replaces it |
| Scale to 3 | `replicas` is "how many copies" |
| Delete one replica | Deployment created a new Pod (`xkrrw`) to get back to 3 |

That last row is the same idea as the video's 160 model-server Pods.
The video uses a Deployment (via `deploy.sh`). If a node dies, Kubernetes
starts those Pods on another node.

## What this is not

- Not AWS EKS. Control plane is k3s on this machine, not AWS.
- Did not touch `eks-inference-workshop`.
- Did not create `eks-learn-lab` (needs `aws` + `infra-developer`).

Next hands-on on a machine with that profile:

```bash
export AWS_PROFILE=infra-developer
aws sts get-caller-identity
aws eks list-clusters --region us-west-2
```

Read-only first. Then, if you want a real EKS lab, create **only** `eks-learn-lab`.
The same `hello-pod.yaml` / `hello-deploy.yaml` apply there unchanged.
