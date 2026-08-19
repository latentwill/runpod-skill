---
name: runpod
description: "Deploy and manage GPU/CPU pods, network volumes, and templates on RunPod. Use when the user asks to launch a GPU server, manage cloud compute, run ML training or inference on remote GPUs, or interact with the RunPod platform in any way. Triggers: runpod, gpu cloud, launch pod, spin up server, deploy gpu, remote training, cloud gpu, inference server."
---

# RunPod — Pod & Infrastructure Management (REST API v2)

> **v2 is the only supported API.** REST v1 (`rest.runpod.io/v1`) is deprecated and retires **December 1, 2026**. All calls below target `https://api.runpod.io/v2`. OpenAPI schema: `https://api.runpod.io/v2/openapi.json`.

## Auth

Set `RUNPOD_API_KEY` environment variable, or prompt user for their API key. Auth is unchanged from v1 — no key migration needed.

```
Authorization: Bearer <RUNPOD_API_KEY>
```

## API Surface

| API | Base URL | Use For |
|-----|----------|---------|
| **REST v2** (primary) | `https://api.runpod.io/v2` | All CRUD on pods, serverless, volumes, templates, catalog, billing |
| **GraphQL** | `https://api.runpod.io/graphql` | Spot instance deployment (`podRentInterruptable`), GPU utilization metrics |

> GPU availability is now a **REST catalog endpoint** (`GET /v2/catalog/gpus`) — do not use GraphQL for availability.

### v1 → v2 Endpoint Map

| Resource | v1 path | v2 path |
|----------|---------|---------|
| Pods | `/pods` | `/v2/pods` |
| Serverless | `/endpoints` | `/v2/serverless` |
| Templates | `/templates` | `/v2/templates` |
| Network volumes | `/networkvolumes` | `/v2/network-volumes` |
| Registries | `/containerregistryauth` | `/v2/registries` |
| Instant Clusters | — | `/v2/clusters` |
| Pod billing | `/billing/pods` | `/v2/billing/pods` |
| Serverless billing | `/billing/endpoints` | `/v2/billing/serverless` |
| Volume billing | `/billing/networkvolumes` | `/v2/billing/network-volumes` |

> **Billing path trap:** v2's `/v2/billing/endpoints` is a *different, new* resource (Public Endpoint billing). Serverless billing lives at `/v2/billing/serverless`.

v2 generalizes path params: `{podId}`, `{endpointId}`, `{networkVolumeId}`, `{templateId}` all become `{id}`.

---

## 1. Check GPU Availability

Now a **REST catalog endpoint** (no GraphQL needed):

```
GET https://api.runpod.io/v2/catalog/gpus?include=AVAILABILITY&product=POD&cloud=SECURE
```

```json
{
  "gpus": [
    {
      "id": "NVIDIA GeForce RTX 4090",
      "name": "RTX 4090",
      "pool": "ADA_24",
      "manufacturer": "NVIDIA",
      "memory": 24,
      "secure": true,
      "community": true,
      "price": { "secure": 0.44, "community": 0.31, "serverless": 1.1 },
      "maxCount": { "secure": 8, "community": 4 },
      "availability": "HIGH",
      "dataCenters": [{ "id": "US-KS-2", "name": "US Kansas 2", "availability": "HIGH" }]
    }
  ]
}
```

Availability is **product-scoped**: `product=POD|CLUSTER|SERVERLESS` is required with `include=AVAILABILITY`. Other filters: `cloud=SECURE|COMMUNITY` (default SECURE), `count` (GPU count, default 1), `countryCodes=US,DE`, `cudaVersions=12.8`, `minCudaVersion=12`.

Per-datacenter stock: `GET /v2/catalog/datacenters?include=GPU_AVAILABILITY` returns `gpuAvailability` per datacenter — use it to pair GPU + datacenter before creating a pod.

Other catalog resources: `GET /v2/catalog/gpus/{id}`, `/cpus` and `/cpus/{id}`, `/datacenters` and `/datacenters/{id}`.

