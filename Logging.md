This page covers where Beehive writes its logs, what each level means and the events to watch.

## Destinations

| Destination | Content |
|-------------|---------|
| Console | Every event, plus the failures of the Elasticsearch export (`Failure to export events over to Elasticsearch`), which have nowhere else to go. |
| Elasticsearch | Data stream `logs-beehive-<environment>` (lowercase, e.g. `logs-beehive-production`) on the cluster of `Elastic:Urls`. |

Every event carries the `Environment` and the machine name. The minimum levels are set by the `Serilog`
settings, see [[Configuration]].

An exception thrown by the MongoDB driver is logged with its codes, names, messages and error labels
only: its nested objects (the command, the query, the result) are left out, since Elasticsearch would
divert such an event to the failure store of the data stream (`logs-beehive-<environment>::failures`),
outside the main stream.

## Levels

| Level | Meaning |
|-------|---------|
| Error | Work lost or a failure of Beehive: a chunk the database refused, a failed push, a failed funding, an API request answered `500`. |
| Warning | A degraded condition Beehive tolerated: a node failing a call or going not alive, a pins import or a run of the pins check whose job is gone, a request answered `401`, `409`, `503` or `504`. |
| Information | A state change to follow: uploads, pins, postage batches, node registrations and alive transitions, the dev node enabled and disabled, the completion of the recurring jobs with their counters. |
| Debug | High volume diagnostics: the chunk pushes and reads from the nodes, the locks denied, the other client errors of the API, the API requests interrupted by their client. |

A node's status is logged at its first heartbeat and when it changes, never at every heartbeat.

## Events to watch

The node failures, the chunk pushes and the postage batch purchases are also counted as [[Metrics]].
Beehive's own events carry an `EventId` with a name. The Error ones:

| Event | Meaning |
|-------|---------|
| `ChunkPushAbandoned` | A chunk failed 100 pushes and won't be tried again (see [[Chunks and storage]]). |
| `FailedToPushChunk` | One push attempt of a chunk failed: the chunk is tried again, or its batch is abandoned when the owner node doesn't have it anymore. |
| `UnhandledExceptionPushingChunksToNode` | A push cycle stopped on an unexpected failure; the next cycle starts when an upload the instance received queues chunks, 5 seconds later at most. |
| `UnhandledExceptionRequeuingPushedChunks` | A round putting back in the queue the chunks pushed to the isolated nodes failed; the next round runs 5 seconds later. |
| `BeeNodesHeartbeatFailed` | A heartbeat round failed; the next one runs on schedule. |
| `BeeNodeIsolated` | A node is isolated, with the reason: no chunk push and no postage batch purchase reach it until `BeeNodeNoLongerIsolated` (see [[Bee nodes]]). |
| `NodePinsImportFailed` | A pins import failed (see [[Pins import]]). |
| `PinsCheckFailed` | A run of the pins check failed (see [[Pins]]). |
| `ChunksMigrationFailed` | A migration of the chunks of the older stores failed (see [[Chunks and storage]]). |
| `FailedToFundBzzOnNodeAddress`, `FailedToFundXDaiOnNodeAddress` | A funding transfer to a node failed. |
| `FailedToDepositBzzOnNodeChequeBook`, `FailedToWithdrawBzzOnNodeChequeBook` | A chequebook operation on a node failed. |

Among the Warnings, `BeeNodeNotAlive` (with the reason), `BeeNodeCallFailed` (the node, the call and the
reason) and `BeeNodeStatusUnavailable` (a node that stopped answering its status) tell which node is in
trouble, and `PostageBatchPushesDeferredOnNodeIsolated` names the batches waiting on an isolated node and
`PostageBatchPushesRequeuedOnNodeIsolated` the chunks put back in the queue because their node is
isolated (see [[Chunks and storage]]); `PostageBatchPushesReadOneByOne` reports a group of chunks to
push that could not be read together, and is read one chunk at a time; `AbandonedPostageBatchChunks`
reports the chunks of a batch its owner node doesn't have anymore; `LegacyChunkMigrationFailed` and
`GridFsChunkFileMigrationFailed` report, with the reason, a chunk a migration left in its older store (see [[Chunks and storage]]);
`InvalidChunksDeleted` names the chunks a check of the pins deleted because their data is not the chunk
at their address, and `PinCheckFailed` reports, with the reason, a reference a run could not check (see
[[Pins]]); `UploadPinNotDeleted` names the pin a failed upload could not delete, which stays without a
reference until it is deleted from the pins page (see [[Admin dashboards]]); `ReadinessDbPingFailed`
reports, with the reason, a `GET /readiness` answered `notReady` because MongoDB didn't answer its ping
(see [[Swarm API]]).
