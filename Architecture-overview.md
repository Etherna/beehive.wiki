This page shows the parts of a Beehive deployment and what each one does with a request.

```mermaid
flowchart LR
    client[Swarm clients] -->|Swarm API| beehive
    operator[Operators] -->|management API, dashboards| beehive
    subgraph beehive[Beehive instance]
        api[APIs]
        heartbeat[Node heartbeat]
        push[Chunk push]
        jobs[Hangfire jobs]
    end
    beehive --> appdb[(MongoDB<br/>application db)]
    jobs --> jobsdb[(MongoDB<br/>Hangfire db)]
    beehive --> nodes[Bee nodes]
```

## Components

| Component | Role |
|-----------|------|
| **Swarm API** | The Bee API surface clients use: Beehive answers it from its database and from the nodes. See [[Chunks and storage]], [[Pins]], [[Postage batches]]. |
| **Management API** | Registers the Bee nodes and imports the contents pinned on them. See [[Bee nodes]]. |
| **Application database** | Nodes, chunks, pins, postage batches with their stamps, the queue of the chunks to push. |
| **Hangfire** | Runs the background jobs on its own database: the recurring node maintenance, the pins processed in background, the imports, the database maintenance. |
| **Node heartbeat** | Asks every registered node for its health and its network every 10 seconds. See [[Bee nodes]]. |
| **Chunk push** | Sends the uploaded chunks to the node owning their postage batch. See [[Chunks and storage]]. |

## What happens to a request

- **Upload** (`POST /bytes`, `/bzz`, `/chunks`, `/soc`, `/feeds`): Beehive checks the postage batch on its
  owner node, splits the content into chunks, stores them in its database, records their stamps on the
  batch and queues them for the push. The client gets the reference as soon as the chunks are stored;
  the owner node receives them afterwards.
- **Download** (`GET /bytes`, `/bzz`, `/chunks`, `/soc`, `/feeds`): Beehive reads the chunks from its
  database, and asks the nodes for the ones it doesn't hold, saving what they serve.
- **Pin** (`POST /pins/{reference}`): Beehive collects every chunk of the content in its database and
  marks them with the pin.
- **Postage batch purchase** (`POST /stamps/{amount}/{depth}`): Beehive buys the batch on one of the
  nodes and remembers that node as the batch's owner.

## Several instances

Several Beehive instances can share the same two databases. They share everything that lives there:
nodes, chunks, pins, postage batches, the push queue, the background jobs (each job runs on one
instance), and the locks the instances take on a postage batch, a pin or an import before working on
it.

Each instance keeps in its own memory:

- the live status of the nodes, refreshed by its own heartbeat;
- the postage batches whose push it postponed because their owner node didn't answer;
- its round of the postage batches to push (see [[Chunks and storage]]);
- the wake-up of its push by the uploads it received: the chunks queued through another instance wait
  for its next pass (see [[Chunks and storage]]);
- the emulated dev node, when enabled.

A load balancer in front of the instances needs no session affinity for the pages at `/admin/nodes`,
`/admin/pins` and `/admin/chunks-migration`, nor for the actions of `/admin/db`: a page served by an
instance can send its forms to another one.