### Common GPU IDs

| GPU | VRAM | ID | Notes |
|-----|------|----|-------|
| RTX 4090 | 24 GB | `NVIDIA GeForce RTX 4090` | Dev/testing, cheap |
| RTX 4000 Ada | 20 GB | `NVIDIA RTX 4000 Ada Generation` | Light inference |
| L40S | 48 GB | `NVIDIA L40S` | Best value for training |
| A40 | 48 GB | `NVIDIA A40` | Inference workhorse |
| RTX 6000 Ada | 48 GB | `NVIDIA RTX 6000 Ada Generation` | Alternative 48 GB |
| A100 80 GB | 80 GB | `NVIDIA A100 80GB PCIe` | Large models |
| A100 SXM | 80 GB | `NVIDIA A100-SXM4-80GB` | Higher bandwidth A100 |
| H100 SXM | 80 GB | `NVIDIA H100 80GB HBM3` | Fastest training |
| H100 NVL | 94 GB | `NVIDIA H100 NVL` | Max VRAM H100 |

> GPU availability is **seconds-level volatile** for premium cards (H100, A100, L40S). Always wrap deploys in retry logic with a fallback GPU list. Use the catalog before each deploy rather than caching.

### Suggested Fallback Chains

| Use Case | Try In Order |
|----------|-------------|
| Training (48 GB+) | L40S → A40 → RTX 6000 Ada → A100 80 GB |
| Inference (24 GB+) | RTX 4090 → RTX 4000 Ada → L40S |
| Frontier models | H100 SXM → H100 NVL → A100 SXM → A100 80 GB |
| Budget dev | RTX 4090 → RTX 4000 Ada |

---

## 2. Create a Pod

### REST (preferred)

```
POST https://api.runpod.io/v2/pods
Content-Type: application/json
Authorization: Bearer <API_KEY>
```

```json
{
  "name": "my-pod",
  "image": "runpod/pytorch:2.4.0-py3.11-cuda12.4.1-devel-ubuntu22.04",
  "gpu": { "id": "NVIDIA L40S", "count": 1 },
  "cloud": "SECURE",
  "disk": 50,
  "ports": ["8888/http", "22/tcp"],
  "env": {
    "JUPYTER_PASSWORD": "mypassword",
    "HF_TOKEN": "hf_..."
  },
  "mounts": {
    "persistent": { "size": 100, "path": "/workspace" }
  }
}
```

**Returns 201** with full pod object including `id`. Exactly one of `gpu` or `cpu` must be set. `image` is required unless `templateId` is set (template supplies the image).

### Field Reference (POST /v2/pods)

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `name` | string | **required** | Min 1 char, max 191 |
| `image` | string | **required*** | Container image tag. *Optional only when `templateId` set* |
| `gpu.id` | string | **required** | GPU ID, e.g. `NVIDIA L40S` |
| `gpu.count` | int | 1 | Multi-GPU: 2, 4, 8 |
| `gpu.allowedCudaVersions` | string[] | any | Exact `major.minor` list, e.g. `["12.4","12.3"]` |
| `gpu.minCudaVersion` | string | — | Lowest acceptable CUDA floor, e.g. `"12.1"` (mutually exclusive with non-empty `allowedCudaVersions`) |
| `cpu.id` | string | — | CPU pods only: `cpu3c`, `cpu3g`, `cpu3m`, `cpu5c`, `cpu5g`, `cpu5m` |
| `cpu.vcpuCount` | int | — | CPU pods only. Power of two, valid for the flavor. Memory is derived from the flavor — no `memory` field on create |
| `disk` | int | — | **Ephemeral** container disk in GB — wiped on every restart |
| `cloud` | string | `"SECURE"` | `SECURE` or `COMMUNITY` |
| `ports` | string[] | `["8888/http","22/tcp"]` | Format: `port/protocol` |
| `env` | object | `{}` | `{"KEY": "value"}` format |
| `mounts.persistent` | object | — | `{size, path}` — local volume at `path` (e.g. `/workspace`). GPU pods only |
| `mounts.network` | array | — | `[{volumeId, path}]` — attach a network volume (max 1 today). Replaces persistent mount |
| `registry` | string\|null | null | Container registry credential ID for private images |
| `templateId` | string | — | Template ID; resolved at create, no link retained |
| `dataCenterIds` | string[] | all | e.g. `["US-TX-3","US-KS-2","EU-RO-1"]`; empty/omitted = scheduler picks |
| `globalNetworking` | bool | false | Private IP reachable across datacenters; NVIDIA GPU + eligible DC required |
| `startJupyter` | bool | false | Create-time only: injects generated `JUPYTER_PASSWORD`, starts JupyterLab (official images). Expose `8888/http` |
| `startSsh` | bool | false | Create-time only: injects `PUBLIC_KEY` env with your registered keys. Requires keys via `PUT /v2/account/ssh-keys` |

