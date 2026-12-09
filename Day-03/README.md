 # Day 03 — Kubernetes Installation and Cluster Setup
- Install kubectl
- Install Docker
- Install Kind
- Create Kind cluster
- Multi-node Kind cluster
- kubeconfig
- kubectl context
- Cluster information

# 1. Prerequisites
Before installing Kubernetes tools, make sure you have:
Requirement	         Purpose
Ubuntu Linux	         Operating environment
Internet connection	 Download required tools
Docker	                 Runs Kubernetes nodes as containers
kubectl	                 Communicates with Kubernetes
Kind	                 Creates local Kubernetes clusters

# Install kubectl

kubectl is a command-line tool used to communicate with the Kubernetes cluster.

It allows us to create, update, delete, and manage Kubernetes resources such as Pods, Deployments, Services, and ConfigMaps.

Command -:

sudo apt update
sudo apt install -y kubectl
kubectl version --client  ( verify install ya not )

# Install Docker

Docker is a containerization platform used to build, package, and run applications inside containers.

Why do we need Docker for Kind?

Kind uses Docker containers as Kubernetes nodes

For example:
- One Docker container can work as a Control Plane node.
- Other Docker containers can work as Worker nodes.

Command -:


## Install Docker on Windows

### Step 1: Open Official Documentation

https://docs.docker.com/desktop/setup/install/windows-install/

### Step 2: Download Docker Desktop

https://www.docker.com/products/docker-desktop/

### Step 3: Install Docker Desktop

1. Run Docker Desktop Installer.exe.
2. Select WSL 2 backend if prompted.
3. Complete the installation.
4. Restart Windows if required.

### Step 4: Start Docker Desktop

Open Docker Desktop from the Windows Start Menu.

Wait until Docker Engine is running.

### Step 5: Verify Docker Installation

Check Docker version:

```powershell
docker --version
```

Check Docker Client and Server:

```powershell
docker version
```

Run a test container:

```powershell
docker run hello-world
```

If you see "Hello from Docker!", Docker is successfully installed.


# Install Kind

Kind stands for Kubernetes IN Docker.

It is a tool used to create local Kubernetes clusters using Docker containers as nodes.

Command -:

## Install Kind on Windows

### Step 1: Open Official Documentation
https://kind.sigs.k8s.io/docs/user/quick-start/#installation

### Step 2: Install Kind using Chocolatey

Open PowerShell as Administrator.

```powershell
choco install kind

### Step 3: Verify kind install 
 kind version


# Create First Kind Cluster 


# Create Your First Kubernetes Cluster Using Kind

## Step 1: Start Docker Desktop


1. Open Docker Desktop.
2. Wait until Docker Engine is running.
3. Open PowerShell or Ubuntu WSL.

```bash
docker --version
docker ps
```

## Step 2: Verify Kind

```bash
kind version
```

## Step 3: Verify kubectl

```bash
kubectl version --client
```

## Step 4: Create a Kind Cluster

```bash
kind create cluster
```

## Step 5: List Kind Clusters

```bash
kind get clusters
```

## Step 6: Check Cluster Information

```bash
kubectl cluster-info
```

## Step 7: Check Kubernetes Nodes

```bash
kubectl get nodes
```

## Step 8: Check Docker Containers

```bash
docker ps
```

## Step 9: Check Kubernetes Context

```bash
kubectl config get-contexts
kubectl config current-context
```

## Step 10: Check Kubeconfig

```bash
kubectl config view
```

## Step 11: Delete Kind Cluster

```bash
kind delete cluster
```

## Result

Successfully created my first Kubernetes cluster using Kind.



