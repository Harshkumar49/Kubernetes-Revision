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

 ```bash
  mkdir day-05
  cd day-05
```

--> Create Yaml file 
  
  ```bash
   vim kind-cluster.yml
  ```

--> kind-cluster.yml file look like this 

``` bash
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
  - role: control-plane
  - role: worker
 ```

# 4. Create Your First Kubernetes Cluster

-- Command execute it after the create yml file

  ```bash
  - kind create cluster --name my-first-cluster --config kind-cluster.yml
  ```
# 5. Verify Cluster Creation

--> Command check kind cluster 
 
  ```bash
  - kind get clusters
  ```
--> Check Kubernetes nodes:

  ```bash
  - kubectl get nodes
  ```
--> Expected Output 

```bash
NAME                            STATUS   ROLES
my-first-cluster-control-plane  Ready    control-plane
my-first-cluster-worker         Ready    <none>
```

# 6. Verify Kubernetes Cluster Connection

--> Check the current Kubernetes context:

  ```bash
   - kubectl config current-context
  ```

--> Expected:

  ```bash
  - kind-my-first-cluster
  ```

--> Check all available contexts:
  
  ```bash
   - kubectl config get-contexts
  ```

--> if you want to switch cluster first to second then do this
 
  ```bash
  - kubectl config use-context kind-second-cluster
  ```

# 7. Delete Your First Cluster

--> After completing the practice, delete your cluster:

  ```bash
  - kind delete cluster --name my-first-cluster
  ```
--> verify cluster is delete ya not 
 
  ```bash
  - kind get clusters
  ```


Final Result

Congratulations! You have successfully learned how to:

- Install and verify Kubernetes tools.

- Create a Kind configuration file.

- Create a multi-node Kubernetes cluster.

- Understand Control Plane and Worker Nodes.

- Verify Kubernetes nodes.

- Manage Kubernetes contexts.

- Delete a Kubernetes cluster.

Next Step: Learn about Kubernetes Pods and how to deploy your first application.