> **v1 → v2 renames:** `imageName`→`image`, `gpuTypeIds`/`gpuCount`→`gpu{id,count}`, `containerDiskInGb`→`disk`, `cloudType`→`cloud`, `volumeInGb`+`volumeMountPath`→`mounts.persistent{size,path}`, `networkVolumeId`→`mounts.network[{volumeId,path}]`. v1 fields `interruptible`, `computeType`, `gpuTypePriority`, `dataCenterPriority`, `countryCodes`, `minRAMPerGPU`, `minVCPUPerGPU`, `vcpuCount` are gone from REST.

### GraphQL (use for spot instances)

Spot instances (`podRentInterruptable`) are only available via GraphQL.

```graphql
POST https://api.runpod.io/graphql

mutation {
  podRentInterruptable(input: {
    name: "spot-training"
    imageName: "runpod/pytorch:2.4.0-py3.11-cuda12.4.1-devel-ubuntu22.04"
    gpuTypeId: "NVIDIA L40S"
    gpuCount: 1
    cloudType: SECURE
    bidPerGpu: 0.40
    containerDiskInGb: 50
    volumeInGb: 100
    volumeMountPath: "/workspace"
    ports: "8888/http,22/tcp"
    env: [{ key: "HF_TOKEN", value: "hf_..." }]
  }) {
    id
    machineId
    machine { podHostId }
  }
}
```

> **CRITICAL DIFFERENCE:** GraphQL `env` is `[{key, value}]` array. REST `env` is `{"key": "value"}` object. GraphQL `gpuTypeId` is singular string. REST `gpu` is `{id, count}`. GraphQL `ports` is a single comma-separated string. REST `ports` is an array.

> **SPOT WARNING:** Interruptible pods can be terminated at any time with zero notice. Always checkpoint work to network volumes or external storage.

---

## 3. List Pods

### REST

```
GET https://api.runpod.io/v2/pods
```

Response is **wrapped** in v2 (not a bare array): `{"pods": [...]}`. Each pod has: `id`, `name`, `status` (`PROVISIONING`/`STARTING`/`RUNNING`/`EXITED`/`ERROR`/`TERMINATED`), `actions` (valid transitions for current status), `cost` (USD/hr, 0 when stopped), `gpu`/`cpu`, `image`, `disk`, `ports`, `env`, `mounts`, `cloud`, `dataCenterId`, `cudaVersion`, `ssh`, `runtime`, `createdAt`, `startedAt`.

Cluster member pods are excluded by default — pass `?includeClusterPods=true` to include them.

### Get single pod

```
GET https://api.runpod.io/v2/pods/{id}
```

### Runtime metrics

v2 pod responses include a `runtime` object when RUNNING (`uptime`, mapped `ports`). For per-GPU utilization percentages, use GraphQL:

