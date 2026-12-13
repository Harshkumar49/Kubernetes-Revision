# Kubernetes Namespaces

## 1. What is a Kubernetes Namespace?

A Namespace in Kubernetes is a way to organize and separate resources inside a single Kubernetes cluster.

It allows you to divide a cluster into multiple logical environments so that different applications, teams, or projects can work independently.

For example, suppose a company has one Kubernetes cluster and runs multiple applications:

- Development Environment
- Testing Environment
- Production Environment

Instead of managing all resources together, we can create separate Namespaces for each environment.

**In simple words:** A Namespace is like a separate room inside one building. Each room can contain different resources, but all rooms are part of the same building.

## 2. Why Do We Use Namespaces?

Namespaces help us organize and manage Kubernetes resources.

Main benefits:

1. **Resource Organization:** Organize resources according to projects, applications, or teams.
2. **Environment Separation:** Separate Development, Testing, and Production environments.
3. **Resource Management:** Apply resource limits to control CPU and memory usage.
4. **Access Control:** Use RBAC to control which users can access resources in a Namespace.
5. **Resource Naming:** The same resource name can exist in different Namespaces.
6. **Team Management:** Multiple teams can work within the same Kubernetes cluster.

## 3. Default Kubernetes Namespaces

When you create a Kubernetes cluster, Kubernetes automatically creates some default Namespaces.

Check them using:

```bash
kubectl get namespaces
```

Or:

```bash
kubectl get ns
```

The main default Namespaces are:

| Namespace | Description |
|---|---|
| default | Namespace used when no Namespace is specified. |
| kube-system | Contains system components required by Kubernetes. |
| kube-public | A Namespace that is publicly readable by default, subject to authorization configuration. |
| kube-node-lease | Contains Lease objects used for node heartbeat information. |

**Important:** If you don't specify a Namespace while creating a resource, Kubernetes generally creates it in the `default` Namespace.

## 4. Create a Namespace

There are two ways to create a Namespace.

### Method 1: Using kubectl command

```bash
kubectl create namespace dev
```

Check the Namespace:

```bash
kubectl get namespaces
```

### Method 2: Using YAML file

Create a file named `namespace.yml`.

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: dev
```

Apply the YAML file:

```bash
kubectl apply -f namespace.yml
```

Verify:

```bash
kubectl get ns
```

## 5. Create Pods Inside a Namespace

After creating a Namespace, we can create Pods inside it.

Create a file named `pod.yml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod
  namespace: dev

spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      ports:
        - containerPort: 80
```

Apply the configuration:

```bash
kubectl apply -f pod.yml
```

Check Pods inside the dev Namespace:

```bash
kubectl get pods -n dev
```

**Explanation:**

- `metadata.name`: Defines the Pod name.
- `metadata.namespace`: Specifies which Namespace will contain the Pod.
- `containers`: Defines the container running inside the Pod.
- `image`: Specifies the Docker image.

## 6. Manage Resources Inside Namespaces

Kubernetes provides different commands to manage resources in specific Namespaces.

### Get Pods

```bash
kubectl get pods -n dev
```

### Get Deployments

```bash
kubectl get deployments -n dev
```

### Get Services

```bash
kubectl get services -n dev
```

### Get All Resources

```bash
kubectl get all -n dev
```

### Describe a Pod

```bash
kubectl describe pod nginx-pod -n dev
```

### Get Pods From All Namespaces

```bash
kubectl get pods --all-namespaces
```

Or:

```bash
kubectl get pods -A
```

### Get All Namespaces

```bash
kubectl get ns
```

## 7. Create Multiple Namespaces

You can create multiple Namespaces for different environments.

```bash
kubectl create namespace dev

kubectl create namespace testing

kubectl create namespace production
```

Check all Namespaces:

```bash
kubectl get ns
```

Example:

| Namespace | Purpose |
|---|---|
| dev | Development environment |
| testing | Testing environment |
| production | Production environment |

Each environment can have its own Pods, Deployments, and Services.

## 8. Namespace-Specific Resource Names

You can create resources with the same name in different Namespaces.

For example:

```bash
kubectl create namespace dev

kubectl create namespace testing
```

Create an Nginx Pod in the dev Namespace:

```bash
kubectl run nginx --image=nginx -n dev
```

Create another Nginx Pod in the testing Namespace:

```bash
kubectl run nginx --image=nginx -n testing
```

Both Pods can have the same name because they belong to different Namespaces.

Check them:

```bash
kubectl get pods -n dev

