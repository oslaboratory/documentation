# Fabric Compute

Fabric Compute is the workload execution domain for Fabric. It provides a consistent operating substrate for Kubernetes, virtual machines, accelerated jobs, and local services while preserving reproducible system identity.

## What Fabric Compute provides

- Reproducible machine images assembled from reviewed Nix inputs.
- Kubernetes and virtual-machine workload paths on the same fleet.
- Hardware capability discovery for schedulers and operators.
- Cluster-local identity, policy, observability, and recovery primitives.
- Upgrade and rollback workflows tied to immutable artifacts.

## Workload models

### Kubernetes workloads

Run containerized services through the cluster scheduler with explicit resource, storage, and network requirements.

### Virtual machines

Run isolated guest workloads when kernel, operating-system, or migration requirements do not fit a container boundary.

### Accelerated jobs

Schedule GPU and other accelerator workloads against discovered hardware capabilities instead of host naming conventions.

## Operational contract

Treat machine enrollment, workload placement, upgrades, and recovery as explicit state transitions. Verify every transition against the published machine identity and cluster policy.

## Next steps

Use the product navigation to move between Compute concepts, operations, and generated reference material as those sources are published.