```graphql
query {
  myself {
    pods {
      id
      name
      desiredStatus
      costPerHr
      runtime {
        uptimeInSeconds
        ports { ip isIpPublic privatePort publicPort type }
        gpus { id gpuUtilPercent memoryUtilPercent }
        container { cpuPercent memoryPercent }
      }
    }
  }
}
```

---

## 4. Pod Lifecycle

v2 **consolidates** start/stop/restart/terminate into one endpoint. Send the action in the request body:

```
POST https://api.runpod.io/v2/pods/{id}/action
Content-Type: application/json
Authorization: Bearer <API_KEY>
```

```json
{ "action": "stop" }
```

| Action | Effect |
|--------|--------|
| `start` | Resume — may fail if GPU was reclaimed (see Zero GPU gotcha) |
| `stop` | Release GPU, preserve storage, keep machine assignment |
| `restart` | Soft restart, keeps GPU |
| `terminate` | **Permanent deletion** — also available via `DELETE /v2/pods/{id}` |

> v1's `reset` operation **has no v2 equivalent** — the action enum is limited to `start`, `stop`, `restart`, `terminate`. Container disk is ephemeral; to wipe it, terminate and recreate.
>
> **TERMINATE IS IRREVERSIBLE.** All data not on a network volume is permanently destroyed.
>
> Check a pod's `actions` array to see which transitions are valid in its current state before sending.

### Resume spot instance (GraphQL only)

```graphql
mutation {
  podBidResume(input: {
    podId: "abc123"
    bidPerGpu: 0.40
    gpuCount: 1
  }) {
    id
    desiredStatus
  }
}
```

---

## 5. Update a Pod

```
PATCH https://api.runpod.io/v2/pods/{id}
Content-Type: application/json
```

```json
{
  "name": "renamed-pod",
  "env": {"NEW_VAR": "value"},
  "ports": ["8888/http", "22/tcp", "5000/http"],
  "image": "runpod/pytorch:2.8.0-py3.11-cuda12.6-devel-ubuntu22.04"
}
```

Updatable fields: `name`, `image`, `args`, `disk`, `ports`, `env`, `registry`, `locked`, `globalNetworking`, `mounts`, `templateId`.

**PATCH mounts semantics:** omitting `mounts` or sending `{}` leaves the mount unchanged; `network: []` is rejected (clearing mounts unsupported); mount kind is fixed at create (can't swap persistent↔network, can't add a mount to a mountless pod); `volumeId` is immutable; partial mounts rejected (full `{size,path}` or `{volumeId,path}` required). `templateId` applies template settings one-time (mounts not applied, `env` merges per key with body winning).

> **Updates may trigger a pod reset.** Warn user that running processes will be interrupted.

---

## 6. Network Volumes

Network volumes are persistent storage **independent of any pod**. They survive pod termination and can be attached to any pod in the same datacenter. Critical for ML workflows.

### Create

```
POST https://api.runpod.io/v2/network-volumes
```

```json
{
  "name": "training-data",
  "size": 100,
  "dataCenter": "US-TX-3",
  "type": "HIGH_PERFORMANCE"
}
```

v1's `dataCenterId` is now `dataCenter`. Optional `type`: `STANDARD` (default tier) or `HIGH_PERFORMANCE` — **immutable after creation**.

### List / Get / Update / Delete

```
GET    https://api.runpod.io/v2/network-volumes          # {"networkVolumes": [...]}
GET    https://api.runpod.io/v2/network-volumes/{id}
PATCH  https://api.runpod.io/v2/network-volumes/{id}
DELETE https://api.runpod.io/v2/network-volumes/{id}
```

### Attach to pod at creation

Use `mounts.network` in the pod create call — this **replaces** the persistent mount:

```json
{
  "name": "my-pod",
  "image": "runpod/pytorch:2.4.0-py3.11-cuda12.4.1-devel-ubuntu22.04",
  "gpu": { "id": "NVIDIA L40S", "count": 1 },
  "mounts": {
    "network": [{ "volumeId": "vol_abc123", "path": "/workspace" }]
  }
}
```

### Gotchas

