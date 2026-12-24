This page covers how Beehive buys, tracks and uses postage batches.

## Buying a batch

`POST /stamps/{amount}/{depth}` buys a batch as Bee does (query `label`, headers `Immutable`,
`Gas-Price`, `Gas-Limit`), on the next alive node, not isolated, with batch creation enabled, in turn
(see [[Bee nodes]]):

```bash
curl -X POST http://beehive:1633/stamps/100000000/20
# 201 {"batchID":"6c83ca1b…","txHash":"0x…"}
```

Beehive records the batch with the node it was bought on, its **owner**, its depth and whether it is
immutable. With no such node the purchase answers `503`
(`No node can create the batch: every node is not alive, isolated, or not enabled to create batches`).

Beehive knows only the batches bought through it: a batch bought directly on a node is not found on
`GET /stamps/{batchId}`, and uploads on it are refused.

## The owner node

Every operation on a batch goes to its owner node:

- the check that the batch accepts an upload, before anything is stored;
- the chunk push (see [[Chunks and storage]]);
- `PATCH /stamps/topup/{batchId}/{amount}` and `PATCH /stamps/dilute/{batchId}/{depth}`.

When the owner node is removed from Beehive (`DELETE /nodes/{id}`), its batches stay recorded but can't
be used: `GET /stamps/{batchId}` answers `404`, uploads, top-ups and dilutions answer `503`. A batch
refers to its owner by the node's id in Beehive, and registering the same node again gives it a new id:
the batches of a removed node stay unusable.

> **Warning**
> Remove a node only when nobody will upload on its batches again.

## Uploads on a batch

Before storing anything, an upload checks the batch on its owner node:

| Outcome | Status |
|---------|--------|
| The batch is unknown to Beehive, or the owner node doesn't find it | `404` `batch with id not found` |
| The owner node reports the batch as not usable yet | `422` `batch not usable yet or does not exist` |
| The owner node is not registered, not alive, or fails the call | `503` with the reason |

Beehive then stamps each chunk of the upload, keeping the stamps (`postageStamps` collection) and the
counter of every bucket of the batch, so that the batch's capacity is accounted across all the uploads
through Beehive. The owner node receives the chunks afterwards, with the batch id, through the push.

An upload counts its chunks in the buckets first, then writes their stamps in groups of 5,000. An upload
that fails while writing them leaves the buckets counting slots that have no stamp: the batch counts
them as used. Uploaded again, the content keeps the stamps it has, and takes a new slot only for the
chunks left without one.

Uploads on the same batch run together, except an upload with chunk compaction, which needs the batch
alone: it is refused with `423` while another upload on the batch runs, and while it runs the others are
refused the same way. A chunk that uploads running together have in common is stamped once: every one of
those uploads succeeds, and the bucket of the chunk counts one slot for it once they have ended.

## Reading the batches

| Route | Source |
|-------|--------|
| `GET /stamps` | The batches every alive node reports as its own, batches bought outside Beehive included. For a node not alive or not answering, its batches as recorded in Beehive, with an `error` carrying the node's reason. |
| `GET /stamps/{batchId}` | The batch as its owner node reports it. With the owner not alive or not answering, the batch as recorded in Beehive (depth, immutability, utilization from the buckets, `usable` false), with an `error` carrying the reason; the values Beehive doesn't record (`amount`, `batchTTL`, `blockNumber`, `exists`) are left out of the JSON. |
| `GET /stamps/{batchId}/buckets` | The buckets as Beehive counts them. |
| `GET /batches` | The valid batches of the whole network, from the next alive node, in turn. With no alive node, `503` (`No node can read the batches: every node is not alive`). |
