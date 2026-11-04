---
title: Fabric Storage documentation
description: Durable object storage for applications built on Fabric, with guides for planning an integration and the Storage API reference.
icon: i-tabler-database
navigation: false
---

Fabric Storage keeps the object bytes for applications built on Fabric. Your database keeps the business state and authorization; Fabric Storage owns the bytes and their metadata, inside a namespace owned by one organization.

| Page                                                     | Read it for                                  |
| -------------------------------------------------------- | -------------------------------------------- |
| [Overview](/fabric/storage/guides/overview)              | the storage model and its boundaries         |
| [Quickstart](/fabric/storage/guides/quickstart)          | the integration plan and the write path      |
| [Core concepts](/fabric/storage/guides/concepts)         | objects, namespaces, keys and metadata       |
| [Security](/fabric/storage/guides/security)              | authorization, uploads, downloads, deletion  |
| [Reliability](/fabric/storage/guides/reliability)        | retries, reconciliation and recovery         |
| [Storage API](/fabric/storage/api)                       | operations, authentication, errors, versions |

::audience{for="agents"}

## Instructions for coding agents

Read the pages in the order above when designing an integration. For Fabric pages outside this skill, such as Fabric Compute, use the [documentation MCP server](/mcp) or [`llms.txt`](/llms.txt).

- Take endpoints, quotas, regions and retention guarantees only from the Storage API page. The guides state none of them; do not invent them.
- Keep credentials on the server. Never put them in browser or mobile code, client-visible configuration, examples or logs.
- Follow the quickstart's write path: authorize, create the record in `uploading` state, validate size and media type, write with a stable request identity, record the result, and move the record to `ready` only after verification. Mark an uncertain outcome for reconciliation instead of retrying forever.
- Authorize a read against the application record. Never forward a caller-supplied object identifier to storage. Treat deletion as a `deleting` state retried in the background until storage confirms it.
- Retry only what an operation's contract allows, as Reliability classifies it, with bounded attempts, backoff and jitter. Never retry authorization, validation, missing-ownership or permanent quota errors. Reconcile a timed-out write before repeating it.
- Before release, work through the Security review checklist, the Reliability production checklist and the quickstart's verification cases. At minimum, cross-organization access fails closed, oversized or invalid payloads fail before storage work, a timeout leaves a reconcilable state, and no log or error carries object contents or credentials.
::
