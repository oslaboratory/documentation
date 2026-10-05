# Core concepts

Fabric Storage uses a small object model so ownership, access, and lifecycle remain understandable across services.

## Objects

An object is a durable byte sequence plus service-managed and application-defined metadata. Treat content as opaque unless your application validates its format.

Object identifiers should be considered non-secret locators. Possessing an identifier must never be sufficient authorization to read or mutate content.

## Namespaces

A namespace groups objects under one ownership and policy boundary. Applications should select the namespace from trusted server state, not directly from an unvalidated request parameter.

Good namespace boundaries are stable and coarse enough to operate. Avoid creating a namespace for every transient UI concept.

## Object keys and identifiers

If the service exposes application-defined keys, normalize and validate them before use. Keys should be deterministic where overwrite semantics are intentional and unique where immutable history matters.

Never rely on path appearance for authorization. A key that contains an organization ID still requires an authoritative ownership check.

## Metadata

Metadata should support discovery, integrity checks, and lifecycle processing without duplicating sensitive content.

Common metadata includes:

- Media type and byte size.
- Content checksum or version identifier.
- Application record type and stable record ID.
- Creation time and lifecycle classification.
- Original filename after normalization, when required for display.

Do not store credentials, session tokens, private prompts, or unrestricted personal data in metadata.

## Consistency

Database state and object state usually cannot participate in one atomic transaction. Applications therefore need explicit intermediate states and reconciliation.

A common pattern is:

`planned → uploading → ready → deleting → deleted`

`failed` is an explicit recovery state reachable from an incomplete transition.

Each transition should be idempotent or detectable. Background repair can then resolve records left in an intermediate state after process or network failure.

## Versioning and replacement

Choose replacement semantics deliberately:

- **Immutable objects** create a new identifier for every version and preserve history.
- **Replaceable objects** keep a stable logical key while content changes.
- **Derived objects** can be rebuilt from an authoritative source and may use shorter retention.

Do not mix these models accidentally. Record the expected version or checksum when stale writes would be harmful.

## Lifecycle

An object's lifecycle is broader than its storage call. It includes creation, publication, consumption, retention, replacement, and deletion.

Document which system initiates each transition and which system verifies completion. This prevents abandoned objects and dangling database references.

## Related guidance

- [Quickstart](./quickstart)
- [Security](./security)
- [Reliability](./reliability)
