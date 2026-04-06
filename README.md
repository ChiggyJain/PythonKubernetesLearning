# Kubernetes Learning Journey (Videos 1-64 + Hands-On Practice)

This repository documents my Kubernetes learning path by combining:

1. Playlist study (Video 1 to Video 64):  
   https://www.youtube.com/watch?v=xi4VLYrwFgg&list=PL6XT0grm_TfhFKUv_KI_DTVr0TCincl1r
2. Side-by-side practical implementation on local machine using **Minikube** with:
   - 1 control-plane node (master)
   - 2 worker nodes
   - Docker driver

Goal: Build strong conceptual + practical Kubernetes understanding through repeated YAML-based practice.

---

## 1) Kubernetes Overview

### Why Kubernetes?
- Running containers manually does not scale well.
- Kubernetes solves high-availability, scaling, service discovery, rollout/rollback, and self-healing.

### What is Kubernetes?
- Kubernetes is a container orchestration platform.
- It schedules containers as Pods across a cluster and continuously reconciles actual state to desired state.

### How Kubernetes Works (High Level)
1. You submit desired state (YAML) using `kubectl apply -f`.
2. API Server stores cluster state in `etcd`.
3. Scheduler chooses nodes for Pods.
4. Controllers continuously ensure desired state (replicas, rollout, health, etc.).
5. Kubelet + container runtime run workloads on worker nodes.

### Usage in This Repository
- Nearly every core primitive is represented with YAML examples:
  Pods, RC/RS/Deployment, Service, ConfigMap, Secret, Quota, Limits, Taints/Tolerations, Affinity, Volumes.

---

## 2) Cluster Architecture

### Topology Used
- `minikube start --nodes=3 --driver=docker`
- Node roles:
  - 1 control-plane node (master)
  - 2 worker nodes

### Control Plane Components

#### A) `kube-apiserver`
- Why: Central entry point for all cluster operations.
- What: REST API for Kubernetes objects.
- How: Validates requests, persists desired state to `etcd`, serves watch streams.
- Usage: Every command here (`kubectl get/apply/describe/delete`) flows through API Server.

#### B) `etcd`
- Why: Cluster needs consistent source of truth.
- What: Distributed key-value datastore for Kubernetes state.
- How: Stores objects (Pods, Deployments, Secrets metadata, etc.) as cluster state.
- Usage: Deployment rollouts, replica state, service definitions are persisted here.

#### C) `kube-scheduler`
- Why: Pods must be assigned to suitable nodes.
- What: Scheduling brain of Kubernetes.
- How: Evaluates resources, selectors, taints/tolerations, affinity/anti-affinity.
- Usage: Practiced with tolerations (`tenpod.yaml`) and node affinity (`11pod.yaml`).

#### D) `kube-controller-manager`
- Why: Desired state must be continuously enforced.
- What: Runs controllers (Replication/ReplicaSet/Deployment/Node controllers, etc.).
- How: Reconciliation loops compare desired vs actual state and take corrective actions.
- Usage: Seen in RC (`firstreplicationcontroller.yaml`), RS (`firstreplicationset.yaml`), Deployment (`firstdeployment.yaml`).

### Worker Node Components

#### A) `kubelet`
- Why: Node needs an agent to run Pod specs.
- What: Node-level Kubernetes agent.
- How: Watches API Server, starts/stops Pods via container runtime, reports status.
- Usage: All Pod manifests rely on kubelet to materialize container specs.

#### B) `kube-proxy`
- Why: Pod IPs are ephemeral; stable service networking is required.
- What: Service networking component on each node.
- How: Programs iptables/IPVS rules for service virtual IP routing.
- Usage: Used with NodePort service in `firstservice.yaml`.

#### C) Container Runtime
- Why: Containers need a runtime execution engine.
- What: Runtime responsible for pull/run/stop images and containers.
- How: kubelet talks to runtime via CRI.
- Usage: Minikube with Docker driver for local practice.

---

## 3) Sequential Learning Path (Repo Walkthrough)

### Step 1: Core Pod Fundamentals
- Files: `firstpod.yaml`, `secondpod.yaml`, `thirdpod.yaml`, `fourthpod.yaml`
- Why: Pod is the smallest deployable unit in Kubernetes.
- What practiced:
  - Multi-container Pod
  - Init containers
  - Labels
  - Image versions (`v1`, `v2`)
- How/Usage:
  - `kubectl apply -f firstpod.yaml`
  - `kubectl describe pod myfirstpod`

### Step 2: Resource Management at Pod Level
- Files: `fifthpod.yaml`, `sixthpod.yaml`, `sevenpod.yaml`
- Why: Avoid noisy-neighbor issues; enforce CPU/memory boundaries.
- What practiced:
  - `resources.requests`
  - `resources.limits`
  - Namespace-specific Pod placement
- How/Usage:
  - `kubectl apply -f fifthpod.yaml`
  - `kubectl top pod` (if metrics-server is available)

### Step 3: ReplicationController (Legacy)
- File: `firstreplicationcontroller.yaml`
- Why: Ensure fixed Pod count.
- What: Older replication primitive.
- How: Controller recreates failed Pods to match `replicas`.
- Usage:
  - `kubectl apply -f firstreplicationcontroller.yaml`
  - `kubectl get rc`

