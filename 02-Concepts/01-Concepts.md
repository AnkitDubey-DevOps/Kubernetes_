## Q13. What is a Pod?

**Answer:**

A Pod is the **smallest deployable unit in Kubernetes**. It is a wrapper around one or more containers.

- Containers inside a Pod share the same IP address and network namespace, so they can communicate using `localhost`.
- They can also share storage volumes.
- Usually, one Pod contains one container.
- Multiple containers are used when they need to work closely together, such as a Sidecar or Init Container.
- **Pods are ephemeral**, which means they can be deleted or replaced at any time. When a Pod is replaced, it gets a new IP address.

**Important:** We should never depend directly on a Pod IP because it can change.

## Q14. What is the Pod Lifecycle / Pod Phases?

**Answer:**

Pod lifecycle phases describe the current state of a Pod in Kubernetes.

There are five main Pod phases:

1. **Pending:** The Pod is accepted by Kubernetes but is waiting for scheduling or downloading the container image.
2. **Running:** The Pod is assigned to a node and its containers are running.
3. **Succeeded:** All containers inside the Pod have completed successfully.
4. **Failed:** All containers have stopped, and at least one container has failed.
5. **Unknown:** Kubernetes cannot determine the Pod's status because the node is not reachable.

**Container States:**

- **Waiting:** The container is waiting to start.
- **Running:** The container is running.
- **Terminated:** The container has finished or stopped.

## Q15. What are Init Containers?

**Answer:**

Init Containers are special containers that run before the main application containers inside a Pod.

- They run one after another.
- Each Init Container must complete successfully before the next one starts.
- The main application containers start only after all Init Containers finish successfully.

**Use Cases:**
- Waiting for a database to become available.
- Downloading configuration files.
- Setting up file permissions.

## Q16. What is a Sidecar Container?

**Answer:**

A Sidecar Container is a helper container that runs alongside the main application container inside the same Pod.

It helps the main application perform additional tasks without changing the main application code.

**Use Cases:**
- **Log Shipping:** Collecting and sending application logs.
- **Proxy:** Managing network traffic using tools like Istio/Envoy.
- **Config Reloading:** Automatically reloading configuration changes.

## Q17. What is a ReplicaSet?

**Answer:**

A ReplicaSet is a Kubernetes resource that makes sure a specified number of identical Pods are always running.

For example, if we define 3 replicas, Kubernetes maintains 3 Pods.

- If a Pod gets deleted or crashes, the ReplicaSet automatically creates a new Pod.
- It continuously maintains the desired number of Pods.

**Important:** We rarely create ReplicaSets directly because Deployments manage ReplicaSets automatically.

## Q18. What is a Deployment? Why use it instead of a bare Pod?

**Answer:**

A Deployment is a Kubernetes resource used to manage application Pods through ReplicaSets.

It provides several benefits:

- **Scaling:** We can increase or decrease the number of Pod replicas.
- **Rolling Updates:** We can update applications gradually without downtime.
- **Rollbacks:** We can return to a previous version if something goes wrong.
- **Self-healing:** It maintains the required number of Pods through ReplicaSets.

**Why use Deployment instead of a bare Pod?**

A bare Pod is not automatically recreated if it gets deleted or its node fails. A Deployment manages Pods through ReplicaSets and maintains the desired number of replicas.

**Useful Deployment Commands:**

- Create a Deployment:
  `kubectl create deployment web --image=nginx --replicas=3`

- Scale a Deployment:
  `kubectl scale deployment web --replicas=5`

- Update the container image:
  `kubectl set image deployment/web nginx=nginx:1.27`

- Check rollout status:
  `kubectl rollout status deployment/web`

- Rollback a Deployment:
  `kubectl rollout undo deployment/web`

## Q19. Explain Rolling Update Strategy and its Parameters.

**Answer:**

Rolling Update is a Deployment strategy in Kubernetes that updates Pods gradually instead of replacing all Pods at once.

It helps keep the application available during updates and avoids downtime in normal circumstances.

There are two important parameters:

**1. maxUnavailable:**
- Defines how many existing Pods can be unavailable during the update.

**2. maxSurge:**
- Defines how many extra Pods can be created above the desired replica count during the update.

**Default values:** Both `maxUnavailable` and `maxSurge` are 25%.

