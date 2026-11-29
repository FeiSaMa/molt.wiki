# Architecture

molt provides local state transactions and versioned agent workspaces. Its
current implementation has a Python CLI and client connected over a Unix
socket to a Rust kernel.

## Component roles

- The **Rust kernel** stores opaque content-addressed objects and commits
  transactions to a durable log. It does not run an agent or interpret business
  state.
- The **Python CLI and client** manage project files, versions, and calls to
  the kernel.
- A **pinned project export** gives a job a stable tree of files to read and a
  snapshot identifier to store with its result.

## Transaction behavior

The kernel follows a single-writer model. Request IDs make retries
idempotent, and the durable log defines the commit point. If a caller loses the
response, it can query or recover the result using the original request ID.
An unknown outcome must not be retried with a new ID until it has been
resolved.

Local transaction guarantees end at the local state boundary. They do not
guarantee that an external service performed a business action exactly once,
and local rollback cannot cancel such an action.

## Audit and evidence

Audit records and local hash chains help trace local state changes. They do not
prove that an agent, model, or external tool told the truth, and they are not a
claim of tamper-proof storage. Keep credentials and sensitive source material
out of model inputs, repository history, and unnecessary evidence.

See the repository's [architecture guide](https://github.com/FeiSaMa/molt/blob/main/docs/architecture.md)
and [architecture decision records](https://github.com/FeiSaMa/molt/tree/main/docs/decisions)
for implementation details and contract history.