### Step 4: ReplicaSet
- File: `firstreplicationset.yaml`
- Why: Modern replacement of RC with richer selectors.
- What practiced:
  - `matchExpressions` with `In`/`NotIn`
- How/Usage:
  - `kubectl apply -f firstreplicationset.yaml`
  - `kubectl get rs,pods --show-labels`

### Step 5: Deployment + Rollout Strategy
- File: `firstdeployment.yaml`
- Why: Declarative app lifecycle with rollout/rollback support.
- What practiced:
  - Replica management
  - Change cause annotation
  - Recreate strategy (and documented rolling update options)
- How/Usage:
  - `kubectl apply -f firstdeployment.yaml`
  - `kubectl rollout status deployment firstdeploy`
  - `kubectl rollout history deployment firstdeploy`

### Step 6: Service Exposure
- File: `firstservice.yaml`
- Why: Stable network endpoint for changing Pod backends.
- What practiced:
  - NodePort service
  - Port mapping (`nodePort -> service port -> targetPort`)
- How/Usage:
  - `kubectl apply -f firstservice.yaml`
  - `kubectl get svc myfirstservice`

### Step 7: ConfigMap for Non-Sensitive Configuration
- Files: `firstconfigmap.yaml`, `env.sh`, `eightpod.yaml`, `application.properties`
- Why: Externalize config from container images.
- What practiced:
  - `env` using `configMapKeyRef`
  - `envFrom` using full ConfigMap import
  - Config from env files/properties
- How/Usage:
  - `kubectl apply -f firstconfigmap.yaml`
  - `kubectl apply -f eightpod.yaml`
  - `kubectl exec firstpod -- env`

### Step 8: Secret Management
- Files: `secret.yaml`, `ninepod.yaml`, `superadmin.properties`
- Why: Keep sensitive values separate from app images/configmaps.
- What practiced:
  - Secret object with base64-encoded values
  - `secretKeyRef` and `secretRef`
- How/Usage:
  - `kubectl apply -f secret.yaml`
  - `kubectl apply -f ninepod.yaml`
  - `kubectl exec firstpod -- env`

### Step 9: Namespaces, ResourceQuota, LimitRange
- Files: `quotas.yaml`, `limits.yaml`, `sixthpod.yaml`, `sevenpod.yaml`
- Why: Multi-team isolation and controlled resource consumption.
- What practiced:
  - Namespace-level object and compute quotas
  - Default container requests/limits via LimitRange
- How/Usage:
  - `kubectl apply -f quotas.yaml`
  - `kubectl apply -f limits.yaml`
  - `kubectl get resourcequota,limitrange -n myns`

### Step 10: Scheduling Controls (Taints/Tolerations/Affinity)
- Files: `tenpod.yaml`, `11pod.yaml`
- Why: Place workloads on specific node classes/policies.
- What practiced:
  - `NoExecute` toleration with `tolerationSeconds`
  - Node affinity (`preferred` and `required`)
- How/Usage:
  - `kubectl apply -f tenpod.yaml`
  - `kubectl apply -f 11pod.yaml`
  - `kubectl describe pod pod5`

### Step 11: Storage Basics
- Files: `emptydir.yaml`, `hostpath.yaml`
- Why: Pods often need writable storage.
- What practiced:
  - `emptyDir`: ephemeral, Pod-lifetime storage
  - `hostPath`: mounts node filesystem path
- How/Usage:
  - `kubectl apply -f emptydir.yaml`
  - `kubectl apply -f hostpath.yaml`

---

## 4) Minikube Setup Used for Practice

### Prerequisites
- Docker installed and running
- `kubectl` installed
- `minikube` installed

### Start Cluster (1 Control Plane + 2 Workers)
```bash
minikube start --nodes=3 --driver=docker
```

### Verify
```bash
minikube status
kubectl get nodes -o wide
kubectl get pods -A
```

### Node Access (Optional)
```bash
minikube ssh -n <node-name>
```

---

## 5) Common Commands Practiced

```bash
kubectl apply -f <file.yaml>
kubectl get <resource>
kubectl describe <resource> <name>
kubectl delete <resource> <name>
kubectl rollout status deployment <name>
kubectl rollout history deployment <name>
kubectl rollout undo deployment <name>
kubectl exec -it <pod> -- /bin/bash
kubectl expose pod <pod> --type=NodePort --port=<svc-port> --target-port=<container-port>
```

---

## 6) Key Takeaways

- I practiced Kubernetes from fundamentals to intermediate orchestration primitives.
- I can create and troubleshoot manifests for Pods, scaling, rollout, networking, config, security, scheduling, and storage.
- I understand the relation between control plane decisions and worker node execution.
- I have hands-on experience operating a multi-node local cluster using Minikube.

---

## 7) Portfolio Note

This repository is intentionally practice-focused and includes iterative YAML manifests to demonstrate concept learning progression from Video 1 to Video 64 of the referenced playlist.

For production use, sensitive values should be managed through secret management systems and CI/CD policies instead of storing cleartext examples in repository files.
