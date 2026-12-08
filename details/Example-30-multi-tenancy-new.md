# Multi-tenancy as an architectural concern

## What it is

Multi-tenancy is the deliberate design of isolation boundaries for a shared AI platform. It determines which components may be shared across tenants—such as clusters, control planes, model-serving runtimes, KV caches, accelerators and observability services—and where a stronger boundary is required. The appropriate design depends on the relationship between tenants, the risk profile, and the data and execution boundary that must be protected.

The practice spans a spectrum from shared clusters with strong logical controls to dedicated control planes and confidential-computing environments. It should therefore be treated as an architectural decision before it is treated as a utilisation or capacity-management problem.

## Why it matters

When the boundary is appropriate, a shared AI platform can give internal teams efficient access to models and accelerators while maintaining separation of their data, operations and consumption. Stronger isolation is necessary when workloads involve sensitive data, regulated business units, untrusted agent code, external customers, competing organisations or sovereign-AI requirements.

The strength of isolation affects both protection and cost. Greater separation may require dedicated serving pools, tenant-specific network paths, isolated guest kernels, accelerator partitions, separate control planes or confidential-computing capabilities. The selected model should reflect this protection, operational-complexity and utilisation trade-off explicitly.

## Problem it addresses

Namespaces and role-based access control provide important logical and API-level scoping, but they do not independently create a data-plane, host or accelerator-memory boundary. Without a deliberate tenant model, workloads can still share nodes, kernels, caches and underlying resources in ways that do not meet the required threat model.

The practice addresses risks including:

- Cross-tenant access through incorrectly scoped identities, API keys or network paths.
- Runtime, cache and accelerator interference between workloads.
- Inadequate containment of unreviewed agent code.
- Unclear ownership of resource consumption and inconsistent quota enforcement.
- An inability to demonstrate, audit or attest to the boundary required by a tenant or regulator.

## Key principles

1. **Start with the trust model.** Select the boundary according to who the tenants are, what they can trust, and which data or execution paths need protection.
2. **Design in layers.** The tenant boundary is made real by complementary controls across the AI gateway, distributed inference, cache, model runtime, scheduling, Kubernetes platform, host operating system and GPU.
3. **Do not rely on one control.** A namespace, sandbox, cache policy or GPU partition is not a complete multi-tenancy design on its own.
4. **Make the trade-off explicit.** Increasing isolation and zero-trust protection generally reduces the amount of capacity that can be shared and increases operating complexity.
5. **Scope evidence as well as access.** Metrics, logs, traces and usage records must be tenant-scoped so that a tenant can see its own service behaviour while platform owners retain accountable operations.

## What good looks like

A mature implementation has a visible, enforceable and auditable tenant boundary. Each workload has an explicit tenant and risk classification; the selected isolation level is documented; and controls are consistently applied from request admission through to accelerator use.

Characteristics of a strong design include:

- Tenant-specific identity, access policy, quotas and encrypted traffic at the gateway and platform layers.
- Appropriate containment of model runtimes, active and offloaded KV cache, and untrusted agent code.
- Scheduling and accelerator allocation that preserve the intended tenant boundary and service priority.
- Tenant-scoped observability and usage metering without cross-tenant leakage.
- Evidence that access, configuration and policy changes are traceable and can be reviewed.

## Implementation considerations

The isolation levels below are architectural patterns rather than maturity stages. An enterprise platform may use more than one pattern for different tenant populations or workload classifications.

### Soft multi-tenancy — share the platform, scope every tenant

This pattern suits internal teams, departments and projects that operate under central IT governance. Clusters, accelerators and frozen base models can be shared while tenant data and operations are logically separated.

- Use namespaces and RBAC to scope project resources, pipelines and workbenches.
- Use NetworkPolicy, SELinux and restricted workload controls to limit the blast radius of a compromised workload.
- Use quotas and fair-share borrowing to make CPU, memory and accelerator access predictable.
- Use tenant-specific cache keys or salting to avoid cross-tenant prefix-cache hits and timing side channels.

### Medium multi-tenancy — harden the data plane and runtime

This pattern suits regulated business units, sensitive workloads and untrusted agent code that can share a cluster control plane but require stronger separation of traffic, guests, cache pools and GPU slices.

