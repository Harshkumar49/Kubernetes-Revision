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


