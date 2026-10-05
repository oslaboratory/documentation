# Security

Storage security starts at the application authorization boundary. Infrastructure credentials prove workload identity; they do not replace user and organization authorization.

## Enforce organization ownership

Resolve the owning organization from trusted application state. Bind every create, read, update, and delete operation to that organization before calling storage.

Use deny-by-default checks. If ownership cannot be established authoritatively, stop the operation.

## Apply least privilege

Give each workload only the capabilities it needs for its namespaces and operations. Separate administrative maintenance from normal application traffic.

Rotate credentials through the platform secret mechanism. Never write them to source files, generated client bundles, logs, telemetry, or documentation examples.

## Validate uploads

Validate at the earliest trusted boundary:

- Enforce byte-size limits before and during transfer.
- Allow only media types the application can safely process.
- Do not trust filenames or client-provided metadata.
- Scan or quarantine untrusted content when the product workflow requires it.
- Verify checksums when content integrity matters.

A declared media type is not proof of content format.

## Protect downloads

Authorize before resolving any object. Set response headers explicitly and avoid inline rendering for formats that could execute active content in the application origin.

Short-lived download access should be scoped to one object and expire quickly. Do not expose reusable infrastructure credentials.

## Limit data exposure

Classify stored content and metadata. Apply the minimum retention needed for the product requirement and legal obligations.

Do not include object bodies or sensitive metadata in error messages. Operational logs should use stable object and request identifiers instead.

## Handle deletion carefully

Deletion must respect retention requirements and ownership. Prevent callers from deleting objects through guessed identifiers or stale references.

For workflows requiring delayed deletion, mark the application record first, revoke user access, perform storage deletion, and retain an auditable completion state.

## Security review checklist

- Every operation performs authoritative organization authorization.
- Browser code never receives platform storage credentials.
- Payload size and content constraints are enforced.
- Logs omit contents, secrets, and unsafe metadata.
- Download responses cannot execute untrusted active content on the application origin.
- Deletion and retention behavior is documented and tested.
- Cross-organization access tests fail closed.
