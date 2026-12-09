Day 01 — Introduction to Kubernetes
- What is Kubernetes?
- What is container orchestration?
- Why Kubernetes?
- Kubernetes features
- Kubernetes architecture
- Control Plane and Worker Nodes
- Kubernetes vs Docker
- Minikube vs Kind vs Kubeadm

# What is Kubernetes ?

 --> Kubernetes (K8s) is an open-source container orchestration platform used to automate the deployment, scaling, management, and networking of containerized applications across a cluster of machines.

It helps developers and DevOps engineers manage containers efficiently without manually managing every container on every server.

Kubernetes was originally developed by Google and is now maintained by the Cloud Native Computing Foundation (CNCF).

Real-world example
Imagine you own an e-commerce website.

During normal days, 1,000 users visit your website. During a sale, 100,000 users visit your website.

You need more application instances to handle the increased traffic.

Kubernetes can:
1. Increase the number of application replicas.
2. Distribute traffic between application instances.
3. Restart containers when they fail.
4. Replace unhealthy application instances.
5. Manage application deployment across multiple machines.

# What is Container orchestration ?

--> Container orchestration is the automated process of deploying, scheduling, managing, scaling, networking, and maintaining containers across multiple machines.

It helps organizations manage large numbers of containers without manually performing every operation.


Real-world example
Suppose you run an online shopping application with three services:
1. Frontend
2. Backend
3. Database
You deploy these services inside containers.

If your backend container crashes, the orchestration platform can help restore the desired application state. Kubernetes continuously monitors the actual state and compares it with the desired state. If the actual state does not match the desired state, Kubernetes takes corrective actions where supported.

# Why Kubernetes ? 

--> Kubernetes is used because it provides a scalable, automated, and reliable platform for managing containerized applications across multiple machines.

It reduces manual operational work and helps maintain the desired state of applications.


Why do companies use Kubernetes?
Reason	Explanation
Automation	Automates many application management operations.
Scalability	Supports increasing or decreasing application replicas.
High Availability	Helps keep applications available by maintaining desired replicas and replacing failed workloads.
Self-healing	Restarts or replaces unhealthy workloads according to configuration.
Load Balancing	Provides Service-based traffic distribution.
Portability	Runs across different infrastructure environments with suitable configuration.
Resource Management	Schedules workloads based on available resources and resource requests.
Rolling Updates	Supports gradual application updates.
Rollbacks	Supports reverting Deployments to earlier revisions.

# kubernetes features ?

--> Kubernetes provides several important features for managing containerized applications.
 Automated Scheduling
Definition: Automated scheduling is the process by which Kubernetes selects a suitable worker node to run a newly created Pod based on resource requirements, scheduling rules, and node availability.


Simple example

Suppose your cluster has five worker nodes.
You create a Pod, and Kubernetes Scheduler selects an appropriate node to run it.


# Self- healing ?

--> Definition: Self-healing is a Kubernetes capability that helps maintain the desired application state by restarting failed containers, replacing failed Pods, and removing unhealthy Pods from Service endpoints when configured appropriately.

Example:

Suppose you create a Deployment with three replicas.

If one Pod fails, Kubernetes works to bring the number of replicas back to three.


# Kubernetes Architecture 

--> Kubernetes architecture is the design and structure of a Kubernetes cluster. It explains how different components work together to deploy, manage, schedule, monitor, and maintain containerized applications.

Kubernetes architecture tells us:
- Where our application containers run.
- Who manages the containers.
- Who decides which node will run a Pod.
- How applications communicate with each other.
- How Kubernetes maintains the desired number of replicas.
- How the cluster manages failures.


A Kubernetes cluster is mainly divided into two major parts:
1. Control Plane — The brain of Kubernetes.
2. Worker Nodes — The machines where our applications run.


The most important architecture concepts
- Control Plane = Brain of Kubernetes.
- API Server = Entry point for Kubernetes API requests.
- etcd = Stores cluster data.
- Scheduler = Selects a node for a Pod.
- Controller Manager = Maintains desired state.
- Kubelet = Ensures Pods are running.
- Kube-proxy = Implements Service networking rules.
- Container Runtime = Runs containers.
- Pod = Smallest deployable unit.
- Worker Node = Runs application workloads.

# Kubernetes Architecture Image here 

<img width="1536" height="1024" alt="Kubernetes Architecture Infographic" src="https://github.com/user-attachments/assets/dd407110-7148-4409-83cc-b79e69941c8f" />









# Control Plane Vs Worker Node 

1. Control Plane

The Control Plane is the brain of a Kubernetes cluster. It manages and controls the entire cluster, makes decisions, monitors worker nodes, and ensures that applications run according to the desired configuration.


Main components of Control Plane
Component	Simple explanation
API Server	Entry point of Kubernetes. Receives all requests.
Scheduler	Decides which Worker Node should run a new Pod.
Controller Manager	Monitors the cluster and maintains the desired state.
etcd	Stores Kubernetes cluster data and configuration.

2. Worker Node

A Worker Node is a machine (physical or virtual) inside a Kubernetes cluster where your actual applications run.

Main components of Worker Node

Component	        Simple explanation
Kubelet	                Communicates with the Control Plane and ensures Pods are running as instructed.
Kube-proxy	        Helps manage network communication for Kubernetes Services.
Container Runtime	Runs containers, for example, containerd or CRI-O.
Pods	                 Smallest deployable units in Kubernetes that contain containers.



#  Kubernetes Vs Docker 

# Difference Between Docker and Kubernetes

| Basis | Docker | Kubernetes |
|---|---|---|
| **Definition** | Docker is a containerization platform used to build, package, and run applications inside containers. | Kubernetes is a container orchestration platform used to manage and control containers across multiple machines. |
| **Main Purpose** | To create and run containers. | To manage and orchestrate containers. |
| **Working** | Runs applications inside individual containers. | Manages multiple containers across multiple nodes. |
| **Container Management** | Provides basic container management. | Provides advanced container management. |
| **Scaling** | Containers can be scaled manually. | Automatically scales applications based on configuration and resource usage. |
| **Load Balancing** | Does not provide Kubernetes-style built-in service load balancing. | Provides service-based load balancing across application Pods. |
| **Self-Healing** | Does not automatically provide Kubernetes-style self-healing. | Automatically restarts or replaces failed containers and Pods to maintain the desired state. |
| **Networking** | Provides container networking. | Provides networking between Pods and Services across a cluster. |
| **Deployment** | Applications can be deployed using Docker commands and Docker Compose. | Applications can be deployed using YAML files and `kubectl`. |
| **Architecture** | Uses Docker Engine to build and run containers. | Uses a Control Plane and Worker Nodes to manage workloads. |
| **High Availability** | Requires additional tools and configuration. | Supports high availability through multiple nodes and replicas. |
| **Storage** | Supports volumes to store persistent data. | Supports Persistent Volumes (PV) and Persistent Volume Claims (PVC). |
| **Best For** | Building, packaging, and running containerized applications. | Managing, scaling, and maintaining containerized applications in production. |
| **Example** | Running an Nginx container using `docker run`. | Running multiple Nginx Pods using Kubernetes Deployments. |

## Quick Revision

- Docker = Containerization
- Kubernetes = Container Orchestration

**Remember:** Docker builds and runs containers, whereas Kubernetes manages containerized applications at scale.

 
