# Reliability

Reliable storage integrations assume that processes stop, networks time out, and dependent systems recover independently. Model uncertain outcomes explicitly instead of hiding them behind unlimited retries.

## Classify operations

Before retrying, determine whether an operation is:

- **Naturally idempotent**, such as reading one known object.
- **Idempotent with a stable request key**, where repeated writes resolve to one result.
- **Detectable**, where the client can query whether the original operation completed.
- **Unsafe to repeat**, where a retry can create duplicate or destructive state.

Retry only when the operation contract supports it.

## Bound retries

Use limited attempts, exponential backoff, and jitter for transient failures. Honor service retry guidance where available.

Do not retry authorization failures, invalid payloads, missing ownership, or permanent quota errors as though they were network faults.

## Reconcile uncertain writes

When a write times out after bytes may have reached storage:

1. Keep the application record in an intermediate state.
2. Preserve the stable request identifier or expected checksum.
3. Query or list state using an authoritative service operation.
4. Complete the application record if the write succeeded.
5. Retry only if the original operation is proven absent or safely idempotent.

This avoids duplicate objects and misleading success states.

## Detect integrity problems

Record expected size and checksum when supported by the workflow. Validate them after upload and before publishing high-value artifacts.

If verification fails, isolate the object and keep it unavailable to consumers until repaired or deleted.

## Design deletion recovery

Deletion can fail after user access has already been revoked. Maintain a `deleting` state and retry from background processing until storage confirms completion.

The application should distinguish an object that is inaccessible to users from one whose bytes have been physically removed.

## Observe the lifecycle

Useful operational signals include:

- Successful and failed operations by type and error class.
- Latency and payload size distributions.
- Records stuck in intermediate lifecycle states.
- Reconciliation attempts and outcomes.
- Integrity verification failures.
- Objects pending deletion beyond the expected window.

Telemetry must not include object bodies, credentials, or sensitive unrestricted metadata.

## Recovery exercises

Verify these scenarios before production:

- The process exits immediately after a successful storage write.
- The database write fails after storage succeeds.
- The network times out during upload.
- A retry receives the same request identifier.
- Storage is unavailable while deletion is pending.
- A consumer requests an object during replacement or deletion.

## Production checklist

- Every mutation has documented retry semantics.
- Intermediate lifecycle states have a repair owner.
- Background reconciliation is bounded and observable.
- Integrity data is recorded where required.
- Deletion completes asynchronously without restoring user access.
- Alerts focus on stuck state and sustained failures, not individual transient errors.
