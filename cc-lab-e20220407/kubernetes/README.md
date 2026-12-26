# Submission — Kubernetes and Amazon EKS

Copy this template to `cc-lab-YOUR_ID/kubernetes/README.md` in your own repository. Follow [the instructions](kubernetes-instruction.md). Put your screenshots in `kubernetes/images/`, your application files in `kubernetes/app/` and your YAML files in `kubernetes/k8s/`.

- **Student name:** Yi-Monirom
- **Student ID:** e20220407
- **Learner Lab user name:** `voclabs/user5623389=YI_MONIROM`
- **Date completed:** 2026-12-26

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![Docker Desktop with tickets-web, 3/3 pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://k8s-default-ticketsw-0faf6023b2-2fcf35e3fae17040.elb.us-east-1.amazonaws.com:8081/`
- **Tested by:*alone* (alone, or team number and tests passed, for example 6 of 7)

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

![The pods before and after the node was drained](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?
   - The **Deployment** (through the **ReplicaSet** it manages) made that happen. It compares the desired number of pods (`replicas: 3`) with the actual number of pods matching the label selector `app: tickets-web`. When one pod was deleted, only 2 matching pods remained, so it immediately created a replacement pod to restore the count to 3.

2. You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?
   - Running `kubectl scale` only changed the live cluster state temporarily; `k8s/deployment.yaml` still had `replicas: 3`. When I ran `kubectl apply -f k8s/`, Kubernetes reconciled the cluster back to match the YAML file. To keep five pods, change `replicas: 3` to `replicas: 5` in `k8s/deployment.yaml`.

3. The site kept answering during the update to version 2. Explain the part of the `readinessProbe` in this.
   - The `readinessProbe` performs an HTTP GET check on `/whoami` (port `80`). During the rolling update, Kubernetes starts a new `v2` pod and waits until its `readinessProbe` succeeds before adding it to the Service endpoints and removing an old `v1` pod. This ensures traffic is only sent to pods that are ready to answer, preventing downtime.

4. `service.yaml` is the same file in both parts. What did it create on your computer, and what did it create on AWS?
   - Both environments used `type: LoadBalancer` to expose the `tickets-web` pods. On my computer (using **minikube** with `minikube tunnel`), it exposed the Service locally at `10.100.18.125:8081` (routing traffic to the local cluster pods). On **Amazon EKS**, the same `service.yaml` created an **AWS Elastic Load Balancer** with the public DNS name `k8s-default-ticketsw-0faf6023b2-2fcf35e3fae17040.elb.us-east-1.amazonaws.com` on port `8081`.

5. Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.
   - **One thing I had to manage in EKS:** EC2 worker nodes (creating the `tickets-nodes` managed node group with two `t3.medium` instances, plus EKS add-ons like `vpc-cni`, `kube-proxy`, and `coredns`), whereas Fargate is serverless and manages the underlying compute for you.
   - **One advantage of Kubernetes:** **Portability** — the exact same `deployment.yaml` and `service.yaml` files run on my local computer, on AWS EKS, or on any other cloud/on-prem Kubernetes cluster with minimal changes (just the image URL).

## Problems and how I solved them (optional)

- **Skipped Docker Desktop / disk space:** My root disk was 99% full, so I skipped Docker Desktop, freed space, and used `minikube` (`--driver=docker`) with my existing Docker Engine. Because minikube used the `containerd` runtime, `eval $(minikube docker-env)` did not list the built image; I used `minikube image build -t tickets-web:v1 app` (and `v2`) instead.
- **Port 8080 conflict:** Another local process responded on port `8080`, so I changed `k8s/service.yaml` to port `8081`.
- **EKS nodes stuck `NotReady`:** After creating the cluster with custom configuration, `vpc-cni`, `kube-proxy`, and `coredns` were missing from `kube-system`. Installing them with `aws eks create-addon` brought both nodes to `Ready`.
- **Empty `$REPO` in CloudShell:** The first `sed` command wrote `image: :v2` (`InvalidImageName`) because `$REPO` was empty. Re-running `REPO=$(aws ecr describe-repositories ...)` and updating `k8s/deployment.yaml` fixed it.
- **EKS `LoadBalancer` stuck `<pending>`:** `kubectl describe service tickets-web` reported `FailedBuildModel ... unable to resolve at least one subnet`. Tagging both public subnets (`kubernetes.io/role/elb=1` and `kubernetes.io/cluster/tickets-eks=shared`) and annotating `tickets-web` with `service.beta.kubernetes.io/aws-load-balancer-subnets` and `service.beta.kubernetes.io/aws-load-balancer-scheme=internet-facing` resolved it.

## AI note (optional)

When my EKS nodes stayed `NotReady`, the AI assistant suggested running `kubectl get pods -n kube-system` to check for missing system pods. I ran it in CloudShell, saw that `aws-node`, `kube-proxy`, and `coredns` were missing, installed the three EKS add-ons with `aws eks create-addon`, and verified with `kubectl get nodes` that both nodes changed to `Ready`.

## Clean up

- [x] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [x] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [x] ECR repository `tickets-web` deleted.
- [x] No EC2 instance is running.
- [x] Local application deleted and the Docker Desktop cluster stopped.