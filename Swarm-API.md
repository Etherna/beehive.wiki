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
| Status | `GET /health`, `GET /readiness`, `GET /node`, `GET /chainstate` | See [Health and readiness](#health-and-readiness) and the differences below. |

Uploads take Bee's headers: `Swarm-Postage-Batch-Id`, `Swarm-Pin`, `Swarm-Encrypt`,
`Swarm-Redundancy-Level`, and on `/bzz` `Swarm-Collection`, `Swarm-Index-Document`,
`Swarm-Error-Document`. `POST /chunks` and `POST /soc` accept a presigned `Swarm-Postage-Stamp` in place
of the batch id. Downloads take `Swarm-Redundancy-Strategy` and `Swarm-Redundancy-Fallback-Mode`, and on
`/bytes` and `/bzz` `Swarm-Redundancy-Level`; feeds and single owner chunks take
`Swarm-Only-Root-Chunk`.

## Collections

`POST /bzz` uploads a single file, or a collection of files served by their paths under one reference.
The content type of the request and `Swarm-Collection` tell which:

| `Content-Type` | `Swarm-Collection` | Upload |
|----------------|--------------------|--------|
| `multipart/form-data` | Any value, or absent | A collection: the files of the form. |
| `application/x-tar` | `true` | A collection: the files of the archive. |
| Any other | `true` | None: `400`. |
| Any other than `multipart/form-data` | `false` or absent | A single file: the body, with the content type of the request and the `name` of the query. |

- The media type is compared without its parameters and in any case: `application/x-tar; charset=binary`
  is a tar.
- The path of a file of a form is the `filename` of its part, or the `name` of the part when the part has
  no `filename`. Both can hold directories.
- A form whose content type has no `boundary`, that ends before its closing boundary, or that is
  written with another boundary than the one of its content type, answers `400`.
- The content type of a file of a collection comes from the extension of its path.

```bash
curl -X POST http://beehive.example:1633/bzz \
  -H "Swarm-Postage-Batch-Id: <batch id>" \
  -F "file=@index.html" \
  -F "file=@img/logo.png;filename=img/logo.png"
```

This request answers `201` with the reference of a collection serving `index.html` and `img/logo.png`.
A tar of the same two files, sent with `Swarm-Collection: true`, answers the same reference.

## Entity tags

A download answers an `ETag`, the reference of the content it serves, quoted, as Bee does:

| Route | `ETag` |
|-------|--------|
| `GET` and `HEAD /bytes/{reference}` | The reference, its encryption key included. |
| `GET` and `HEAD /bzz/{reference}/{path}` | The reference of the file served, not the one of the manifest. |
| `GET /feeds/{owner}/{topic}`, `GET /soc/{owner}/{id}` | The reference of the wrapped content. None with `Swarm-Only-Root-Chunk`. |
| `POST /bzz` | The reference uploaded, on the `201`. |

On a download, `If-None-Match` matching the tag answers `304`, `If-Match` not matching it answers `412`,
and `Range` with `If-Range` serves the range only when `If-Range` matches the tag, the whole content
otherwise. A `HEAD` answers the status and the headers of the `GET`, without the body.

## Health and readiness

`GET /health` and `GET /readiness` answer the body of a Bee node, `status`, `version` and `apiVersion`,
for the state of the Beehive instance that answers.

| Route | Answer | When |
|-------|--------|------|
| `GET /health` | `200`, `status` `ok` | Always: an instance that answers is alive. |
| `GET /readiness` | `200`, `status` `ready` | The instance can serve. |
| `GET /readiness` | `400`, `status` `notReady` | No node was alive at the last heartbeat of the instance (see [[Bee nodes]]), the instance is running a database migration (see [[Document migrations]]), or MongoDB doesn't answer a `ping` within 2 seconds. |

- The `400` carries the same body as the `200`, not the error body of [[Errors and status codes]].
- With no node alive Beehive can't push chunks, buy postage batches or read what its database doesn't
  hold. An isolated node that answers its heartbeat is alive. `GET /nodes` answers the state of each
  node (see [[Management API]]).
- An instance that is stopping refuses new connections: neither route answers for it.

| Property | Content |
|----------|---------|
| `version` | `beehive-` followed by the version of the release in three parts. A Bee node answers the version of its build with no prefix: the prefix tells a Beehive from a Bee node. |
| `apiVersion` | The version of Bee's API definition that Beehive follows: `8.2.1`, the definition of Bee 2.8.3. |

## Differences from Bee

- **The data is Beehive's.** An upload stores its chunks in Beehive's database and answers before the
  chunks reach a node; a download is served from the database first. See [[Chunks and storage]].
- **Status routes.** `GET /health` and `GET /readiness` answer for the Beehive instance, not for a node:
  `/health` never answers `nok`, and `version` carries the `beehive-` prefix (see
  [Health and readiness](#health-and-readiness)). `GET /node` answers a fixed
  `{"beeMode":"full","chequebookEnabled":true,"swapEnabled":true}`.
  `GET /chainstate` answers the chain state the heartbeat read last from an alive node, `404` before the
  first one.
- **Pins check.** `GET /pins/check` also brings each pin it checks to what it finds. See [[Pins]].
- **Feeds on `/bzz`.** A `/bzz` read resolved through a feed answers the `ETag` of the file the current
  update leads to, where Bee answers none. The response, the `404` of a path the update doesn't
  hold included, keeps `Cache-Control: no-store`: no cache stores it, and the tag changes with the
  update.
- **Collections from a form.** Bee keeps the last segment of the `filename` of a part only, and takes a
  path with directories from the `name` of a part without `filename`; Beehive keeps the directories of a
  `filename` too. Bee stores the `Content-Type` of a part as the content type of its file; Beehive takes
  it from the extension of the path, as both do for a tar. See [Collections](#collections).
- **Error document.** A path a website doesn't hold, served with its error document, answers `404`, where
  Bee answers `200`, with no `ETag` and no range: the error document comes whole.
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