- **Cannot attach/detach after pod creation.** Must terminate and recreate.
- **Size cannot be decreased**, only increased. Over 4 TB requires support contact.
- **Concurrent writes from multiple pods corrupt data.** One writer at a time.
- **Pod and volume must be in the same datacenter.** Specify `dataCenterIds` on pod create to match.
- **$0.07/GB/month** for first TB, $0.05/GB/month after. Volumes with no payment method risk deletion.

---

## 7. Templates

### List

```
GET https://api.runpod.io/v2/templates        # {"templates": [...]}
```

### Create

```
POST https://api.runpod.io/v2/templates
```

```json
{
  "name": "my-training-template",
  "image": "runpod/pytorch:2.4.0-py3.11-cuda12.4.1-devel-ubuntu22.04",
  "category": "NVIDIA",
  "disk": 50,
  "ports": ["8888/http", "22/tcp"],
  "env": {"JUPYTER_PASSWORD": "default"},
  "mounts": {
    "persistent": { "size": 100, "path": "/workspace" }
  },
  "serverless": false,
  "public": false
}
```

v1 → v2 renames: `imageName`→`image`, `containerDiskInGb`→`disk`, `isPublic`→`public`, `containerRegistryAuthId`→`registry`, volume fields → `mounts`. `category`: `NVIDIA` (default), `AMD`, `CPU`. `startSsh`/`startJupyter` default `true` for templates (matching the console). `allowedCudaVersions` constrains host CUDA.

### Update / Delete

```
PATCH  https://api.runpod.io/v2/templates/{id}
DELETE https://api.runpod.io/v2/templates/{id}
```

> Template must not be in use by any pod or serverless endpoint. Templates support only a persistent mount — `network` is rejected (422).

---

## 8. Connecting to a Pod

v2 pod responses include an `ssh` block with ready-to-use commands:

```json
"ssh": {
  "proxy":  { "host": "ssh.runpod.io", "port": 22, "username": "7h9k2m4n6p-64411eb2", "command": "ssh 7h9k2m4n6p-64411eb2@ssh.runpod.io" },
  "direct": { "host": "195.26.233.3", "port": 34446, "username": "root", "command": "ssh root@195.26.233.3 -p 34446" }
}
```

- `ssh.proxy` always available once keys are registered (`PUT /v2/account/ssh-keys`).
- `ssh.direct` requires a `22/tcp` port in `ports`.
- SSH is provisioned via the `startSsh: true` create flag (or template `startSsh`).

### HTTP Proxy (easiest, has timeout)

```
https://{podId}-{internalPort}.proxy.runpod.net
```

Example: `https://abc123-8888.proxy.runpod.net` for Jupyter.

> **100-second hard timeout** enforced by Cloudflare. Long-running requests (large inference, file transfers) will be killed. Use TCP ports for these.

### TCP / Direct (no timeout)

Check the pod's `ssh.direct` block or `runtime.ports` for the mapped public port.

```
ssh root@{publicIp} -p {mappedPort} -i ~/.ssh/id_ed25519
```

Or via `runpodctl`:

```bash
runpodctl ssh --podId abc123
```

### Symmetrical Port Mapping

Request internal ports ≥ 70000 to get matching external ports. Access via env var `$RUNPOD_TCP_PORT_70000`.

---

## 9. Billing

```
GET https://api.runpod.io/v2/billing                 # Aggregated history (new in v2)
GET https://api.runpod.io/v2/billing/pods
GET https://api.runpod.io/v2/billing/serverless      # Was /billing/endpoints in v1
GET https://api.runpod.io/v2/billing/network-volumes
GET https://api.runpod.io/v2/billing/endpoints       # NEW: Public Endpoint billing (not serverless!)
```

---

## 10. CLI Reference (runpodctl)

