# Spark on Kubernetes

## 1. Overview

Apache Spark can run directly on a Kubernetes cluster. Kubernetes schedules the pods that run Spark applications, while Spark coordinates the work inside those pods. This lets you package Spark applications as containers and run them using the same infrastructure as other Kubernetes workloads.

---

## 2. Architecture Overview

### 2.1 Design

Spark uses a driver and executors. On Kubernetes, these components run in pods, and the Kubernetes scheduler places those pods on cluster nodes. Kubernetes manages the lifecycle of the pods, while Spark manages the execution of application tasks.

### 2.2 Cluster-Mode Architecture

The Spark architecture diagram shows how the submission client, driver, executors, and Kubernetes API interact.

![Spark on Kubernetes cluster-mode architecture](./k8s-cluster-mode.png)

**Figure 2-1. Spark on Kubernetes in cluster mode.**

### 2.3 Component Responsibilities

#### 2.3.1 Spark Submit Client

The `spark-submit` client is the entry point for an application. It processes the supplied settings, builds the submission specification, and sends it to the Kubernetes API server. It also monitors application status and can report progress, logs, and results.

#### 2.3.2 Kubernetes API Server

The API server is the central entry point for resource operations. It authenticates and authorizes requests, exposes cluster state and resource availability, and handles requests to create, update, or delete pods.

#### 2.3.3 Driver Pod

The driver loads the application and resolves its dependencies. It divides jobs into parallel tasks, schedules them, tracks their progress, and handles failures. It requests and releases executor resources as needed and aggregates results for final output.

#### 2.3.4 Executor Pods

Executors run as individual pods. The driver creates and removes them directly through the Kubernetes API, giving Spark control of each executor’s lifecycle. With dynamic allocation enabled, Spark can adjust the executor count as the workload changes.

Executors run tasks, cache intermediate data, and send heartbeats and progress updates to the driver. Each pod has its own CPU and memory allocation. Executors can process tasks concurrently, use data locality where possible to reduce network transfers, and manage memory pressure. Direct pod management lets the driver add or remove executors without waiting for a Deployment or StatefulSet to adjust its replica count.

### 2.4 Benefits

- **Kubernetes integration.** Containerized deployment fits standard Kubernetes and DevOps workflows.
- **Resource efficiency and scaling.** Dynamic allocation adjusts application resources as workload demand changes.
- **Isolation.** Pod-level resource controls help limit interference between applications.
- **Observability.** Kubernetes logging and monitoring tools can be used to inspect Spark workloads.

### 2.5 Comparison with Spark Standalone

| Feature | Spark on Kubernetes | Spark Standalone |
|---|---|---|
| Resource management | Pod allocation through Kubernetes, with dynamic executor allocation available | Spark workers allocate resources within the configured cluster |
| Deployment | Containerized application components | Spark processes on physical or virtual machines |
| Scheduling | Kubernetes scheduler or a configured alternative handles pod placement | Spark’s standalone cluster manager handles placement on workers |
| Isolation | Pod and container resource controls | Process-level isolation |
| Scaling | Cluster infrastructure and executor allocations can scale independently | Capacity depends on the available Spark workers |
| Operations | Uses Kubernetes tooling and APIs | Uses Spark’s own cluster-management tools |
| Shuffle data | Shuffle tracking can support dynamic allocation | An external shuffle service can preserve shuffle files after executor removal |

**Scheduling.** Use `spark.kubernetes.executor.scheduler.name` to select a scheduler for executor pods, such as Volcano or Kube-batch. Use `spark.kubernetes.driver.podTemplateFile` to customize the driver pod. Spark’s FIFO and FAIR policies concern Spark job scheduling and operate at a different level from Kubernetes pod placement.

**Shuffle data.** With `spark.dynamicAllocation.shuffleTracking.enabled=true`, Spark can keep executors alive while they hold shuffle data needed by active jobs. Those executors still serve shuffle data to peers, which can delay resource reclamation. In standalone deployments that use an external shuffle service, that service can serve shuffle files after executors are removed.

---

## 3. Submitting a Spark Application

![Spark application submission on Kubernetes](spark_on_kubernetes.png)

