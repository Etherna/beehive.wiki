This page covers where Beehive keeps the chunks, how it sends the uploaded ones to the nodes, and how it
serves a read.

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
document to carry the pin, and the pinning counts it as missing.

## Push to the owner node

Every chunk an upload stores is also queued (`chunkPushQueue` collection) for its postage batch. With
`PushChunks:Enabled` (default, see [[Configuration]]), each instance works the queue every 5 seconds: it
picks a batch with chunks waiting, takes its push lock, so that one instance at a time pushes a batch,
and sends the chunks one by one to the batch's owner node with the batch id (see [[Postage batches]]). A
chunk the node accepts leaves the queue.

| Outcome of a push | Effect |
|-------------------|--------|
| The node accepts the chunk | The chunk leaves the queue. |
| The chunk alone fails: Beehive can't read it, or the node refuses it with a `4xx` other than `404` | One failed attempt is counted on the chunk, which is tried again a minute later. After 100 failed attempts it is abandoned: logged at Error (`ChunkPushAbandoned`) and left in the queue, never tried again. |
| The node can't take chunks: not registered, not alive, not answering, or answering `5xx` | The whole batch is postponed by a minute on this instance; no attempt is counted, however long the node stays away. |
| The node answers `404` (the batch is gone) | Every chunk of the batch waiting in the queue is abandoned. |

An uploaded content is therefore readable through Beehive as soon as the upload answers, and reaches
the network once its owner node has received its chunks and pushed them on.

## Reads

A read (`GET /bytes`, `/bzz`, `/chunks`, `/soc`, `/feeds`) looks for each chunk in this order:

1. the `swarmChunks` collection, then the `chunks` collection, then the GridFS bucket;
2. a node: for a single chunk, the alive node whose overlay address is nearest to it; for a batch of
   chunks, the alive nodes, each asked the chunks nearest to it.

What a node serves is saved in `swarmChunks` at once, so the next read finds it in the database.

A node not having a chunk is final: Bee's `GET /chunks/{hash}` already looks for it on the network, so
another node would only repeat that search, and Beehive asks no other node. The read answers `404`,
naming the missing chunks when the content is a tree. A node that fails the call (an error status, a
refused connection) makes the read answer `503` with the node's reason, a node that doesn't answer in
time `504`, never a misleading `404`.