```bash
export RUNPOD_API_KEY="rpa_..."

runpodctl get pod                          # List pods
runpodctl start pod <podId>                # Start
runpodctl stop pod <podId>                 # Stop
runpodctl remove pod <podId>               # Terminate
runpodctl create pod <name> \
  --gpu-type "NVIDIA L40S" \
  --image "runpod/pytorch:2.4.0-py3.11-cuda12.4.1-devel-ubuntu22.04" \
  --gpu-count 1 \
  --volume-size 100                        # Create pod

runpodctl ssh --podId <podId>              # SSH into pod
runpodctl ssh-add-key                      # Add SSH public key
runpodctl send <file> --podId <podId>      # Upload file
runpodctl receive <file> --podId <podId>   # Download file
```

---

## Critical Gotchas

### "Zero GPU on Restart"

When you **stop** a pod, its GPU is released. If another user claims it before you restart, your pod cannot get a GPU. Your volume data remains stranded on that machine.

**Mitigation:** Use network volumes for all important data. Network volumes are decoupled from machines and can attach to any pod in the same datacenter. Note: a stopped pod keeps its machine assignment and resumes onto the same host — the risk is the GPU being claimed in the meantime.

### Storage Model

```
disk               →  EPHEMERAL. Wiped on every restart. For temp/build files.
mounts.persistent  →  LOCAL PERSISTENT. Survives restarts at /workspace. Tied to one machine.
mounts.network     →  INDEPENDENT PERSISTENT. Survives pod termination. Portable across pods.
```

Always save checkpoints, model weights, and datasets to the persistent mount at minimum. For multi-session work, use network volumes.

### Spot Instance Preemption

`podRentInterruptable` (GraphQL) pods can be terminated at any moment with zero warning. Always:
- Checkpoint every N steps to the volume or network volume
- Use a training framework with automatic resume (e.g. PyTorch Lightning, HF Accelerate)
- Set `bidPerGpu` competitively — too low and you get preempted faster

### Community vs Secure Cloud

| | Secure | Community |
|---|---|---|
| Hardware | RunPod-owned datacenters | Third-party providers |
| Price | Higher | 20–40% cheaper |
| Reliability | Higher uptime | Variable |
| Data | RunPod infrastructure | Third-party hardware |
| Public IP | Always available | Optional |

### Port Timeout

HTTP proxy (`proxy.runpod.net`): **100-second Cloudflare timeout**. Use TCP ports for anything long-running.

### Rate Limits

v2 returns `429` with a `Retry-After` header (integer seconds). Respect it — retry after the header rather than hammering. Rapid-fire pod creation may be throttled; add 1–2 second delays between batch operations.

---

## Error Handling Patterns

v2 errors follow **RFC 9457 problem format**:

```json
{
  "title": "Not Found",
  "status": 404,
  "detail": "The requested Pod does not exist.",
  "errors": ["optional validation strings"]
}
```

Key codes: `400` bad request / placement failure, `401` missing/invalid bearer token, `403` valid key lacks access to the resource, `404` resource not found, `422` request validation failed (read `errors` array), `429` rate limited (honor `Retry-After`).

### GPU Out of Stock

```
Response: 400 — insufficient availability
```

Retry strategy:
1. Query `GET /v2/catalog/gpus?include=AVAILABILITY&product=POD` for current stock
2. Try next GPU in fallback chain
3. Try `cloud: "COMMUNITY"` (adds Community Cloud)
4. Try different `dataCenterIds` (check `GET /v2/catalog/datacenters?include=GPU_AVAILABILITY`)
5. Wait 30–60s and retry (availability changes fast)

### Pod Won't Resume After Stop

GPU was claimed by another user (Zero GPU problem). Options:
1. Wait and retry `{"action": "start"}` periodically
2. Terminate and create a new pod (data on local volume is lost)
3. Start without GPU to retrieve data from volume, then create new pod

### Network Volume Not Attaching

Volume and pod must be in the same datacenter. Verify with:
```
GET https://api.runpod.io/v2/network-volumes/{id}
```
Check `dataCenter` matches your pod's `dataCenterIds`.
