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

## Q7. What are Labels, Selectors and Annotations?

**Answer:**

**Labels** are key-value pairs used to identify and organize Kubernetes objects. For example, `app=web` or `env=prod`.

**Selectors** are used to find objects based on their labels. For example, a Service uses selectors to find its Pods, and a Deployment uses them to manage its ReplicaSets.

**Annotations** are also key-value pairs, but they store additional information about an object, such as build numbers or tool configurations. Unlike labels, annotations cannot be used for selecting objects.

## Q8. What is the declarative vs imperative approach?

**Answer:**

There are two ways to manage resources in Kubernetes:

**1. Imperative Approach:**
- We directly give commands to Kubernetes to create or manage resources.
- Examples: `kubectl run`, `kubectl scale`.

**2. Declarative Approach:**
- We define the desired configuration in a YAML file and apply it using `kubectl apply`.
- Kubernetes automatically makes the changes to match the defined configuration.

**Declarative approach is preferred** because YAML files can be stored in Git, making configuration management repeatable and supporting GitOps practices.

## Q9. What is the desired state vs current state (Reconciliation Loop)?

**Answer:**

**Desired State** means what we want our Kubernetes cluster to look like.

**Current State** means what is actually running in the cluster.

For example, if we define `replicas: 3`, Kubernetes should run 3 Pods.

If only 2 Pods are running, the Kubernetes controller automatically creates one more Pod to match the desired state.

This continuous process of comparing the desired state with the current state and fixing differences is called the **Reconciliation Loop**.

## Q10. What are the main parts of a Kubernetes YAML file?

**Answer:**

A Kubernetes YAML file mainly contains four top-level fields:

1. **apiVersion:** Defines which API version is used for the Kubernetes object.
2. **kind:** Defines the type of object, such as Deployment, Pod or Service.
3. **metadata:** Contains information about the object, such as its name, namespace and labels.
4. **spec:** Defines the desired state or configuration of the object.

**Example:**

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: web
    spec:
      replicas: 3

Here:
- `apiVersion` defines the API version.
- `kind` specifies that we are creating a Deployment.
- `metadata` defines the name of the Deployment.
- `spec` defines that we want 3 replicas.

## Q11. What is a CNI Plugin?

**Answer:**

CNI stands for **Container Network Interface**.

A CNI plugin is responsible for providing network connectivity to Kubernetes Pods.

It assigns IP addresses to Pods and allows Pods running on different worker nodes to communicate with each other.

**Examples of CNI plugins:**
- Calico
- Flannel
- Cilium
- AWS VPC CNI

**Important:** In the Kubernetes network model, every Pod gets its own IP address and can communicate with other Pods across nodes without NAT.

## Q12. What is a Kubernetes Distribution / Managed Service? Name some.

**Answer:**

A Kubernetes distribution is a packaged version of Kubernetes that makes it easier to install, manage and run Kubernetes clusters.

Some Kubernetes distributions and managed services are:

**1. Managed Kubernetes Services:**
- **EKS:** Amazon Elastic Kubernetes Service (AWS).
- **AKS:** Azure Kubernetes Service (Microsoft Azure).
- **GKE:** Google Kubernetes Engine (Google Cloud).

**2. Local / Learning Kubernetes:**
- Minikube
- Kind
- K3s
- Docker Desktop

**3. Self-Managed Kubernetes:**
- kubeadm

**4. Enterprise Kubernetes Distribution:**
- OpenShift (Red Hat).
