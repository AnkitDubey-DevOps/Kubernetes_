# Kubernetes Interview Questions and Answers

## Q1. What is Kubernetes (K8s) and why do we need it?

**Answer:**

Kubernetes is an open-source container orchestration platform. It helps us manage and run containers across multiple machines automatically.

**Why do we need Kubernetes?**

- **Self-healing:** If a container crashes, Kubernetes automatically restarts it. If a node fails, it moves the Pods to another available node.
- **Scaling:** We can increase or decrease the number of application replicas manually or automatically.
- **Rolling Updates and Rollbacks:** We can update applications without downtime and roll back if something goes wrong.
- **Service Discovery and Load Balancing:** It helps containers communicate with each other and distributes traffic between them.
- **Declarative Management:** We define what we want, such as 3 replicas of an application, and Kubernetes automatically maintains that desired state.

## Q2. What is the difference between Docker and Kubernetes?

**Answer:**

Docker is used to build and run containers, while Kubernetes is used to manage and orchestrate containers across multiple machines.

- **Docker:** Builds container images and runs containers.
- **Kubernetes:** Manages containers, decides where they should run, keeps them healthy and handles scaling.

Kubernetes uses container runtimes like **containerd** or **CRI-O** to run containers. Docker is no longer required as a container runtime in Kubernetes.

## Q3. Explain Kubernetes Architecture.

**Answer:**

Kubernetes architecture mainly consists of two parts:

1. **Control Plane:** It manages and controls the entire Kubernetes cluster.
2. **Worker Nodes:** They run the actual application containers inside Pods.

**Main components of Kubernetes architecture:**

**1. kube-apiserver:**
- It acts as the entry point of the Kubernetes cluster.
- All kubectl commands and other components communicate through the API server.
- It validates requests and communicates with etcd to store cluster data.

**2. etcd:**
- It is a key-value database that stores the entire cluster's state and configuration.
- Only the API server directly communicates with etcd.
- Regular backups are important.

**3. kube-scheduler:**
- It decides which worker node is best for running a new Pod.
- It considers available CPU, memory and other scheduling rules.

**4. kube-controller-manager:**
- It manages different controllers in Kubernetes.
- It continuously checks the actual state against the desired state and makes corrections when needed.

**5. cloud-controller-manager:**
- It connects Kubernetes with cloud providers like AWS, Azure and GCP.
- It manages cloud resources like load balancers, disks and nodes.

**6. kubelet:**
- It is an agent running on every worker node.
- It makes sure the assigned Pods and containers are running properly.
- It reports the node and Pod status to the API server.

**7. kube-proxy:**
- It runs on worker nodes and manages network rules.
- It helps Kubernetes Services send traffic to the correct Pods.

**8. Container Runtime:**
- It is responsible for actually running containers.
- Examples: containerd and CRI-O.

## Q4. What happens when you run `kubectl apply -f deployment.yaml`?

**Answer:**

When we run this command, Kubernetes follows these steps:

1. **kubectl sends the YAML file** to the API server.
2. **API Server validates the request** by checking authentication, authorization and admission rules.
3. **API Server stores the Deployment information** in etcd.
4. **Deployment Controller creates a ReplicaSet**, and the ReplicaSet Controller creates the required Pods.
5. **Scheduler assigns Pods to worker nodes** based on available resources and scheduling rules.
6. **Kubelet starts the Pods** on the assigned nodes. It pulls the container image and starts containers using the container runtime.
7. **Kubelet reports the Pod status** back to the API server, while networking is configured through the CNI plugin and Service networking components.

**In simple words:** When we apply a Deployment YAML file, Kubernetes creates the required Pods, assigns them to worker nodes and makes sure the application reaches the desired state.

## Q5. What is a Node? What is the difference between Master Node and Worker Node?

**Answer:**

A Node is a physical or virtual machine where Kubernetes Pods run.

There are two main types of nodes:

**1. Master Node (Control Plane):**
- It manages and controls the Kubernetes cluster.
- It runs components like API Server, Scheduler, Controller Manager and etcd.

**2. Worker Node:**
- It runs the actual application Pods and containers.
- It contains components like kubelet, kube-proxy and a container runtime.

**Note:** In managed Kubernetes services like AWS EKS, Azure AKS and Google GKE, the cloud provider manages the Control Plane for us.

## Q6. What is a Namespace and why do we use it?

**Answer:**

A Namespace is a way to logically divide a Kubernetes cluster into separate environments or groups.

It helps us separate applications, teams and environments like Dev, Test and Production within the same cluster.

**Why do we use Namespaces?**

- **Resource Separation:** We can separate resources for different teams or environments.
- **Unique Names:** Resource names only need to be unique within their own Namespace.
- **ResourceQuotas:** We can limit how much CPU and memory a Namespace can use.
- **LimitRanges:** We can define default and maximum CPU and memory limits for containers.
- **RBAC:** We can control which users have access to resources in a Namespace.

**Default Namespaces in Kubernetes:**

- `default` – Used when no Namespace is specified.
- `kube-system` – Contains Kubernetes system components.
- `kube-public` – Used for publicly accessible cluster information.
- `kube-node-lease` – Stores node heartbeat information.

**Important:** Not all Kubernetes resources belong to a Namespace. For example, Nodes and PersistentVolumes are cluster-level resources.
