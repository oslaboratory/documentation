# Storage API reference

The Fabric Storage API exposes durable object operations to authenticated server workloads. This generated reference records the public operation model while environment-specific endpoints and quotas remain deployment-owned.

## Authentication

Send workload credentials through the service authorization mechanism. Credentials remain at the server boundary and must never be embedded in browser code or object metadata.

## Objects

Objects belong to one organization-scoped namespace. Every operation requires an authoritative ownership decision before storage access.

### Create an object

Creates durable content and returns its stable object identifier, media type, byte size, and integrity metadata.

### Read an object

Reads one authorized object by stable identifier. Knowledge of an identifier is not authorization.

### Delete an object

Removes an object after application lifecycle and retention checks succeed. Applications keep deletion pending until storage confirms completion.

## Error model

Validation and authorization failures are permanent. Retry only documented transient failures, and reconcile timed-out writes before repeating them.

## Versioning

This reference describes `v1`. Clients send an explicit supported version and reject incompatible responses rather than inferring behavior.
