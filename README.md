# Marcsello Corp. k8s System

## Setup

### Step 0: Prerequisites

1. Have a minimal working cluster with just the networking plugin configured (`marcsellocorp-infra`'s `kubernetes` role does basically that.)
2. Install ArgoCD
3. Set up argocd CLI (At this point using port-forward for API access is probably the best option)
4. Change the default admin password!

### Step 1: Bootstrap

First bootstrap the `system` project and the application that will deploy the other system applications.

```shell
kubectl apply -f https://raw.githubusercontent.com/marcsello/marcsellocorp-k8s-system/refs/heads/new-wave/bootstrap.yaml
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
