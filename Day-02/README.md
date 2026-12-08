 Day 02 — Kubernetes Architecture Components
- API Server
- etcd
- Scheduler
- Controller Manager
- Cloud Controller Manager
- Kubelet
- Kube-proxy
- Container Runtime
- How Kubernetes components communicate

# API Server (kube-apiserver) 

API Server is the main entry point of Kubernetes that receives and processes all requests from users, administrators, and other Kubernetes components.       It validates requests and communicates with other components to manage the cluster.

Example: When you run kubectl get pods, your request goes to the API Server, which retrieves the required information from the cluster.

# etcd

 etcd is a distributed key-value database that stores all important Kubernetes cluster data, such as nodes, pods, configurations, and cluster state. It acts as the main storage system for Kubernetes.

Example: When you create a Deployment, Kubernetes stores its configuration and desired state in etcd through the API Server.


# Scheduler (kube-scheduler)
 Scheduler is a Kubernetes control plane component that decides which worker node should run a newly created Pod. It selects a suitable node by checking available resources, CPU, memory, and scheduling rules.

Example: If you create an Nginx Pod, the Scheduler checks available worker nodes and selects the most suitable node to run that Pod.

# Controller Manager (kube-controller-manager)

 Controller Manager runs different controllers that continuously monitor the cluster and make sure the actual state matches the desired state. It automatically takes corrective actions whenever something goes wrong.

Example: If your Deployment requires 3 Pods but one Pod gets deleted, the Controller Manager helps ensure that Kubernetes creates another Pod to maintain 3 replicas.


# Cloud Controller Manager

 Cloud Controller Manager connects Kubernetes with cloud providers like AWS, Azure, and Google Cloud. It manages cloud-specific resources such as load balancers, network routes, and cloud instances.

Example: When you create a Kubernetes Service of type LoadBalancer on AWS, the Cloud Controller Manager helps provision the external AWS load balancer.

# Kubelet

Definition: Kubelet is an agent that runs on every worker node and communicates with the API Server to receive Pod instructions. It ensures that the containers inside assigned Pods are running properly.

Example: When the Scheduler assigns an Nginx Pod to a worker node, Kubelet makes sure the required containers are started and running on that node.


# Kube-proxy

 Kube-proxy is a network component that runs on Kubernetes nodes and manages network rules to enable communication between Services and Pods. It helps route network traffic to the correct backend Pods.

Example: If multiple Nginx Pods are running behind one Kubernetes Service, kube-proxy helps route incoming traffic to the available backend Pods.

# Container Runtime

 Container Runtime is the software responsible for downloading container images and creating, starting, and stopping containers on worker nodes. Kubernetes commonly uses containerd or CRI-O as container runtimes.

Example: When Kubernetes needs to start an Nginx container, Kubelet asks the container runtime, such as containerd, to download the image and start the container.

# How Kubernetes Components Communicate

 Kubernetes components communicate mainly through the API Server, which acts as a central communication point between the control plane and worker nodes. The API Server also interacts with etcd to store and retrieve cluster information.

Example: When you create a Pod using kubectl, the API Server processes the request, the Scheduler selects a worker node, and Kubelet instructs the container runtime to start the container.
