# Marcsello Corp. k8s System

## Setup

### Step 0: Prerequisites

Have a minimal working cluster with just the networking plugin configured (`marcsellocorp-infra`'s `kubernetes` role does basically that.). And have kubectl access to the cluster.

### Step 1: Install ArgoCD

**IMPORTANT:** This is a modified example based on <https://argo-cd.readthedocs.io/en/stable/getting_started/>

**NOTE:** I moved argocd to an alternate namespace `sys-argocd` instead of the canonical `argocd` one. I may regret this decision later on.

Install argocd to the `sys-argocd` namespace:

```shell
kubectl create namespace sys-argocd
kubectl apply -n sys-argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl patch ClusterRoleBinding argocd-application-controller -p ''
kubectl patch ClusterRoleBinding argocd-applicationset-controller -p ''
kubectl patch ClusterRoleBinding argocd-server -p ''
```

3. Set up argocd CLI (At this point using port-forward for API access is probably the best option)
4. Change the default admin password!

kubectl port-forward svc/argocd-server -n argocd 8080:443

### Step 1: Bootstrap

First bootstrap the `system` project and the application that will deploy the other system applications.

```shell
kubectl apply -f https://raw.githubusercontent.com/marcsello/marcsellocorp-k8s-system/refs/heads/main/bootstrap.yaml
```

### Step 2: Sync main application

Now sync the main application that pulls in the system applications. It should create the system applications under the `system` project.

```shell
argocd app sync argocd/marcsellocorp-k8s-system
```

### Step 3: Sync system applications

Lastly, sync all applications in the system project.

```shell
argocd app sync --project=system
```

### Extra step: Update node ports

The Traefik app is deployed using node port. Set that on the load-balancer if needed.

---

After that's done, you should have a k8s cluster with all the Marcsello Corp.(r) system components deployed, and ready to accept applications.
