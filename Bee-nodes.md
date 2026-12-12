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
3. it reads the node's network (`GET /status`): its connected peers, whether its peers can reach it,
   whether it is warming up, its storage radius;
4. it reads the chain state from one alive node.

`GET /nodes` answers what the last heartbeat found:

```json
{
  "id": "6aff1baf9c77440a2a582a10",
  "connectedPeers": null,
  "connectionString": "http://bee-node-1:1633/",
  "errors": ["Exception invoking node API"],
  "ethereumAddress": null,
  "heartbeatTimeStamp": "2026-11-19T15:54:23.1444115Z",
  "isAlive": false,
  "isBatchCreationEnabled": true,
  "isIsolated": true,
  "isReachable": null,
  "isWarmingUp": null,
  "overlayAddress": null,
  "pssPublicKey": null,
  "publicKey": null,
  "storageRadius": null
}
```

The addresses stay `null` until the node has been alive once, the network values while the node doesn't
answer its status. A node that was never reached reads as not alive. The status lives in the memory of
each instance: two instances can report different statuses for the same node between their heartbeats.
The [[Admin dashboards]] page `/admin/nodes` shows the same status, and registers, updates and removes
nodes; the [[Metrics]] export it to Prometheus.

## Isolated nodes

A node is **isolated** (`isIsolated`) when it can't be told in the network:

- it is connected to fewer peers than `BeeNodes:MinConnectedPeers` (default 5, see [[Configuration]]);
- its peers can't reach it;
- it doesn't answer its status, or it is not alive.

A node never read is isolated at its first heartbeat that finds one of them, a node read in the network
at two heartbeats in a row; the first heartbeat that finds it in the network clears it. No chunk push and
no postage batch purchase reaches an isolated node: Bee keeps a chunk it can't push to any peer in its
own store, as synced, and never pushes it again. The chunks pushed to the node shortly before it was
found isolated go back to the queue (see [[Chunks and storage]]). Its other uses don't change: an
isolated node that answers is read like any alive node. The transitions are logged, see [[Logging]].

## Which node does what

| Operation | Node |
|-----------|------|
| Buying a postage batch | The next alive node, not isolated, with batch creation enabled, in turn. |
| Uploads, top-ups, dilutions, the chunk push | The **owner** of the postage batch: the node it was bought on. The push waits while the owner is isolated. |
| Reading a chunk Beehive doesn't hold | The alive node whose overlay address is nearest to the chunk. |
| Chain state | The next alive node, in turn. |
| Recurring maintenance (cashout, chequebook, funding) | Every registered node. |

Apart from the heartbeat and the recurring maintenance, no operation calls a node that is not alive: the
operation fails or waits as described on the page of its subject.

## The dev node

With `DevNode:Enabled` (see [[Configuration]]) and no node registered, Beehive uses an emulated node
that lives in the instance's memory: it sells postage batches, accepts the chunk push and keeps what it
receives until the instance stops. It answers its status as a node in the network, so it is never
isolated. It disappears as soon as a node is registered, and comes back when the
last one is removed. It is meant for development.
