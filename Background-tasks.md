This page covers the work Beehive runs outside the requests: the Hangfire jobs, the chunk push and the
node heartbeat.

## Hangfire jobs

Jobs are stored in the Hangfire database and run by the Hangfire server of every instance, except in
the `Staging` environment, where no server starts (see [[Configuration]]). Each job runs on one
instance. The server works these queues: `domain_maintenance`, `db_maintenance`, `pin_contents`,
`node_maintenance`, `pin_checks`, `default`.

### Recurring jobs

Schedules are in UTC.

| Job id | Schedule | Queue | Work |
|--------|----------|-------|------|
| `cashoutAllNodesTask` | Daily, 05:00 | `node_maintenance` | Cashes out the cheques of the nodes' peers. Settings `CashoutCheques`. |
| `nodesChequebookMaintainerTask` | Daily, 05:15 | `node_maintenance` | Keeps the nodes' chequebook balance within limits. Settings `ChequebookLimits`, off by default. |
| `fundNodesTask` | Hourly, minute 5 | `node_maintenance` | Funds the nodes' addresses with BZZ and xDAI. Settings `FundNodes`, off by default. |
| `cleanupOldFailedTasksTask` | Daily, 00:00 | `db_maintenance` | Deletes the failed jobs older than 30 days. |

The settings are on [[Configuration]]. The cashout and the chequebook jobs call every registered node: a node
that fails a call is logged and left until the next run, and the job goes on with the other nodes.

### Jobs enqueued on demand

| Job | Queue | Enqueued by |
|-----|-------|-------------|
| Pin collection | `pin_contents` | `POST /ev1/pins/{reference}`, the admin page, or an upload with `Swarm-Pin` of a reference whose pin is not `Succeeded`, see [[Pins]] |
| Pins import of a node | `pin_contents` | `POST /nodes/{id}/pins/imports` or the admin page, see [[Pins import]] |
| Run of the pins check | `pin_checks` | `POST /pins/check/runs` or the admin page, see [[Pins]] |
| Migration of the chunks of the older stores | `db_maintenance` | `POST /deprecated-chunks/migrations` or the admin page, see [[Chunks and storage]] |
| Database maintenance | `db_maintenance` | Beehive's persistence: the removal of a deleted pin from its chunks, the migrations started from the database dashboard |

A failed job is retried by Hangfire up to 10 times, with growing delays, except the pins import, the run
of the pins check and the chunks migration, which are never retried: a failed one is reported failed,
and a new one is started by hand.

### Jobs and instances

- **Shutdown.** At a graceful shutdown the running jobs are cancelled and re-queued; a pins import
  starts again from its first pin, skipping the contents already pinned, a run of the pins check goes on
  from the references it recorded, and a chunks migration goes on with the chunks still in the older
  stores.
- **Crashed instance.** A job keeps belonging to its instance through a heartbeat written every minute
  in the Hangfire database; after 5 minutes without one, another instance takes it over.
- **MongoDB replica set.** On a standalone server Hangfire's storage polls for new jobs instead of being
  notified: a job enqueued on demand starts up to about 15 seconds later.

## Chunk push

A background service of every instance, enabled by `PushChunks:Enabled`, sends the uploaded chunks to
the owner nodes of their postage batches as soon as an upload the instance received queues them, and
otherwise 5 seconds after its previous pass. See [[Chunks and storage]].

## Node heartbeat

Every instance checks every registered node every 10 seconds. See [[Bee nodes]].
