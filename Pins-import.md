This page covers the import of the contents pinned on a Bee node into Beehive's own [[Pins]].

An import reads, for every content pinned on the node, the chunks Beehive doesn't hold, from that node
only, and pins the content in Beehive. Optionally it then unpins the content on the node. It is started
from the [[Management API]] or from the [[Admin dashboards]] page `/admin/pins-imports`.

## Starting an import

```bash
curl -X POST 'http://beehive:1633/nodes/<node id>/pins/imports?unpin=true' \
  -H 'Content-Type: application/json' \
  -d '{"references": ["<reference>"]}'
```

- Without a body, every content pinned on the node is imported; with `references`, only those.
- With `unpin=true`, a content is unpinned on the node once Beehive holds it in full with no invalid
  chunk, never before. Running an import again with `unpin=true` unpins the contents imported earlier.
- One import at a time per node: a second start answers `423` while one is pending or running.
- The import runs as a Hangfire job on the `pin_contents` queue. The answer, `202`, is the import record
  in state `Pending`.

To see beforehand what an import would read, `GET /nodes/{id}/pins/not-imported` answers the contents
pinned on the node that Beehive doesn't hold in full.

## Following an import

`GET /nodes/{id}/pins/imports` (or `GET /nodes/pins/imports` for every node) answers the import records:

| Field | Content |
|-------|---------|
| `state` | `Pending`, `Running`, `Completed` or `Failed`. |
| `totalPins` | The contents the import works on, known once it runs. |
| `importedPins`, `skippedPins`, `failedPins`, `unpinnedPins` | The counters: pinned by this import, already pinned in Beehive, failed, unpinned on the node. |
| `error` | Why a failed import failed. |
| `jobId` | The Hangfire job running it. |

`GET /nodes/{id}/pins/imports/{importId}/pins` answers one record per content:

| Field | Content |
|-------|---------|
| `outcome` | `Imported`, `AlreadyPinned` or `Failed`. |
| `pinnedChunks`, `missingChunks`, `invalidChunks` | The chunks pinned, the chunks the node didn't serve, the chunks it served invalid; when the check after the pinning fails, the chunks it counts missing and invalid in the database. |
| `failureReason` | Why the content failed. |
| `unpinnedByImport`, `unpinFailureReason` | Whether this import unpinned the content on the node, and why not when it tried. |
| `isOnNode` | Whether the content is pinned on the node now, asked to the node; `null` when the node can't answer. |

## How it behaves

- **A content already pinned** in Beehive, its pin in state `Succeeded`, is checked first (see
  [[Pins]]): found with no chunk missing or invalid, it is skipped and counted in `skippedPins`;
  otherwise its pin goes back to `Incomplete` and the content is imported again.
- **A content locked** by another operation is postponed, and tried again once at the end of the run;
  still locked then, it fails with the lock as reason.
- **A content pinned** counts as imported only when every chunk met carries the pin in the database
  and the check of the content then finds no chunk missing or invalid; otherwise it fails with its
  missing and invalid chunks, and `failureReason` tells whether they are missing on the node or in
  Beehive after the import.
- **An interrupted run** (shutdown, or the job taken over by another instance) leaves the import
  running, and the job starts it again from its first pin.
- **A job that disappears** (deleted from the Hangfire dashboard, or failed) fails the import: the next
  read of the import, from the API or the admin page, reports it failed.
- **A failed import is never retried** automatically: start a new one.

## Cleaning up

`DELETE /nodes/{id}/pins/imports` deletes the finished imports of a node with their records: `failed=true`
the failed ones only, `failed=false` the completed ones only, no filter both. A running import is never
deleted.
