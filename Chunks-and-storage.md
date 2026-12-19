This page covers where Beehive keeps the chunks, how the chunks of the older stores are migrated, how
it sends the uploaded ones to the nodes, and how it serves a read.

## Storage

Every chunk Beehive writes is a document of the `swarmChunks` collection of the application database,
keyed by the chunk's hash, with the pins it belongs to (see [[Pins]]). A chunk is stored there once: an
upload of chunks already in `swarmChunks` stores none of them again, and adds its pin, when it has one,
to their documents. Beehive deletes no chunk: removing a pin removes it from its chunks, which stay in the
database.

Two stores of older versions are read, and never written by an upload or a read: the `chunks`
collection, and before it the GridFS bucket `chunks` (`chunks.files`, `chunks.chunks`). A chunk read from
them is not copied into `swarmChunks`. Pinning a content adds the pin to the chunk's document in the
`chunks` collection when the chunk is held only there; a chunk held only in the GridFS bucket has no
document to carry the pin, and the pinning counts it as missing. Their chunks reach `swarmChunks` through
a migration only.

## Migration of the older stores

A migration moves the chunks of the two older stores into `swarmChunks`: first the documents of the
`chunks` collection, with their pins, then the files of the GridFS bucket. It is started by hand, from
the [[Management API]] or from the [[Admin dashboards]] page `/admin/chunks-migration`, and runs as a
Hangfire job on the `db_maintenance` queue (see [[Background tasks]]).

```bash
curl -X POST 'http://beehive:1633/deprecated-chunks/migrations'
```

- The answer, `202`, is the migration record in state `Pending`. One migration runs at a time across
  the instances sharing the databases: a second start answers `423` while one is pending or running.
- The chunks are moved 1000 at a time, and a moved chunk leaves its older store. `GET
  /deprecated-chunks` answers what is left, as estimated by the database
  (`{"legacyChunks":94213,"gridFsFiles":4}`: the documents of the collection, the files of the bucket).
  A new migration goes on with what the previous ones left.
- A moved chunk keeps its pins and the date it was stored. When `swarmChunks` holds the chunk already,
  its pins are added to the held chunk. A document that takes a pin while it is being moved is moved
  again, with that pin.
- `POST /deprecated-chunks/migrations/{id}/stop` asks a migration to stop: it ends, in state `Stopped`,
  once the 1000 chunks it is moving are moved.

### Verification of the chunks

Every chunk is verified before it is moved, as the kind of chunk its document says:

| Kind | Verified when |
|------|---------------|
| Content addressed chunk | Its payload hashes to the hash it is stored under. A file of the GridFS bucket is verified as this kind, against the hash in its name. |
| Single owner chunk | Its payload carries the identifier and the signature of the owner that give the hash it is stored under. |

A chunk that doesn't verify is not moved: it stays in its older store, is counted as failed and is
logged at Warning with the reason (`LegacyChunkMigrationFailed` for a document of the collection,
`GridFsChunkFileMigrationFailed` for a file of the bucket). A payload that is the chunk of its hash, but
of the other kind than the one its document says, is reported so and left in its store as well. The same
happens to a document that can't be read and to a file whose name is not a hash. Every new migration
reads again what the previous ones left.

### Following a migration

`GET /deprecated-chunks/migrations` answers the migrations, newest first:

| Field | Content |
|-------|---------|
| `state` | `Pending`, `Running`, `Completed`, `Stopped` or `Failed`. |
| `legacyChunks`, `gridFsFiles` | The counters of each store: `total` (the chunks in the store when the migration started, as estimated by the database, `null` until then), `read`, `inserted` (moved as new chunks), `merged` (held already in `swarmChunks`: their pins were added to the held chunk), `failed` (left in the store). |
| `error` | Why a failed migration failed. |
| `jobId` | The Hangfire job running it. |
| `creationDateTime`, `startedDateTime`, `stopRequestedDateTime`, `completedDateTime` | When it was asked, when its job started it, when a stop was asked, when it ended. |

- **An interrupted run** (shutdown, or the job taken over by another instance) leaves the migration
  running: the job starts it again on the chunks still in the older stores, with its counters from
  zero.
- **A failure of the job**, a write the database refuses for instance, ends the migration as `Failed`,
  logged at Error (`ChunksMigrationFailed`).
- **A job that disappears** (deleted from the Hangfire dashboard, or failed) fails the migration: the
  next read of the migrations, from the API or the admin page, reports it failed.
- **A failed migration is never retried** automatically: start a new one, which goes on with what is
  left.

## Push to the owner node

Every chunk an upload stores is also queued (`chunkPushQueue` collection) for its postage batch. With
`PushChunks:Enabled` (default, see [[Configuration]]), each instance works the queue as soon as an upload
it received queues chunks, and otherwise 5 seconds after its previous pass, which is how it finds the
chunks queued through another instance and the ones waiting for a retry. A pass goes on until no batch
it can push has chunks waiting. It sends a group of chunks of a batch at a time: it takes the push lock
of the batch, so that one instance at a time pushes a batch, and sends the group to the batch's owner
node with the batch id (see [[Postage batches]]), `PushChunks:Parallelism` chunks at the same time
(default 32, see [[Configuration]]). A group holds ten chunks for each one sent at the same time (320 by
default), read together: when they can't be, each is read alone (Warning
`PostageBatchPushesReadOneByOne`), so a chunk Beehive can't read fails alone.