- Use user-defined networks and BGP EVPN to isolate tenant network fabrics.
- Use sandboxed containers with microVM guest kernels to protect hosts and neighbouring workloads.
- Use dedicated serving services and isolated KV-cache pools to reduce runtime and cache interference.
- Use MIG partitions to isolate GPU VRAM, cache banks and shared-memory resources.

### Hard multi-tenancy — prove the boundary with zero trust

This pattern suits competing organisations, sovereign-AI workloads, strict regulatory regimes and third-party infrastructure where tenants cannot trust the cluster administrator, hypervisor or neighbouring tenant.

- Use hosted control planes to provide each tenant with an API server, etcd, identity-provider and RBAC boundary.
- Use confidential containers to keep CPU memory, including offloaded KV caches, within trusted execution environments.
- Use confidential GPUs to extend encryption and attestation through PCIe to GPU VRAM.
- Use tenant-owned attestation to verify evidence before releasing decryption keys.

## Technology enablers

| Stack layer | Role in the tenant boundary | Representative enablers |
|---|---|---|
| AI gateway | Enforces model access, subscriptions, quotas, key management and authentication. | Models as a Service, AI gateway, OIDC, scoped API keys |
| Distributed inference | Controls request routing, prioritisation and serving-pool separation. | llm-d, Gateway API Inference Extension, endpoint picker, priority queuing, service-mesh mTLS |
| KV cache and offloading | Prevents inappropriate cache reuse and protects active or offloaded cache data. | Tenant-specific cache keys, cache salting, dedicated cache pools, encrypted storage, confidential guest memory |
| Model inference | Contains the serving runtime and separates workloads where required. | vLLM, KServe, restricted security context constraints, sandboxed containers, Agent Sandbox, confidential containers |
| Workload prioritisation | Allocates device capacity fairly and protects higher-priority tenants or workloads. | Kueue cohorts and borrowing limits, Dynamic Resource Allocation, dedicated device claims, whole-GPU claims |
| Kubernetes layer | Provides logical scoping, policy enforcement and network segmentation. | OpenShift projects and namespaces, RBAC, NetworkPolicy, user-defined networks, hosted control planes |
| Host OS and hypervisor | Protects the host and provides the required runtime and memory boundary. | RHEL CoreOS, cgroups v2, SELinux, seccomp, isolated guest kernels, IOMMU device isolation |
| GPU and accelerator | Sets the strength of hardware allocation and memory separation. | NVIDIA GPU Operator, time-slicing, MIG, whole-GPU claims, confidential GPUs |

## How to measure success

The source material establishes observability and chargeback as minimum controls: metrics, logs, traces and usage metering should be scoped to the tenant. Use this evidence to measure both the effectiveness and the cost of the chosen boundary.

- **Policy adherence:** cross-tenant access, network-policy and authorisation violations.
- **Tenant service health:** tenant-scoped latency, availability, queue time and error-rate objectives.
- **Capacity fairness:** quota compliance, scheduling wait time, borrowing behaviour and noisy-neighbour incidents.
- **Usage attribution:** accuracy and completeness of tenant-level token, GPU, storage and service-consumption records.
- **Audit coverage:** traceability of tenant identity, access-policy changes, configuration changes and attestation evidence.
- **Cost-to-boundary:** the utilisation and operational cost of each isolation level compared with its risk reduction.

## Related practices

Multi-tenancy depends on adjacent practices that provide the controls, operating evidence and capacity-management decisions needed to make the boundary real.

- **Models as a Service as an architectural concern:** centralises model access, tenant policy, subscriptions and quotas.
- **Run agents securely** and **Secure agent onboarding:** provide containment and governance for agent code that crosses the tenancy boundary.
- **Secure by default:** establishes common zero-trust, sandboxing, authentication and authorisation controls.
- **Partition GPUs to suit the job size** and **Treat GPUs as a sharable resource:** define how accelerator capacity is allocated without weakening the isolation model.
- **KV caching is a savings multiplier:** must be designed with tenant-specific cache controls to avoid unsafe reuse.
- **Observe everything** and **Cost management and chargeback:** supply tenant-scoped operational evidence and accountable consumption records.
- **Governance and compliance:** provides the policy, traceability and audit model for the chosen tenancy approach.
