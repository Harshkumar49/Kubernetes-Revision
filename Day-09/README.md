# Kubernetes Deplpoyments

A Deployment is a Kubernetes resource used to manage and run multiple replicas of application Pods.

It helps you deploy, update, scale, and manage your applications without manually creating or deleting Pods.

### Example 

- Imagine you have a web application running inside a Kubernetes cluster. You want to run 3 copies of your application so that if one Pod crashes, your application can continue running.

Instead of creating and managing 3 Pods manually, you create a Deployment. The Deployment automatically manages the Pods and maintains the desired number of replicas.


# Why do we need deployments ?

It is important because Without Deployments, managing Pods manually becomes difficult.

Kubernetes Deployments provide the following benefits:

| Feature                  | Description                                                   |
|--------------------------|---------------------------------------------------------------|
| Replica Management       | Maintains the desired number of Pods.                         |
| Self-Healing             | Recreates Pods when they are deleted or fail.                 |
| Scaling                  | Increases or decreases the number of Pods.                    |
| Rolling Updates          | Updates applications without taking everything down at once. |
| Rollback                 | Allows you to return to a previous application version.       |
| Declarative Management   | You define the desired state in YAML.                         |

# Deployment Architecture

C:\Users\hk645\Downloads\deploymentimg.jpeg


# Create Your First Deployments

- Step 1: Create a YAML file

```bash
mkdir Day-09 ( create new folder )
cd Day-09
touch deployment.yml
 ```

- Step 2: Write Deployment configuration

--> Open Deployment.yml and Add this yaml Configuration

```bash
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

# 5. Understand Deployment YAML File

Let's understand every important field.

| Field                  | Explanation                                               |
|------------------------|-----------------------------------------------------------|
| `apiVersion: apps/v1`  | API version used for Deployment.                          |
| `kind: Deployment`     | Defines the Kubernetes resource type.                     |
| `metadata`             | Contains Deployment information.                           |
| `name`                 | Name of the Deployment.                                   |
| `spec`                 | Defines the desired configuration.                        |
| `replicas: 3`          | Requests 3 Pods.                                          |
| `selector`             | Identifies which Pods belong to this Deployment.          |
| `matchLabels`          | Matches Pods using labels.                                |
| `template`             | Defines the Pod configuration.                            |
| `containers`           | Defines containers inside the Pod.                        |
| `image`                | Specifies the container image.                            |
| `containerPort`        | Documents the port exposed by the container.              |

- Run this Command after create this yaml file

```bash
kubectl apply -f deployment.yaml
 ```

- Expected Output 

```bash
deployment.apps/nginx-deployment created
 ```

- Check your deployments

```bash
kubectl get deployments
 ```

- Expected Output 

```bash
NAME               READY   UP-TO-DATE   AVAILABLE
nginx-deployment   3/3     3            3
 ```

- Check Pods Also 

```bash
kubectl get pods
 ```


- Expected Output

```bash
NAME                                READY   STATUS
nginx-deployment-xxxxx-abc12        1/1     Running
nginx-deployment-xxxxx-def34        1/1     Running
nginx-deployment-xxxxx-ghi56        1/1     Running
```

# Important Deplpoyment Command

- 1. List all Deployments

```bash
kubectl get deployments
```

- 2. Get detailed Deployment information

```bash
kubectl describe deployment nginx-deployment
 ```

- 3. List all Pods

```bash
kubectl get pods
```

- 4. Get Deployment YAML

```bash
kubectl get deployment nginx-deployment -o yaml
 ```

- 5. Get Deployment in wide format

```bash
kubectl get deployments -o wide
 ```

- 6. Delete Deployment

```bash
kubectl delete deployment nginx-deployment
 ```


# How to Scale a Deployments 

Scaling means increasing or decreasing the number of application Pods.

- Command 

```bash
kubectl scale deployment nginx-deployment --replicas=5
 ```

- Check the deployment

```bash
kubectl get deployments
 ```

Now Scale the deployment from 3 to 5 replicas 


# Self Healing

Self-healing means Kubernetes automatically tries to maintain the desired number of Pods.

Important: Self-healing is provided through the ReplicaSet that the Deployment manages.

- Now delete one Pod manually:

```bash
kubectl delete pod <pod-name>
 ```

- Check Pods again:

```bash
kubectl get pods
 ```


# Rolling Updates in Deployments 

A Rolling Update means updating an application gradually without stopping all existing Pods at the same time.

- Example 

Your current application is running:  nginx:1.26

Now you want to update it to: nginx:1.27


- Run this Command 

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.27
 ```

- Check the rollout status:

```bash
kubectl rollout status deployment/nginx-deployment
 ```

- kubectl rollout history deployment/nginx-deployment

```bash
kubectl rollout history deployment/nginx-deployment
 ```


- Check the Deployment:

```bash
kubectl get deployments
 ```



# Rollback in Deployment 

Rollback means returning to a previous version of your application.

example Suppose you updated your application, but the new version has a problem.


- You can undo the latest rollout

```bash
kubectl rollout undo deployment/nginx-deployment
```

- Check the rollout status:

```bash
kubectl rollout status deployment/nginx-deployment
 ```

- Check history:

```bash
kubectl rollout history deployment/nginx-deployment
```

- To roll back to a particular revision:

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```


# Deployment with Namespace

- First, create a namespace:

```bash
kubectl create namespace dev
 ```

- Create a Deployment inside that namespace:

```bash
kubectl create deployment nginx-app \
  --image=nginx:latest \
  --replicas=3 \
  -n dev
 ```


- Check the deployments

```bash
kubectl get deployments -n dev
 ```

- Checks pods

```bash
kubectl get pods -n dev
 ```

- List Deployments from all namespaces:

```bash
kubectl get deployments -A
```



# Deployment vs ReplicaSet vs Pod

| Feature         | Deployment             | ReplicaSet          | Pod                 |
|-----------------|------------------------|---------------------|---------------------|
| Purpose         | Manages application releases | Maintains Pod replicas | Runs containers |
| Scaling         | Yes                    | Yes                 | No                  |
| Self-Healing    | Through ReplicaSet     | Yes                 | No                  |
| Rolling Updates | Yes                    | No                  | No                  |
| Rollback        | Yes                    | No                  | No                  |
| Manages         | ReplicaSets             | Pods                | Containers          |