kubectl get pods -n testing
```

## 9. Set a Default Namespace for kubectl

Normally, we specify the Namespace every time using `-n`.

For example:

```bash
kubectl get pods -n dev
```

But we can set a default Namespace for our current Kubernetes context.

```bash
kubectl config set-context --current --namespace=dev
```

Now you can run:

```bash
kubectl get pods
```

Kubernetes will use the `dev` Namespace by default.

Check the current context:

```bash
kubectl config view --minify | grep namespace
```

To switch back to the default Namespace:

```bash
kubectl config set-context --current --namespace=default
```

**Note:** This changes the default Namespace for your current kubectl context, not the Namespace of the cluster itself.

## 10. Delete a Namespace

To delete a Namespace:

```bash
kubectl delete namespace dev
```

Verify:

```bash
kubectl get namespaces
```

**Important:** Deleting a Namespace also deletes the namespaced resources inside it, such as Pods, Deployments, and Services. Be careful when deleting a Namespace.

## 11. Important Namespace Commands

| Command | Description |
|---|---|
| `kubectl get ns` | List all Namespaces |
| `kubectl create ns dev` | Create a Namespace |
| `kubectl describe ns dev` | Describe a Namespace |
| `kubectl delete ns dev` | Delete a Namespace |
| `kubectl get pods -n dev` | Get Pods in a Namespace |
| `kubectl get all -n dev` | Get supported resources in a Namespace |
| `kubectl get pods -A` | Get Pods from all Namespaces |
| `kubectl apply -f namespace.yml` | Create or update a Namespace using YAML |
| `kubectl config set-context --current --namespace=dev` | Set the default Namespace |

## 12. Important Things to Remember

1. Namespaces are used to logically separate resources within a Kubernetes cluster.
2. Every Kubernetes cluster has default Namespaces.
3. Pods, Deployments, and Services are Namespace-scoped resources.
4. Nodes and PersistentVolumes are cluster-scoped resources.
5. The same resource name can exist in different Namespaces.
6. Namespaces do not provide complete network isolation by themselves.
7. NetworkPolicies can be used to control communication between Pods, depending on CNI support.
8. RBAC can be used to manage user permissions within Namespaces.
9. Deleting a Namespace deletes its namespaced resources.
10. Namespaces cannot be nested inside other Namespaces.

## 13. Practical Hands-on Lab

Let's perform a small practical exercise.

**Step 1: Create a Namespace**

```bash
kubectl create namespace my-app
```

**Step 2: Create an Nginx Pod**

```bash
kubectl run nginx-pod --image=nginx -n my-app
```

**Step 3: Check the Pod**

```bash
kubectl get pods -n my-app
```

**Step 4: Describe the Pod**

```bash
kubectl describe pod nginx-pod -n my-app
```

**Step 5: Check all Namespaces**

```bash
kubectl get ns
```

**Step 6: Check Pods across all Namespaces**

```bash
kubectl get pods -A
```

**Step 7: Delete the Namespace**

```bash
kubectl delete namespace my-app
```

**Step 8: Verify deletion**

```bash
kubectl get ns
```

Congratulations! You have successfully created, managed, and deleted a Kubernetes Namespace.

## 14. Interview Questions

**Q1. What is a Namespace in Kubernetes?**

A Namespace is a logical way to organize and separate resources inside a Kubernetes cluster.

**Q2. Why do we use Namespaces?**

We use Namespaces to organize resources, separate environments, manage teams, and apply access and resource controls.

**Q3. What are the default Namespaces in Kubernetes?**

The main default Namespaces are `default`, `kube-system`, `kube-public`, and `kube-node-lease`.

**Q4. Can two Pods have the same name in different Namespaces?**

Yes. Two Pods can have the same name if they belong to different Namespaces.

**Q5. How do you get Pods from all Namespaces?**

```bash
kubectl get pods -A
```

**Q6. How do you create a Namespace?**

```bash
kubectl create namespace dev
```

**Q7. Does deleting a Namespace delete its resources?**

Yes. Deleting a Namespace also deletes the namespaced resources inside it.

**Q8. Are Nodes created inside Namespaces?**

No. Nodes are cluster-scoped resources and do not belong to any Namespace.

**Q9. Do Namespaces provide network isolation?**

No. Namespaces alone do not provide network isolation. NetworkPolicies can be used for network traffic control.

**Q10. What is the difference between a Namespace and a Cluster?**

A Cluster is the complete Kubernetes environment, whereas a Namespace is a logical separation of resources inside that cluster.

---

## Conclusion

Kubernetes Namespaces help organize and manage multiple applications, teams, and environments inside a single Kubernetes cluster.

They make resource management easier and provide a foundation for access control and resource management.

**Practice all the commands yourself to understand how Namespaces work in real-world Kubernetes environments.**
