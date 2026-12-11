# Create Your First Kubernetes Cluster Using Kind  

### The Process is to Create First Cluster is -:

# 1. First Ensure Docker Login and Install

--> Command login Docker

 - docker --version ( check first docker is install ya not )
 - first go docker desktop -> Setting -> Person token (PAT) Generate Token 
 - Go to Ubuntu Terminal
 - Docker login -u <username dockerdesktop>
 - password : paste the token here
 
# 2. Create kind-cluster.yml file 

--> Create a configuration file for your first Kubernetes cluster.

 - mkdir day-05
 - cd day-05

--> Create Yaml file 

  - vim kind-cluster.yml

--> kind-cluster.yml file look like this 

kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
  - role: control-plane
  - role: worker

# 4. Create Your First Kubernetes Cluster

-- Command execute it after the create yml file

  - kind create cluster --name my-first-cluster --config kind-cluster.yml

# 5. Verify Cluster Creation

--> Command check kind cluster 

  - kind get clusters

--> Check Kubernetes nodes:

  - kubectl get nodes

--> Expected Output 

NAME                            STATUS   ROLES
my-first-cluster-control-plane  Ready    control-plane
my-first-cluster-worker         Ready    <none>

# 6. Verify Kubernetes Cluster Connection

--> Check the current Kubernetes context:

   - kubectl config current-context

--> Expected:

  - kind-my-first-cluster

--> Check all available contexts:

   - kubectl config get-contexts

--> if you want to switch cluster first to second then do this

  - kubectl config use-context kind-second-cluster

# 7. Delete Your First Cluster

--> After completing the practice, delete your cluster:

  - kind delete cluster --name my-first-cluster

--> verify cluster is delete ya not 

  - kind get clusters


