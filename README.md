# Marcsello Corp. k8s System

This is the certified Marcsello Corp k8s system delivered via ArgoCD. This repo contains only the system components. All components here are delivered trough Helm charts, with some values and sometimes extra resources. An ingress for ArgoCD is configured as well.

## Setup

### Step 0: Prerequisites

Have a minimal working cluster with just the networking plugin configured (`marcsellocorp-infra`'s `kubernetes` role does basically that.) and have adming kubectl access to it.

Also have [ArgoCD CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/) installed.

### Step 1: Install ArgoCD

**NOTE:** This is an excerpt from <https://argo-cd.readthedocs.io/en/stable/getting_started/>. Ensure that the contents here are up to date.

Install ArgoCD:

```shell
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Forward the admin port (maybe put this in a tmux or something):

```shell
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Inspect the admin password:

```shell
argocd admin initial-password -n argocd
```

And change it:

```shell
argocd login localhost:8080
argocd account update-password
```

### Step 2: Bootstrap

First bootstrap the `system` project and the application that will deploy the other system applications.

```shell
kubectl apply -f https://raw.githubusercontent.com/marcsello/marcsellocorp-k8s-system/refs/heads/main/bootstrap.yaml
```

### Step 3: Sync main application

Now sync the main application that pulls in the system applications. It should create the system applications under the `system` project.

```shell
argocd app sync argocd/marcsellocorp-k8s-system
```

### Step 4: Sync system applications

Lastly, sync all applications in the `system` project.

```shell
argocd app sync --project=system
```

**NOTE:** Sync might fail for the first time because it's doing a lot of things that depend on each-other without waiting for all components to start up properly, but after the second or third try it should go trough.

**NOTE:** Traefik may stuck in progressing mode, until you complete the last extra step below.

### Extra step: Update node ports

The Traefik app is deployed using node port. Set that on the load-balancer if needed.

---

After that's done, you should have a k8s cluster with all the Marcsello Corp.(r) system components deployed, and ready to accept applications.

For bonus street cred, configure GitHub webhooks: <https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/>