**Another Update Strategy – Recreate:**

- In this strategy, Kubernetes first deletes all old Pods and then creates new Pods.
- This can cause application downtime.

## Q20. How do you roll back a Deployment?

**Answer:**

Rollback means going back to a previous version of an application if the latest update causes any issues.

Kubernetes provides rollout commands to manage Deployment history and rollbacks.

**Useful Commands:**

- **Check rollout history:**
  `kubectl rollout history deployment/web`

- **Undo the latest deployment:**
  `kubectl rollout undo deployment/web`

- **Rollback to a specific revision:**
  `kubectl rollout undo deployment/web --to-revision=2`

Kubernetes keeps previous ReplicaSets, which makes rollback possible.

**Important:** The default `revisionHistoryLimit` is 10, which means Kubernetes keeps up to 10 old ReplicaSet revisions for rollback.

## Q21. What is a StatefulSet and how is it different from a Deployment?

**Answer:**

A StatefulSet is a Kubernetes resource used to manage stateful applications like databases and Kafka.

It provides:

- **Stable Identity:** Each Pod gets a fixed name, such as `db-0`, `db-1`.
- **Stable Storage:** Each Pod gets its own PersistentVolumeClaim (PVC).
- **Ordered Deployment:** Pods are created and deleted in a specific order.

A StatefulSet generally uses a **Headless Service** to provide stable network identities to Pods.

**Difference between StatefulSet and Deployment:**

- **Deployment:** Used for stateless applications. Pods are interchangeable and usually get randomly generated names.
- **StatefulSet:** Used for stateful applications. Pods have stable identities, their own storage and ordered management.

## Q22. What is a DaemonSet? Give use cases.

**Answer:**

A DaemonSet is a Kubernetes resource that ensures one Pod runs on every node or on selected nodes in the cluster.

- When a new node joins the cluster, Kubernetes automatically creates a Pod on that node.
- It is mainly used for running node-level services and agents.

**Use Cases:**
- **Log Collection:** Fluentd.
- **Monitoring:** Node Exporter.
- **Networking:** CNI plugins.
- **Network Management:** kube-proxy.

## Q23. What is a Job and a CronJob?

**Answer:**

**1. Job:**

A Job is a Kubernetes resource that runs a Pod until a particular task is completed successfully.

- It is mainly used for one-time or batch tasks.
- If a task fails, Kubernetes can retry it based on the configured retry limit.

**Examples:**
- Database migrations.
- Data processing tasks.
- Backup tasks.

**2. CronJob:**

A CronJob is used to run Jobs automatically on a specific schedule.

It follows cron syntax to define when a task should run.

**Example:**

`0 2 * * *`

This means the Job runs every day at 2 AM.

**Important Job and CronJob Settings:**

- **backoffLimit:** Defines how many times a failed Job can be retried.
- **concurrencyPolicy:** Defines whether multiple Jobs can run at the same time.
- **successfulJobsHistoryLimit:** Defines how many successful Job records Kubernetes keeps.

## Q24. Deployment vs StatefulSet vs DaemonSet – Quick Comparison?

**Answer:**

These three Kubernetes resources are used for different application requirements.

**1. Deployment:**
- Used for stateless applications.
- Manages multiple identical and interchangeable Pods.
- Example: Web applications.

**2. StatefulSet:**
- Used for stateful applications like databases.
- Provides stable Pod identity, individual storage and ordered deployment.

**3. DaemonSet:**
- Runs one Pod on every node or selected nodes.
- Used for node-level services like log collection and monitoring agents.

**4. Job / CronJob:**
- **Job:** Runs a task until it completes successfully.
- **CronJob:** Runs tasks automatically on a scheduled basis.

## Q25. What is the difference between a ReplicationController and ReplicaSet?

**Answer:**

Both ReplicationController and ReplicaSet are Kubernetes resources used to maintain the desired number of Pod replicas.

The main difference is their selector support.

**1. ReplicationController:**
- It is the older Kubernetes resource.
- It supports only equality-based selectors.

**2. ReplicaSet:**
- It is the newer replacement for ReplicationController.
- It supports both equality-based and set-based selectors, such as `In` and `NotIn`.

**Important:** In modern Kubernetes, we generally use Deployments because they manage ReplicaSets and provide additional features like rolling updates and rollbacks.
