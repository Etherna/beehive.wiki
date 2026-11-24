This page covers the Bee compatible API Beehive serves to Swarm clients, and where it differs from Bee.

The same routes are served twice: at the root (OpenAPI document `/openapi/swarm.json`) and under `/v1`
(`/openapi/swarmv1.json`), so a client of Bee's API works against Beehive by changing only the base URL.
The Beehive extensions under `/ev1` are served at the root only. A route of Bee's API not listed here
doesn't exist in Beehive and answers `404` with an empty body.

## Routes

| Area | Routes | Notes |
|------|--------|-------|
| Bytes | `POST /bytes`, `GET` and `HEAD /bytes/{reference}` | |
| Files and collections | `POST /bzz`, `GET` and `HEAD /bzz/{reference}/{path}` | |
| Chunks | `POST /chunks`, `GET` and `HEAD /chunks/{hash}` | |
| Single owner chunks | `POST /soc/{owner}/{id}?sig=…`, `GET /soc/{owner}/{id}` | |
| Feeds | `POST /feeds/{owner}/{topic}`, `GET /feeds/{owner}/{topic}` | |
| Pins | `GET /pins`, `GET /pins/check`, `GET`, `POST` and `DELETE /pins/{reference}` | See [[Pins]]. |
| Postage batches | `POST /stamps/{amount}/{depth}`, `GET /stamps`, `GET /stamps/{batchId}`, `GET /stamps/{batchId}/buckets`, `PATCH /stamps/topup/{batchId}/{amount}`, `PATCH /stamps/dilute/{batchId}/{depth}`, `GET /batches` | See [[Postage batches]]. |
| Status | `GET /health`, `GET /readiness`, `GET /node`, `GET /chainstate` | See below. |

Uploads take Bee's headers: `Swarm-Postage-Batch-Id`, `Swarm-Pin`, `Swarm-Encrypt`,
`Swarm-Redundancy-Level`, and on `/bzz` `Swarm-Collection`, `Swarm-Index-Document`,
`Swarm-Error-Document`. `POST /chunks` and `POST /soc` accept a presigned `Swarm-Postage-Stamp` in place
of the batch id. Downloads take `Swarm-Redundancy-Strategy` and `Swarm-Redundancy-Fallback-Mode`, and on
`/bytes` and `/bzz` `Swarm-Redundancy-Level`; feeds and single owner chunks take
`Swarm-Only-Root-Chunk`.

## Differences from Bee

- **The data is Beehive's.** An upload stores its chunks in Beehive's database and answers before the
  chunks reach a node; a download is served from the database first. See [[Chunks and storage]].
- **Status routes.** `GET /health` and `GET /readiness` answer `ok` and `ready` as long as Beehive itself
  answers, whatever the state of the nodes; their `version` is Beehive's, their `apiVersion`
  `beehive-0.0.0`. `GET /node` answers a fixed `{"beeMode":"full","chequebookEnabled":true,"swapEnabled":true}`.
  `GET /chainstate` answers the chain state the heartbeat read last from an alive node, `404` before the
  first one.
- **Pins check.** `GET /pins/check` also brings each pin it checks to what it finds. See [[Pins]].
- **Status codes Bee doesn't use.** `422` for stored data that is not well formed, `423` for a resource
  locked by another operation, `503` and `504` for a node failing or not answering in time. See
  [[Errors and status codes]].
- **Request size.** Upload bodies have no size limit, except `POST /chunks` (one single owner chunk at
  most), `POST /soc` (one chunk of data) and the bulk upload (100 MB).

## Beehive extensions

| Route | Content |
|-------|---------|
| `Swarm-Compact-Level` header | On `POST /bytes`, `/bzz`, `/feeds`: a level above `0` enables chunk compaction, which holds the postage batch alone during the upload (see [[Postage batches]]). Default `0`. |
| `POST /ev1/chunks/bulk-upload` | Uploads many chunks in one request, see below. `POST /chunks/bulk-upload` is the same route, deprecated. |
| `GET /ev1/pins`, `GET` and `POST /ev1/pins/{reference}` | Pins with their full state, and pinning in background. See [[Pins]]. |
| `dry` query | On `GET /pins/check`: `true` makes the check write nothing. See [[Pins]]. Default `false`. |

### Bulk upload

The body of `POST /ev1/chunks/bulk-upload` (header `Swarm-Postage-Batch-Id`, content type
`application/octet-stream`) is a sequence of chunks, each one as:

| Bytes | Content |
|-------|---------|
| 2 | Length of the chunk, little-endian unsigned integer |
| length | The chunk: 8 bytes of span, then its data |
| 32 | The chunk's hash |

Beehive hashes every chunk and answers `400` when a hash doesn't match, `201` with an empty body when all
the chunks are stored. The chunks are stamped and queued for the push like those of any other upload;
the bulk upload takes no pin.
