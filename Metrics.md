This page covers the metrics Beehive exports to Prometheus, and what each one counts.

## Endpoint

`GET /metrics` answers the metrics in the Prometheus text format (`text/plain; version=0.0.4`), on the
port of the API (`1633` in the container). Like every route it answers whoever reaches it: scrape it on
the private network, see [[Security]].

Every instance runs its own heartbeat of the nodes (see [[Bee nodes]]) and counts its own work: scrape
each instance on its own address, not through a load balancer, and aggregate the instances by node.

```bash
curl -s http://beehive:1633/metrics | grep '^beehive_node'
```

```text
beehive_node_alive{node="dev-node"} 1
beehive_node_batch_creation_enabled{node="dev-node"} 1
beehive_node_connected_peers{node="dev-node"} 100
beehive_node_isolated{node="dev-node"} 0
beehive_node_reachable{node="dev-node"} 1
beehive_node_warming_up{node="dev-node"} 0
beehive_node_heartbeat_failures_total{node="dev-node"} 0
```

Every metric of Beehive carries the label `node`, the id of the node as `GET /nodes` answers it
(`dev-node` for the dev node).

## Bee nodes

Read at every scrape from the last heartbeat of the instance:

| Metric | Value |
|--------|-------|
| `beehive_node_alive` | `1` when the node answered its last heartbeat healthy and ready. |
| `beehive_node_isolated` | `1` when the node is isolated: no chunk push and no postage batch purchase reach it. |
| `beehive_node_batch_creation_enabled` | `1` when Beehive buys postage batches on the node. |
| `beehive_node_connected_peers` | The peers the node is connected to, from its status. |
| `beehive_node_reachable` | `1` when the peers can dial the node, from its status. |
| `beehive_node_warming_up` | `1` while the node warms up, from its status. |

The last three have no sample while the node doesn't answer its status or the heartbeat. A node
removed from Beehive leaves these metrics. Until its first heartbeat, a node reads as not alive and not
isolated, as on `GET /nodes`.

## Counters

| Metric | Labels | Counts |
|--------|--------|--------|
| `beehive_node_heartbeat_failures_total` | `node` | The heartbeats the node didn't answer healthy and ready. |
| `beehive_push_chunks_total` | `node`, `result` | The chunks pushed to the owner node of their postage batch, by outcome (see [[Chunks and storage]]): `pushed`, the node accepted the chunk; `failed_404`, the node answered that the batch is gone; `failed_node`, the node didn't answer or answered `5xx`; `failed_other`, the chunk failed alone: Beehive couldn't read it, or the node refused it with a `4xx` other than `404`. |
| `beehive_push_chunks_abandoned_total` | `node` | The chunks abandoned in the queue: at their 100th failed attempt, and the chunks waiting for a batch the node reports gone. |
| `beehive_postage_batch_purchases_total` | `node`, `result` | The postage batch purchases (see [[Postage batches]]): `succeeded`, `failed` (the node failed the purchase), and `no_node` with an empty `node`, when no node could buy the batch. |
| `beehive_postage_batch_usable_check_failures_total` | `node`, `reason` | The uploads refused on their postage batch by its owner node: `not_found`, answered `404`; `not_usable`, answered `422`; `node_unavailable`, answered `503`: the node is not registered, not alive, or failed the check. |

The chunks pushed at the same time count an outcome each: a node failing while 6 chunks were on their
way counts 6 `failed_node`. A push not made, because the owner node is not registered, not alive or
isolated, counts nothing.

Every scrape exports the counters of every node of the instance from zero, so a rate over a counter
sees its first increment. The counters restart from zero when the instance restarts, as every
Prometheus counter.

## HTTP and runtime

Beside its own metrics, Beehive exports:

- the HTTP requests: `http_requests_received_total`, `http_request_duration_seconds` and
  `http_requests_in_progress`, labeled by `endpoint` (the route, as `/nodes`) and `method`, the first
  two also by the status `code`, which is `499` for an API request its client interrupted before the
  response started (see [[Errors and status codes]]);
- the metrics the prometheus-net library exports by default: the process (`process_*`), the .NET
  runtime (`dotnet_*`), the .NET meters of the process (`microsoft_*`, `system_*` and others) and the
  library itself (`prometheus_net_*`).
