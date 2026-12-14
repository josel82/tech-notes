# Kubernetes Concepts

## Container Runtime Interface 
Allows for container runtimes to work with kubernetes, as long as they adhere to the OCI (Open Container Initiative)
### OCI
- Imagespec
- runtimespec

### containerd
It is a container runtime - it is part of docker engine, but can be deployed separately and it is compatible with kubernetes CRI.

`nerdctl` is containerd command for managing containers. It pretty much works the same as the `docker` command.

### crictl
It is a command used in kubernetes for troubleshooting containers. It works with any compatible container runtime

## Conceptual Model

```
                    Deployment
                        │
          "Keep 3 Pods running"
                        │
                        ▼
                  ReplicaSet
                        │
                        ▼
        ┌───────────────────────────┐
        │           Pods            │
        │ 10.42.0.114               │
        │ 10.42.1.23                │
        │ 10.42.2.87                │
        └───────────────────────────┘
                        ▲
               selected by labels
                        │
                 ClusterIP Service
               10.43.198.56:9000
                        │
          ┌─────────────┴─────────────┐
          │                           │
     Inside Cluster             Outside Cluster
          │                           │
          ▼                           ▼
     Other Pods        NodePort / LoadBalancer / Ingress
```

A Deployment manages a ReplicaSet, which creates and maintains the desired number of Pods. Services provide a stable network endpoint for those Pods, allowing applications to communicate without needing to know Pod IP addresses.

---

# Kubernetes Resources

## Pods

A **Pod** is the smallest deployable unit in Kubernetes.
Characteristics:
- A Pod contains one or more containers.
- Containers within a Pod share:
    - Network namespace (same IP address)
    - Storage volumes
- Every Pod receives its own IP address from the cluster network.
- Pod IP addresses are routable only within the cluster.
- Pods are **ephemeral**. If a Pod fails or is deleted, Kubernetes creates a replacement rather than repairing the existing Pod.

Example:
```
Pod
├── nginx container
└── sidecar container
```

---

## Labels & Selectors

Labels are key/value pairs attached to Kubernetes resources.
Example:
```
labels:
  app: mealie
  environment: production
```

Selectors use these labels to identify resources.
Deployments use selectors to determine which Pods they manage.
Services use selectors to determine which Pods receive traffic.
```
Service
    │
selector:
app=mealie
    │
    ▼
Pods
app=mealie
```

Labels are one of the core building blocks of Kubernetes.

---

## Deployments

A **Deployment** manages identical Pods through a ReplicaSet.
Responsibilities:
- Creates and manages a ReplicaSet.
- Maintains the desired number of Pod replicas.
- Supports:
    - Scaling
    - Rolling updates
    - Rollbacks
    - Self-healing
- Uses label selectors to identify the Pods it owns.

Example:
```
Deployment
      │
      ▼
 ReplicaSet
      │
 ┌────┴────┐
 ▼         ▼
Pod       Pod
```

A Deployment defines a **Pod template**, which specifies one or more containers to run.

---

## Services

Pods are temporary and their IP addresses may change.
A **Service** provides a stable network identity that applications can always use.
A Service:
- Provides a stable virtual IP address.
- Selects Pods using label selectors.
- Routes traffic to matching Pods.
- Continues working even when Pods are recreated.

---

### ClusterIP

The default Service type.
Characteristics:
- Accessible only from within the cluster.
- Used for communication between applications.
- Exposes a virtual IP address that forwards traffic to matching Pods.

```
Application
      │
      ▼
ClusterIP Service
      │
      ▼
Matching Pods
```

---

### NodePort

A NodePort exposes a Service on every Kubernetes node.
Characteristics:
- Listens on a port (typically 30000–32767) on every node.
- Accessible using:

```
<Node IP>:<NodePort>
```

Typically used for:
- Labs
- Testing
- Small on-premises deployments

It is less common in production environments.

---

### LoadBalancer