1. The user submits the application with `/bin/spark-submit`.
2. SparkSubmit uses the Fabric8 Kubernetes client to request a driver pod from the API server.
3. The driver starts, initializes its Spark context, and requests executor pods.
4. Executors register with the driver and run tasks. The driver monitors progress and resource use, then collects results.
5. When the application finishes, executor pods are cleaned up. The completed driver pod remains available for status and log inspection until it is removed.

### 3.1 Prepare Container Images

Build the Spark image and, if needed, the PySpark image before pushing to the registry.

```bash
# Build the base image
$ ./bin/docker-image-tool.sh -r <registry> -t <tag> build

# Build the PySpark image
$ ./bin/docker-image-tool.sh -r <registry> -t <tag> -p kubernetes/dockerfiles/spark/bindings/python/Dockerfile build

# Push the image to the registry
$ ./bin/docker-image-tool.sh -r <registry> -t <tag> push
```

### 3.2 Submit the Application

Use `spark-submit` to launch the example application in cluster mode.

```bash
$ ./bin/spark-submit \
    --master k8s://https://<api-server>:6443 \
    --deploy-mode cluster \
    --name spark-pi \
    --class org.apache.spark.examples.SparkPi \
    --conf spark.executor.instances=3 \
    --conf spark.executor.memory=2g \
    --conf spark.executor.cores=1 \
    --conf spark.driver.memory=1g \
    --conf spark.kubernetes.container.image=<spark-image> \
    --conf spark.kubernetes.namespace=spark-apps \
    --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
    --conf spark.kubernetes.driver.pod.name=spark-pi-driver \
    local:///opt/spark/examples/jars/spark-examples.jar
```

### 3.3 Execution Sequence

1. SparkSubmit validates the arguments and cluster access.
2. Kubernetes creates the driver pod.
3. The driver starts the application and initializes `SparkContext`.
4. The driver requests executor pods.
5. Executors connect to the driver and run tasks.
6. The driver tracks progress and resource use.
7. The driver aggregates and returns results.
8. Spark cleans up executor pods when the application finishes.

---

## 4. Monitoring Applications and Reading Logs

### 4.1 Read or Stream Logs

Use the Kubernetes API or `kubectl`. The following command follows live driver logs.

```bash
kubectl -n=<namespace> logs -f <driver-pod-name>
```

If installed, the [Kubernetes Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/) provides another way to view logs. Production clusters can also collect pod logs centrally using an EFK or ELK stack, similar to accessing aggregated application logs through the YARN ResourceManager interface.

### 4.2 Open the Driver UI

