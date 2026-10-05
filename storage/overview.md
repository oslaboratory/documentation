# Fabric Storage

Fabric Storage is the durable object layer for applications built on Fabric. It gives teams a consistent place to store application artifacts, datasets, generated outputs, and other unstructured data while keeping access scoped to the organization that owns it.

Use this documentation to understand the storage model, plan a safe integration, and operate workloads predictably. The product contract is intentionally simple: applications address objects within a namespace, authenticate through the platform, and treat every write as an explicit state transition.

::docs-callout{type="info" title="Documentation scope"}
This guide describes the product model and integration requirements. Exact API operations, quotas, regions, and retention guarantees must come from the published service reference before a production rollout.
::

## What Fabric Storage provides

Fabric Storage is designed around a small set of durable primitives:

- **Objects** hold immutable or replaceable binary content.
- **Namespaces** organize objects and define their ownership boundary.
- **Metadata** records the application context needed to discover and validate an object.
- **Scoped access** limits every operation to an authenticated organization and workload.
- **Stable identifiers** let applications reference stored content without coupling to local filesystems.

The storage layer is suitable for assets that do not belong in a relational row: model artifacts, exports, documents, media, archives, and large application payloads. Relational records should continue to hold transactional state and reference the corresponding object identifier.

## Choose the right storage boundary

A clean integration separates three responsibilities:

1. Your database owns business state, relationships, and authorization decisions.
2. Fabric Storage owns durable object bytes and storage metadata.
3. Your application coordinates the transition between them and handles partial failure explicitly.

Do not treat object storage as a replacement for transactional data. Store the object identifier, expected checksum, media type, and lifecycle state in your application record. This keeps retries and repair workflows observable.

## Typical workflow

A production object lifecycle usually follows this sequence:

1. Authorize the user or service for the target organization.
2. Create or select the namespace that owns the object.
3. Validate the payload size, media type, and expected checksum.
4. Upload the object with an idempotency strategy appropriate to the operation.
5. Persist the resulting object identifier and metadata in application state.
6. Verify the stored object before publishing it to downstream consumers.
7. Delete or retain the object according to the application lifecycle policy.

```text
client → application authorization → Fabric Storage
   │              │                       │
   │              ├─ organization scope   ├─ durable bytes
   │              └─ business state       └─ object metadata
   └─ never receives infrastructure credentials
```

## Start an integration

Begin with the [quickstart](./quickstart) to define a namespace, authorization boundary, and verification path. Then review [core concepts](./concepts) before designing keys or metadata.

For production readiness:

- Apply the controls in [Security](./security).
- Define retries and reconciliation using [Reliability](./reliability).
- Confirm all environment-specific limits against the current service reference.

## Design principles

### Keep ownership explicit

Every object must have one authoritative organization owner. Avoid global keys, implicit tenant inference, or paths assembled only from user-controlled strings.

### Prefer deterministic writes

Use stable request identifiers or content checksums where the service contract supports them. A client should be able to determine whether a timed-out write succeeded without creating duplicate state.

### Verify before publishing

Do not expose a newly written object to consumers until the application has recorded its identifier and validated the expected metadata. This is especially important when database and object operations cannot share a transaction.

### Plan deletion as a workflow

Deletion affects business records, cached links, derived outputs, and retention requirements. Model it as a state transition rather than a best-effort cleanup call.

## Next steps

- [Create an integration plan](./quickstart)
- [Understand the object model](./concepts)
- [Apply security controls](./security)
- [Prepare recovery workflows](./reliability)
