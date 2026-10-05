# Quickstart

This quickstart turns a storage requirement into a reviewable integration plan. It does not invent environment-specific endpoints or credentials. Use the current service reference for those values.

## Prerequisites

Before writing code, identify:

- The organization that owns each object.
- The application record that references the object.
- The maximum expected payload size and accepted media types.
- The retention and deletion requirements.
- The identity used by the server-side workload.
- The observable signal that proves an upload completed.

::docs-callout{type="warning" title="Keep credentials server-side"}
Do not place platform credentials in browser code, mobile applications, documentation examples, or client-visible configuration. Route privileged storage operations through an authorized server boundary.
::

## Define the namespace

Choose a namespace that represents one stable ownership boundary. Keep environment separation explicit so development data can never collide with production data.

A useful namespace plan records:

| Field | Example purpose |
| --- | --- |
| Owner | Organization or service account that controls the data |
| Environment | Development, staging, or production |
| Data class | Artifact, export, document, media, or archive |
| Retention | Deletion trigger and required retention window |

Avoid encoding mutable display names in identifiers. Prefer stable platform IDs.

## Define the object record

Store enough application metadata to verify and repair object state:

```ts
interface StoredObjectRecord {
  organizationId: string
  objectId: string
  lifecycle: 'uploading' | 'ready' | 'deleting' | 'failed'
  mediaType: string
  size: number
  checksum?: string
  createdAt: string
}
```

The application record is the source of truth for business state. The object identifier points to durable bytes.

## Implement the write transition

A safe write path follows these steps:

1. Authorize the caller for the owning organization.
2. Create an application record in `uploading` state.
3. Validate payload bounds before transferring bytes.
4. Perform the storage write with a stable request identity when supported.
5. Record the returned identifier, size, checksum, and media type.
6. Move the application record to `ready` only after verification.
7. Mark uncertain outcomes for reconciliation rather than silently retrying forever.

## Read objects safely

Authorize every read against the application record before resolving object bytes. Do not accept an arbitrary object identifier from a caller and forward it directly to storage.

For browser downloads, prefer a short-lived access mechanism supplied by an authorized server route. Keep response content type and disposition explicit.

## Verify the integration

Exercise these cases before release:

- A valid upload becomes readable by the owning organization.
- Another organization cannot read or mutate the object.
- Invalid media types and oversized payloads fail before storage work begins.
- A network timeout produces a reconcilable state instead of a duplicate write.
- Deletion removes access and advances the application lifecycle consistently.
- Logs and errors never include object contents or credentials.

## Continue

Read [Core concepts](./concepts) for identifier and metadata design, then apply the production controls in [Security](./security) and [Reliability](./reliability).