An upload queues its chunks once it has stored them all and recorded their stamps (see
[[Postage batches]]), in groups of 5,000, and each group written wakes the push of the instance that
received the upload. An upload that fails while queueing them answers its error and leaves in the queue
the groups already written: those chunks are pushed like any other.

An upload that fails before queueing its chunks pushes none of them. An upload writes its chunks to the
database in groups of 5,000 (about 20 MB of content), the last group at the end of the content: one that
fails before its first group leaves no chunk there. The chunks an upload wrote before failing stay in the
database, without its pin (see [[Pins]]), and are pushed when an upload of the same content succeeds.

| Outcome of a push | Effect |
|-------------------|--------|
| The node accepts the chunk | The chunk is marked as pushed, and is not sent again. MongoDB deletes its entry between 60 and 120 seconds later. |
| The chunk alone fails: Beehive can't read it, or the node refuses it with a `4xx` other than `404` | One failed attempt is counted on the chunk, which is tried again a minute later. After 100 failed attempts it is abandoned: logged at Error (`ChunkPushAbandoned`) and left in the queue, never tried again. |
| The node can't take chunks: not registered, not alive, isolated (see [[Bee nodes]]), not answering, or answering `5xx` | The whole batch is postponed by a minute on this instance: the chunks already sent get their answer, the others of the group wait in the queue as they were. No attempt is counted, however long the node stays away. |
| The node answers `404` (the batch is gone) | Every chunk of the batch waiting in the queue is abandoned. |

An instance that stops while it pushes marks as pushed the chunks whose acceptance it received, and
leaves the others waiting in the queue: a chunk being sent at that moment is sent again later, also when
the node had accepted it.

An uploaded content is therefore readable through Beehive as soon as the upload answers, and reaches
the network once its owner node has received its chunks and pushed them on.

### Order of the pushes

- **The postage batches take turns, a group each**, in the order of their ids: after the last batch an
  instance starts again from the first. It reaches the chunks queued on a batch with nothing else
  waiting after one group at most of each other batch, whatever the size of the uploads on those
  batches.
- **No batch has priority over another**: neither the size of an upload nor the endpoint that received
  it changes the turn of its batch.
- **Within a batch the single owner chunks go first**, then the other chunks from the oldest. A feed
  update doesn't wait for the content queued before it on its batch, and can reach the network before
  that content does; a read through Beehive finds both in the database.
- **Each instance follows its own round.** A batch another instance is pushing is passed, and tried
  again at the next round.

### Chunks pushed to a node found isolated

A Bee node accepts a chunk also when it has no peer to pass it to, and keeps it in its own store. Beehive
therefore:

- stops sending the chunks of a batch as soon as its owner node is found isolated (see
  [[Bee nodes]]): the chunks already sent get their answer;
- every 5 seconds, puts back in the queue the pushed chunks of the batches owned by a node that is
  isolated, as long as MongoDB hasn't deleted their entries: the chunks pushed in the last 60 to 120
  seconds. Each time it logs a Warning with their number (`PostageBatchPushesRequeuedOnNodeIsolated`).

The chunks are sent again once the node is back in the network. The ones the node had passed on before
losing its peers are sent twice. Bee stamps a chunk again with the slot it already gave it on the same
batch, so the second push doesn't consume the batch.

> **Note**: the pushed entries are deleted by an index of the `chunkPushQueue` collection. While that
> index is missing (see [[Document migrations]]) they stay in the collection, and are not sent again.

## Reads

A read (`GET /bytes`, `/bzz`, `/chunks`, `/soc`, `/feeds`) looks for each chunk in this order:

1. the `swarmChunks` collection, then the `chunks` collection, then the GridFS bucket;
2. a node: for a single chunk, the alive node whose overlay address is nearest to it; for a batch of
   chunks, the alive nodes, each asked the chunks nearest to it.

What a node serves is saved in `swarmChunks` at once, so the next read finds it in the database.

A node not having a chunk is final: Bee's `GET /chunks/{hash}` already looks for it on the network, so
another node would only repeat that search, and Beehive asks no other node. The read answers `404`,
naming the missing chunks when the content is a tree.

A chunk whose read failed is not answered as missing. Unless the parities of the content make up for it,
the answer is the one of the failure:

| Condition | Answer |
|-----------|--------|
| The node fails the call: an error status, a refused connection | `503` with the node's reason |
| No alive node whose overlay address is known | `503` `No node can read the chunk: every node is not alive, or its overlay address is not known yet` |
| The node doesn't answer in time | `504` |

> **Note**: with a redundancy strategy, the default of the downloads, the SwarmSdk waits 30 seconds for
> each chunk below the first one of the tree, less than the time limit of the node's client. A node that
> doesn't answer by then is answered `404`, naming the chunk.
