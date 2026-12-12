# Day 07  – Create and Manage Pods Using YAML

1. What is a Pod?
A Pod is the smallest deployable unit in Kubernetes. It represents one or more containers that run together on the same Kubernetes worker node.

In simple words:
- A Pod is like a wrapper around one or more containers.
- A Pod provides an environment in which containers run.
- Containers inside the same Pod share the same network and can share storage.
- Every Pod gets its own IP address.
- Kubernetes manages Pods through the Control Plane.

Example:

Suppose you have a website running inside an Nginx container. Kubernetes creates a Pod to run that Nginx container.


https://chatgpt.com/s/i_6b1cde91b8d88191b588c6a325a37538


# 2. What is a Pod YAML File?

A Pod YAML file is a configuration file used to define and create a Pod in Kubernetes.

Instead of creating a Pod using long commands, we can write its configuration in a YAML file and apply it using kubectl.

YAML files use indentation (spaces) to represent data.

Common file extensions:
- .yaml
- .yml

example 

```bash
apiVersion: v1
kind: Pod
metadata:
  name: my-first-pod
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      ports:
        - containerPort: 80
 ```

# 3. Understanding Pod YAML Fields

--> Let's understand every field used in the above YAML configuration.
Field	                   Description
apiVersion	          Defines the Kubernetes API version.
kind	                  Defines the Kubernetes resource type.
metadata	          Contains information about the Pod.
name	                  Specifies the Pod name.
spec	                  Defines the desired configuration of the Pod.
containers	          Defines the containers running inside the Pod.
name	                  Specifies the container name.
image	                  Specifies the Docker image used by the container.
ports	                  Defines the container ports.
containerPort	          Specifies the port the container listens on.

Important:
- apiVersion: v1 is used for Pod resources.
- kind: Pod tells Kubernetes that we want to create a Pod.
- metadata.name must be unique within its namespace.
- spec contains the desired configuration.


#  4. Create Your First Pod Using YAML

Step 1: Create a project directory

```bash
mkdir pod-practice
cd pod-practice
 ```

Step 2: Create a YAML file

 ```bash
touch pod.yml
  ```

Step 3: Open the YAML file

 ```bash
vim pod.yml
  ```


Step 4: Write the following configuration

 ```bash
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      ports:
        - containerPort: 80
  ```

  --> Save the file.

Step 5: Create the Pod

 ```bash
kubectl apply -f pod.yml
  ```

# 5. Check Detailed Pod Information

--> To see detailed information about a particular Pod, use:

  ```bash
  kubectl describe pod nginx-pod
  ```

- Check Pod Logs
Logs help us understand what is happening inside a container.

 ```bash
 kubectl logs nginx-pod
 ```

--> If your Pod contains multiple containers, specify the container name:

```bash
kubectl logs nginx-pod -c nginx-container
```

--> To continuously watch logs:

```bash
kubectl logs -f nginx-pod
```


# 6. Execute Commands Inside a Pod

--> Sometimes we need to enter a running container to execute commands or troubleshoot problems.

```bash
kubectl exec -it nginx-pod -- /bin/bash
 ```

Understanding the command:
Option	      Meaning
exec	      Executes a command inside a container.
-i	      Keeps standard input open.
-t	      Allocates a terminal.
--	      Separates kubectl options from the command.
/bin/bash	Opens the Bash shell


--> Get all Pods:

 ```bash
 kubectl get pods
 ```

--> Get Pods with more details:

 ```bash
kubectl get pods -o wide
 ```

-> Get Pod information in YAML format:

 ```bash
 kubectl get pod nginx-pod -o yaml
 ```

--> Get Pod information in JSON format:

 ```bash
 kubectl get pod nginx-pod -o json
 ```

# 7. Update a Pod Using YAML

--> Suppose you want to change the container image in your Pod configuration.

- Old Configuration

```bash
image: nginx:latest
 ```

- Updated Configuration

```bash
image: nginx:alpine
 ```

- After updating the pod.yml file, run:

```bash
kubectl apply -f pod.yml
 ```

--> Delete the pod after the practice 

 ```bash
kubectl delete pod nginx-pod
 ```

--> check pod are delete ya not 

 ```bash
kubectl get pods
 ```

# 8. Create Multiple Containers Inside One Pod

- Kubernetes also allows us to run multiple containers inside a single Pod.

- For example, one container can run an Nginx web server, while another container can run a helper application.

--> create the pod 

 ```bash
 kubectl apply -f multi-container-pod.yml
 ```

--> Check the pod

 ```bash
 kubectl get pods
 ```

--> Check it container 

 ```bash
 kubectl describe pod multi-container-pod
 ```

# 9. Understanding Labels and Selectors

Labels are key-value pairs used to organize and identify Kubernetes resources.

--> Example 

 ```bash
 apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: development
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
  ```


--> Get Pods using labels 

 ```bash
kubectl get pods --show-labels
 ```

--> Filter Pods using a label selector:

  ```bash
  kubectl get pods -l app=nginx
  ```

# 10. Check Pod Status

- A Pod can have different phases during its lifecycle.
Pod Status	            Meaning
Pending	                   Pod has been accepted but is not ready to run yet.
Running	                   At least one container is running or starting.
Succeeded	           All containers completed successfully.
Failed	                   All containers have terminated and at least one failed.
Unknown	                   


# 11. Troubleshooting Common Pod Issues

- Sometimes a Pod does not start successfully. Here are some common issues.
  
|Problem |	                          Possible reason |
|---|---|
|ImagePullBackOff	|          Kubernetes cannot pull the container image. |
|CrashLoopBackOff	|          Container repeatedly starts and crashes. |
|Pending	  |                        Scheduling or resource problems. |
|ErrImagePull	  |                Image download failed. |
|CreateContainerConfigError|	  Container configuration problem.|


# Troubelshooting command for pods 

```bash
kubectl get pods
```

```bash
kubectl describe pod nginx-pod
```

```bash
kubectl logs nginx-pod
```

```bash
kubectl get events
```



# 12. Common Practical Command Use Daily for Pods

|Task	 |                         Command |
|---|---|
|Create a Pod|	                  kubectl apply -f pod.yml|
|List Pods	|                      kubectl get pods  |
|List Pods with details	|        kubectl get pods -o wide |
|Describe Pod	 |                 kubectl describe pod nginx-pod |
|Check Pod logs	|                 kubectl logs nginx-pod |
|Enter a container	|               kubectl exec -it nginx-pod -- /bin/bash |
|Get YAML output	 |              kubectl get pod nginx-pod -o yaml |
|Watch Pod status 	|       kubectl get pods -w |
|Delete Pod	 |              kubectl delete pod nginx-pod |
|Delete using file |	       kubectl delete -f pod.yml |


