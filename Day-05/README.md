# Create Your First Kubernetes Cluster Using Kind

In this guide, you will learn how to create your first Kubernetes cluster using **Kind (Kubernetes IN Docker)**.

We will create a multi-node Kubernetes cluster containing:
- 1 Control Plane Node
- 1 Worker Node

Follow each step and copy the commands to create your own cluster.

---

## Prerequisites

Before creating your cluster, make sure you have installed:

- Docker Desktop
- Ubuntu (WSL2)
- kubectl
- Kind

### Step 1: Verify Installations

Open your Ubuntu terminal and execute these commands:

**Check Docker:**
```bash
docker --version
```

**Check Docker is running:**
```bash
docker ps
```

**Check kubectl:**
```bash
kubectl version --client
```

**Check Kind:**
```bash
kind version
```

If all commands work successfully, you are ready to create your cluster.

---

## Step 2: Create a Project Directory

Create a directory for Day-05 practice:

```bash
mkdir -p Day-05
cd Day-05
```

---

## Step 3: Create the Kind Configuration File

Create a YAML configuration file:

```bash
vim kind-cluster.yml
```

Add the following configuration:

### kind-cluster.yml

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
  - role: control-plane
  - role: worker
```

**Understanding the configuration:**

| Configuration | Meaning |
|---|---|
| kind: Cluster | Defines a Kind cluster |
| apiVersion | Kind configuration API version |
| control-plane | Manages the Kubernetes cluster |
| worker | Runs application workloads |

Save and exit the file.

In Vim:
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

## Step 4: Create Your First Kubernetes Cluster

Execute the following command:

```bash
kind create cluster --name my-first-cluster --config kind-cluster.yml
```

**What does this command do?**

- `kind create cluster` → Creates a new Kubernetes cluster.
- `--name my-first-cluster` → Gives your cluster a name.
- `--config kind-cluster.yml` → Uses your YAML configuration file.

Kind will download the required node image (if needed) and create your cluster using Docker containers.

---

## Step 5: Verify Cluster Creation

**1. Check available Kind clusters:**

```bash
kind get clusters
```

Expected output:

```text
my-first-cluster
```

**2. Check Kubernetes nodes:**

```bash
kubectl get nodes
```

Expected output (versions and ages may differ):

```text
NAME                            STATUS   ROLES           AGE   VERSION
my-first-cluster-control-plane  Ready    control-plane   ...   ...
my-first-cluster-worker         Ready    <none>          ...   ...
```

If both nodes show `Ready`, your Kubernetes cluster is running successfully.

---

## Step 6: Verify Kubernetes Context

A Kubernetes context tells kubectl which cluster it should communicate with.

**1. Check the current context:**

```bash
kubectl config current-context
```

Expected output:

```text
kind-my-first-cluster
```

**2. Check all available contexts:**

```bash
kubectl config get-contexts
```

**3. Switch to another cluster:**

For example, if you have another Kind cluster named `second-cluster`:

```bash
kubectl config use-context kind-second-cluster
```

**Note:** The second cluster must already exist before switching to its context.

---

## Step 7: Check Cluster Information

Check the Kubernetes cluster information:

```bash
kubectl cluster-info
```

Check all nodes:

```bash
kubectl get nodes -o wide
```

Check all namespaces:

```bash
kubectl get namespaces
```

---

## Step 8: Delete Your First Kubernetes Cluster

After completing your practice, delete the cluster:

```bash
kind delete cluster --name my-first-cluster
```

Verify that the cluster has been deleted:

```bash
kind get clusters
```

If the cluster was your only Kind cluster, the output will be empty.

---

## Final Result

Congratulations! You have successfully learned how to:

- Install and verify Kubernetes tools.
- Create a Kind configuration file.
- Create a multi-node Kubernetes cluster.
- Understand Control Plane and Worker Nodes.
- Verify Kubernetes nodes.
- Manage Kubernetes contexts.
- Delete a Kubernetes cluster.

**Next Step:** Learn about Kubernetes Pods and how to deploy your first application.

---

**Happy Learning! 🚀**