Use [kubectl port-forward](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/#forward-a-local-port-to-a-port-on-the-pod) to expose the driver’s web UI locally.

```bash
kubectl port-forward <driver-pod-name> 4040:4040
```

Open `http://localhost:4040` while the forwarding command is running.

### 4.3 Troubleshoot a Failed Application

Inspect the driver pod to see scheduling decisions and events.

```bash
kubectl describe pod <spark-driver-pod>
```

If the pod starts and then fails, read its logs.

```bash
kubectl logs <spark-driver-pod>
```

Use the same commands to inspect failed executor pods. The driver pod represents the application in Kubernetes. Deleting it initiates cleanup of dependent executor pods and associated resources.

---

## 5. Areas for Future Development

This section records development directions discussed in the source material.

### 5.1 External Shuffle Service

The integration described here uses shuffle tracking (`spark.dynamicAllocation.shuffleTracking.enabled`) for dynamic allocation. The source discusses a dedicated shuffle service, potentially deployed through a DaemonSet or dedicated pods, as a possible way to manage shuffle data independently of executors.

### 5.2 Job Queues and Resource Management

The baseline setup uses the native Kubernetes scheduler for pod placement. More advanced queueing and resource allocation can build on batch schedulers such as Volcano and Kube-batch.

### 5.3 Other Areas for Improvement

- Reduce pod startup latency and improve resource allocation.
- Improve integration with Prometheus and Grafana.
- Strengthen authentication and access controls.
- Improve persistent storage and shuffle-data management.

---

## 6. Spark Operator

### 6.1 Overview

The Spark Operator manages the lifecycle of Spark applications on Kubernetes. Google began the project in 2017 and released it as open source in 2018. It moved to the Kubeflow community across 2018 and 2019 to support community maintenance and integration with Kubeflow’s machine learning ecosystem.

### 6.2 Key Features

- Define applications declaratively using Kubernetes custom resource definitions (CRDs).
- Automate application submission with `spark-submit`.
- Schedule recurring jobs using cron expressions.
- Customize pods through a mutating admission webhook.
- Configure application restart policies.
- Export application and executor metrics to Prometheus.

### 6.3 How It Works

The operator defines two custom resources, `SparkApplication` and `ScheduledSparkApplication`. Its controller watches these resources and reconciles the application’s observed state with its declared configuration. Webhooks support pod customization and validation. Prometheus integration exposes metrics.

### 6.4 Quick Start

#### 6.4.1 Install the Spark Operator

```bash
# Add the Helm repository
helm repo add --force-update spark-operator https://kubeflow.github.io/spark-operator

# Install the operator
helm install spark-operator spark-operator/spark-operator \
    --namespace spark-operator \
    --create-namespace \
    --wait
```

#### 6.4.2 Define the Spark Application

Save the example as `spark-pi.yaml`. The manifest uses the Spark version specified in the original example.

```yaml
apiVersion: "sparkoperator.k8s.io/v1beta2"
kind: SparkApplication
metadata:
  name: spark-pi
  namespace: default
spec:
  type: Scala
  mode: cluster
  image: "gcr.io/spark-operator/spark:v3.1.1"
  imagePullPolicy: Always
  mainClass: org.apache.spark.examples.SparkPi
  mainApplicationFile: "local:///opt/spark/examples/jars/spark-examples_2.12-3.1.1.jar"
  restartPolicy:
    type: OnFailure
    onFailureRetries: 3
    onFailureRetryInterval: 10
    onSubmissionFailureRetries: 5
    onSubmissionFailureRetryInterval: 20
  driver:
    cores: 1
    coreLimit: "1200m"
    memory: "512m"
    labels:
      version: "3.1.1"
    serviceAccount: spark
  executor:
    cores: 1
    instances: 1
    memory: "512m"
    labels:
      version: "3.1.1"
```

#### 6.4.3 Deploy and Manage the Application

```bash
# Deploy the application
kubectl apply -f spark-pi.yaml

# Check application status
kubectl get sparkapp spark-pi

# Inspect application details
kubectl describe sparkapp spark-pi

# Delete the application
kubectl delete sparkapp spark-pi
```

### 6.5 Direct Submission and the Spark Operator

| Feature | Direct submission | Spark Operator |
|---|---|---|
| Deployment | Run `spark-submit` | Apply a declarative YAML manifest |
| Lifecycle management | Inspect and manage pods directly | Let the operator reconcile and manage application state |
| Recurring jobs | Use an external scheduler | Use the built-in cron scheduler |
| Configuration | Command-line options | YAML resource specification |
| Operations | More manual coordination | Automated submission and lifecycle handling |
| Monitoring | Configure metrics separately | Prometheus integration available |

### 6.6 When to Use the Spark Operator

The operator is useful for managing production Spark applications, scheduling recurring batch jobs, applying resource controls in multitenant clusters, integrating with CI/CD pipelines, and collecting metrics for monitoring and alerts.

---

## References

1. [Apache Spark documentation](https://spark.apache.org/)
2. [Kubernetes documentation](https://kubernetes.io/docs/concepts/)
3. [Kubeflow Spark Operator GitHub](https://github.com/kubeflow/spark-operator)
4. [Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html)
5. [Running Spark on Kubernetes on Alibaba Cloud](http://fanyilun.me/2022/06/11/Spark%20on%20K8s%E5%9C%A8%E9%98%BF%E9%87%8C%E4%BA%91%E4%B8%8A%E7%9A%84%E5%AE%9E%E8%B7%B5/)
6. [Comparing Spark job scheduling on YARN and Kubernetes](http://fanyilun.me/2022/06/02/YARN%E5%92%8CK8s%E8%B0%83%E5%BA%A6Spark%E4%BD%9C%E4%B8%9A%E7%9A%84%E5%AF%B9%E6%AF%94/)

---
