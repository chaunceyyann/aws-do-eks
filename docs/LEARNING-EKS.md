# One-hour EKS learning path

Goal: understand the [Large Scale Inference on Amazon EKS](https://www.youtube.com/watch?v=g9XRhGhQhAE) video without copying its 40-node Inferentia setup.

This is a lesson, not a product. Do not create or scale an AWS cluster until the last section.

Hands-on we already ran on a **local** cluster (not EKS): [HANDS-ON.md](HANDS-ON.md).

## Two names you must keep separate

| Name | What it is | Touch it? |
| --- | --- | --- |
| `eks-inference-workshop` | Existing workshop / inference cluster this repo already pointed at | No. Leave it alone. |
| `eks-learn-lab` | Learning cluster defined in `wd/conf/eksctl/yaml/eks-learn.yaml` | Only after you understand cost. |

AWS profile for this learning work: `infra-developer`.

## Minute 0–10: what the video actually is

The video is a 7-minute demo of **aws-do-inference**, not this repository.

```
aws-do-eks (this repo)          aws-do-inference (the video)
----------------------          ----------------------------
Create / resize the cluster     Pack many models onto the cluster
VPC, node groups, IAM           Container images, deploy.sh, tests
"How many machines?"            "How many models per machine?"
```

The video's own docs say: *it is assumed an EKS cluster already exists* (usually created with aws-do-eks).

Video numbers, so you can map them later:

- 40 `inf1.6xlarge` worker nodes
- 160 model-server **Pods**
- 19 models packed into each Pod
- 160 × 19 = 3,040 models
- Target: under 100 ms per request, under $100/hour

We will not recreate that scale. Those Inferentia nodes are expensive. Learning does not need 3,000 models.

## Minute 10–20: the EKS picture

Think in four layers. Each layer is just a name for a real thing.

1. **Account + profile** — who is allowed to call AWS. Here: `infra-developer`.
2. **EKS control plane** — the Kubernetes API you talk to with `kubectl`. AWS runs this for you. You pay for it even if you have zero worker nodes.
3. **Node group** — a set of EC2 machines (nodes) that join the cluster. `desiredCapacity` is "how many machines are on right now."
4. **Pods** — one or more containers scheduled onto those machines. This is what the video deploys with `deploy.sh`.

A request in the video travels like this:

```
client  ->  Kubernetes Service (stable name)
        ->  one of 160 Pods
        ->  one of 19 models inside that Pod
        ->  Inferentia chip on that node
        ->  JSON response in ~20 ms
```

You do not need to memorize Kubernetes. You need this mapping:

- **Node** = a machine (`t3.medium` in the learning lab, `inf1.6xlarge` in the video)
- **Pod** = a running container group (one model-server in the video)
- **Deployment** = "keep N copies of this Pod running"
- **Service** = a stable DNS name that load-balances to matching Pods

## Minute 20–35: the three config files in this repo

aws-do-eks hides `eksctl` behind scripts. The scripts only do what the config files say.

### 1. `.env` (project)

Used when you build/run the helper container.

- `AWS_PROFILE=infra-developer` — which AWS identity to use
- `AWS_DEFAULT_REGION=us-west-2` — default region
- `VOL_MAP` — mounts `~/.aws`, `~/.kube`, and `wd/conf` into the container

### 2. `wd/conf/env.conf` (which cluster the scripts target)

Two lines matter:

```bash
export IMPL=impl/eksctl/yaml
export CONF=conf/eksctl/yaml/eks-learn.yaml
```

`IMPL` = which tool (`eksctl` + yaml).
`CONF` = which cluster file. This is now the learning lab, not `eks-inference-workshop.yaml`.

If `CONF` still pointed at the workshop file, `./eks-create.sh` / `./eks-update.sh` / `./eks-delete.sh` would operate on the wrong cluster.

### 3. `wd/conf/eksctl/yaml/eks-learn.yaml` (the cluster itself)

Read every field. They are ordinary English once you know the words:

- `metadata.name: eks-learn-lab` — the AWS cluster name. Must stay different from `eks-inference-workshop`.
- `region: us-west-2` — same region as the workshop file, different cluster.
- `managedNodeGroups[].instanceType: t3.medium` — cheap CPU, not Inferentia.
- `desiredCapacity: 0` — declare the node group, start with **zero** paid worker machines.
- `maxSize: 2` — you cannot accidentally scale to 40.

Compare that with `eks-inference-workshop.yaml`: it already asks for `c5.2xlarge`, `c7g.4xlarge`, and `inf2.8xlarge` at `desiredCapacity: 1` each. That is a real bill. Leave it.

What `./eks-create.sh` really runs, once you are inside the helper container:

```bash
eksctl create cluster -f ${ENV_HOME}${CONF}
```

That is the whole trick of the do-framework: a short script name around a long `eksctl` command.

## Minute 35–45: how the video scripts map onto Kubernetes

You do not need aws-do-inference cloned yet. Map the video commands to objects you already know:

| Video step | What it actually does |
| --- | --- |
| `config.sh` | Sets registry, model count, instance type |
| `build.sh` / `trace.sh` / `pack.sh` | Build a container image that can serve models |
| `login.sh` + `pack.sh push` | Push that image to ECR (a container registry) |
| Scale node group to 40 | Change `desiredCapacity` on an Inferentia node group |
| `deploy.sh` | Generate Deployment + Service YAML and `kubectl apply` |
| sequential / random / benchmark tests | HTTP requests from inside the cluster |
| `deploy.sh stop` | Delete those Deployments |
| Scale node group to 0 | Stop paying for Inferentia machines |

`docs/learn/hello-pod.yaml` is the same idea with one Pod and one Service. Read the comments in that file now.

## Minute 45–55: commands you will use later (do not run create/delete yet)

On a machine that has the `infra-developer` profile (this cloud session does not):

```bash
export AWS_PROFILE=infra-developer
export AWS_DEFAULT_REGION=us-west-2

# Read-only. Lists every EKS cluster this profile can see.
aws eks list-clusters --region us-west-2
aws eks list-clusters --region us-east-1
aws eks list-clusters --region us-east-2
```

If `eks-inference-workshop` appears, you found the other cluster. Do not update or delete it.

To *look* at it without changing it:

```bash
aws eks describe-cluster --name eks-inference-workshop --region us-west-2 --query cluster.status
aws eks list-nodegroups --cluster-name eks-inference-workshop --region us-west-2
```

To point `kubectl` at the **learning** cluster only, after it exists:

```bash
aws eks update-kubeconfig \
  --name eks-learn-lab \
  --region us-west-2 \
  --profile infra-developer
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```

Always read `kubectl config current-context` before `apply` or `delete`.

## Minute 55–60: cost and the next session

Approximate on-demand costs (us-west-2, order of magnitude only):

- EKS control plane: about `$0.10/hour` even with zero nodes
- `t3.medium` worker: a few cents per hour
- Video-scale `inf1.6xlarge` × 40: tens of dollars per hour

Next session, in this order, and only if you still want a live cluster:

1. Confirm `aws sts get-caller-identity --profile infra-developer`
2. `aws eks list-clusters` and write down existing names
3. Create **only** `eks-learn-lab` (control plane + `desiredCapacity: 0`)
4. Scale `learn-cpu` to `1`, apply `docs/learn/hello-pod.yaml`
5. `kubectl get pods,svc` and exec a curl from another pod
6. Scale back to `0` when you stop for the day

Do not start aws-do-inference until you can explain node, pod, and service in your own words.
