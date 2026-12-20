This page covers the error bodies of the two APIs, the status codes Beehive answers and how it logs them.

## Error bodies

| API | Body | Example |
|-----|------|---------|
| [[Swarm API]] | Bee's status object | `{"code":404,"message":"Not found"}` |
| [[Management API]] | The message as a JSON string | `"Not found"` |

Both are `application/json`. A route that doesn't exist answers `404` with an empty body, on both.

## Status codes

| Status | When | Message |
|--------|------|---------|
| `400` | A malformed request: an invalid reference, hash or id, a missing required header, a bulk upload whose hash doesn't match. | `Bad request` |
| `401` | The database refused the access: a migration run from the database dashboard holds it exclusively. | `Unauthorized request` |
| `404` | Nothing found: an unknown node, pin or postage batch, a chunk neither the database nor the nodes hold. | `Not found`; for a content missing some chunks, the message names them; for a batch on upload, `batch with id not found` |
| `409` | A database write lost a conflict with a concurrent one after its retries: repeat the request. A check of the pins asked while an older store still holds chunks (see [[Pins]]). | `Concurrent write conflict, retry the request`; for the check, `the deprecated chunk stores are not empty: migrate their chunks first` |
| `422` | The postage batch is not usable yet, on upload; stored data that is not a well formed chunk, or a tree whose chunks don't agree, on download. | `batch not usable yet or does not exist`; for bad data, what is wrong and in which chunk |
| `423` | The resource is locked by another operation: a postage batch, a pin, a node with an import running, the check of the pins while a check of many pins is running. | `Locked` |
| `429` | A check of every pin asked while another check of many pins is running (see [[Pins]]). | `pin integrity check of all pins already running` |
| `503` | A node failed the call: an error status, a refused connection, not alive, not registered; or no node can serve the request: buy a postage batch, read the batches of the network, read a chunk Beehive doesn't hold. | The node's reason, or why no node can |
| `504` | A node didn't complete the call within the time its client allows. | The call and the time limit |
| `500` | A failure of Beehive itself. | `Internal server error` |

A node answering `404` is answered `404`: the content or the batch is not there, which is not a failure.

## Failures during a download

A download streams its body while it reads the chunks. A chunk missing or malformed found before the
first byte is sent is answered with its status as above. Found after the body started, the status is
already sent: the connection is aborted, so that the client sees a body cut short, and the failure
is logged at Warning at least, with the path.

## Requests abandoned by the client

A request interrupted by its client closing the connection (an upload cut short, a wait cancelled)
has no answer: it is logged at Debug, and the HTTP metrics count it with the code `499` when its
response had not started (see [[Metrics]]). A request that fails for another reason after its client
left is logged as any other error.

## Logging of the errors

Every error answered is logged with its exception: `500` at Error; `401`, `409`, `503` and `504` at
Warning; the other client errors at Debug. See [[Configuration]] for where the logs go.