A LoadBalancer Service requests an external load balancer.
In cloud environments, the cloud controller provisions one automatically.

```
Internet
     │
Cloud Load Balancer
     │
Service (LoadBalancer)
     │
Pods
```

On bare-metal clusters there is usually no cloud controller.
As a result:
```
EXTERNAL-IP

<pending>
```

until another solution provides the external IP.

---

### Bare-metal Load Balancers

#### MetalLB
MetalLB provides LoadBalancer functionality for bare-metal Kubernetes clusters.
It:
- Allocates IP addresses from a configured pool.
- Advertises those addresses using Layer 2 (ARP/NDP) or BGP.
- Routes external traffic to Kubernetes Services.

---

#### K3s ServiceLB

ServiceLB is built into K3s.
Unlike MetalLB, it does not allocate additional IP addresses.
Instead, it:
- Creates a Pod on one or more nodes.
- Opens a HostPort.
- Forwards incoming traffic to the Kubernetes Service.

This makes the Service reachable using the node's IP address.

---

# Ingress

> **Gateway API** is the modern successor to Ingress, but Ingress remains widely used.

A LoadBalancer typically exposes **one Service**.
An **Ingress** allows many Services to share a single external entry point by routing requests based on:
- Hostname
- URL path

Example:
```plaintext
                Internet
                     │
            LoadBalancer (1 IP)
                     │
          Ingress Controller
       ┌────────┼────────┐
       ▼        ▼        ▼
    /app1    /app2     /api
       │        │        │
 Service A Service B Service C
       │        │        │
      Pods     Pods     Pods
```

An **Ingress resource** only defines routing rules.

An **Ingress Controller** (such as Traefik or NGINX Ingress Controller) implements those rules and actually handles incoming traffic.

In production, it is common to have:
```plaintext
Internet
      │
LoadBalancer
      │
Ingress Controller
      │
Many ClusterIP Services
      │
Pods
```

This is more scalable and economical than exposing every application with its own LoadBalancer.

---

# Storage

## Ephemeral Volumes

Ephemeral volumes exist only for the lifetime of a Pod.
They are commonly used for:
- Temporary files
- Cache data
- Sharing files between containers in the same Pod
If the Pod is deleted, all data is lost.

---

### emptyDir

An `emptyDir` volume is created when the Pod starts.
Characteristics:
- Initially empty.
- Shared by all containers in the Pod.
- Deleted when the Pod is removed.
- Can optionally have a size limit.

Example:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd

spec:
  containers:
    - name: test-container
      image: registry.k8s.io/test-webserver
      volumeMounts:
        - name: cache-volume
          mountPath: /cache
  volumes:
    - name: cache-volume
      emptyDir:
        sizeLimit: 500Mi
```

---

## Persistent Storage

Persistent storage survives Pod restarts and recreation.
The relationship is:
```plaintext
Application
      │
      ▼
PersistentVolumeClaim (PVC)
      │
      ▼
PersistentVolume (PV)
      │
      ▼
Disk / NFS / SAN / Cloud Volume
```

---

### PersistentVolume (PV)

A PersistentVolume represents storage available to the cluster.
It can be:
- Local disk
- NFS share
- iSCSI volume
- Cloud disk
- SAN storage

PersistentVolumes may be:
- Created manually by an administrator.
- Dynamically provisioned by a StorageClass.

---

### PersistentVolumeClaim (PVC)

A PersistentVolumeClaim is a request for storage made by an application.
Applications reference the PVC rather than the underlying storage.
Kubernetes automatically binds a matching PersistentVolume to the claim.
Example:
```
Pod
 │
 ▼
PVC
 │
 ▼
PV
 │
 ▼
Storage
```

---

# Resource Relationships

```
Deployment
     │
     ▼
ReplicaSet
     │
     ▼
Pods
     ▲
     │
selected by labels
     │
Service
     │
     ▼
Stable Virtual IP

Ingress
     │
Routes HTTP(S)
     │
Services
```