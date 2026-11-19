This page covers how Beehive registers the Bee nodes, follows their status and chooses one for each
operation.

## Registering a node

A node is identified in Beehive by an id Beehive assigns, and described by two values:

| Field | Content |
|-------|---------|
| `connectionString` | URL of the node's API (`http://bee-node-1:1633/`). |
| `enableBatchCreation` | Whether Beehive buys new postage batches on this node. Default `true`. |

| Route | Effect |
|-------|--------|
| `POST /nodes` | Registers a node: `201`. Beehive doesn't call the node to register it. |
| `PUT /nodes/{id}` | Changes its URL or its batch creation flag. |
| `DELETE /nodes/{id}` | Removes it. The postage batches it owns stay in Beehive, unusable until a node owning them is registered again (see [[Postage batches]]). |
| `GET /nodes`, `GET /nodes/{id}` | The registered nodes with their live status. |

```bash
curl -X POST http://beehive:1633/nodes \
  -H 'Content-Type: application/json' \
  -d '{"connectionString":"http://bee-node-1:1633/","enableBatchCreation":true}'
```

Nodes can also be registered at the first start, on an empty database: see `SeedDb` on
[[Configuration]].

## Live status

Every 10 seconds each Beehive instance runs a heartbeat on every registered node, all in parallel; the
instance that registers, updates or removes a node runs one at once. The heartbeat also reloads the
registered nodes from the database, so the other instances pick up the change at their next round.

1. it calls the node's `GET /health` and `GET /readiness`: a node answering both successfully is
   **alive**, any other outcome (an error, a status other than ok, a call not completed within 5 seconds)
   makes it not alive, with the reason in `errors`;
2. the first time a node is alive, it reads its addresses (`GET /addresses`);
3. it reads the chain state from one alive node.

`GET /nodes` answers what the last heartbeat found:

```json
{
  "id": "6aff1baf9c77440a2a582a10",
  "connectionString": "http://bee-node-1:1633/",
  "errors": ["Exception invoking node API"],
  "ethereumAddress": null,
  "heartbeatTimeStamp": "2026-11-19T15:54:23.1444115Z",
  "isAlive": false,
  "isBatchCreationEnabled": true,
  "overlayAddress": null,
  "pssPublicKey": null,
  "publicKey": null
}
```

The addresses stay `null` until the node has been alive once. A node that was never reached reads as not
alive. The status lives in the memory of each instance: two instances can report different statuses for
the same node between their heartbeats.

## Which node does what

| Operation | Node |
|-----------|------|
| Buying a postage batch | The next alive node with batch creation enabled, in turn. |
| Uploads, top-ups, dilutions, the chunk push | The **owner** of the postage batch: the node it was bought on. |
| Reading a chunk Beehive doesn't hold | The alive node whose overlay address is nearest to the chunk. |
| Chain state | The next alive node, in turn. |
| Recurring maintenance (cashout, chequebook, funding) | Every registered node. |

Apart from the heartbeat and the recurring maintenance, no operation calls a node that is not alive: the
operation fails or waits as described on the page of its subject.

## The dev node

With `DevNode:Enabled` (see [[Configuration]]) and no node registered, Beehive uses an emulated node
that lives in the instance's memory: it sells postage batches, accepts the chunk push and keeps what it
receives until the instance stops. It disappears as soon as a node is registered, and comes back when the
last one is removed. It is meant for development.
