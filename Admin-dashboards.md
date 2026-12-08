This page covers the five web pages Beehive offers to operators.

None of them asks for credentials: whoever reaches Beehive reaches them (see [[Security]]).

| Path | Page |
|------|------|
| `/admin/db` | Database dashboard of [Scrinium](https://github.com/Etherna/scrinium/wiki/Admin-dashboard), the persistence library of Beehive: monitors the application database and runs its migrations. See [[Document migrations]]. |
| `/admin/hangfire` | [Hangfire](https://docs.hangfire.io/en/latest/) dashboard: the jobs enqueued, running, succeeded and failed, the recurring jobs, each with a button to trigger it now, the servers of the instances. See [[Background tasks]]. |
| `/admin/nodes` | The Bee nodes and their status, with their registration, see below. |
| `/admin/pins` | The pins, the runs of their check and the imports of the nodes' pins, see below. |
| `/admin/chunks-migration` | The migration of the chunks of the older stores, see below. |

## Nodes page

Every node as the last heartbeat read it (see [[Bee nodes]]): alive or not with the reason, isolated or
not with the reason, its connected peers, whether its peers reach it, whether it warms up, its storage
radius, its addresses and the time of the heartbeat. A form registers a node by its API URL, with or
without the purchase of postage batches on it; each node has a form to change its URL and whether
batches are bought on it, and a button to remove it. The page acts through the same operations as the
`/nodes` routes of the [[Management API]]. The dev node, standing in while no node is registered, has no
actions.

## Pins page

The pins, newest first, 50 per page: every pin of a content, the ones of a state (`Succeeded`,
`Incomplete`, `Unprocessed`), or the ones without a reference, which an upload creates before it knows
its content and the [[Management API]] never lists. A search by reference lists every pin of it. Each pin
shows its state, the chunks it pinned, its creation and the import that pinned its content, linked to the
records of that import, with these actions:

- check its content, as a run of the check on that reference;
- for a pin not `Succeeded`, pin its content again, or import it from an alive node without unpinning it
  there;
- delete it; a pin without a reference is deleted only 24 hours after its creation, since its upload may
  still be running.

A form pins a new reference, in background. Above the pins:

- **Check of the pins**: a form starting a run on the pins of the chosen states (every pin when none is
  chosen) or on the references pasted, one per line; the newest 10 runs with their counters, a button to
  stop the one running, and buttons to delete the ended runs: the completed and stopped ones, or every
  one. The **Records** button of a run lists its records by outcome, in place of the pins, each with the
  pins of its content as they are now and their actions.
- **Imports from the bee nodes**: a form starting an import from a node, of every pin of the node or of
  the references pasted, optionally unpinning on the node; the registered nodes, each with a **Pins on
  the node** button; the newest 10 imports of all the nodes together, with their counters; buttons to
  delete the finished imports of a node: the completed ones, or the failed ones too. The **Records**
  button of an import lists its records by outcome (`Imported`, `Already pinned`, `Failed`), in place of
  the pins, with whether the node unpinned each content. **Pins on the node** lists, in place of the
  pins, the contents the node pins, every one or only the ones Beehive doesn't hold in full, with their
  pins in Beehive and the import of each; a node not alive is not asked.

While a run of the check or an import is not ended, the page reads it every 2 seconds
(`GET /pins/check/runs/{id}`, `GET /nodes/{id}/pins/imports`) and shows its counters, a progress bar, the
time it ran for, an estimate of the time left and, on the first page of its records, the records it adds.
When it ends, the page loads again, unless a text was typed in one of its fields.

The page acts through the same operations as the [[Management API]] routes, described on [[Pins]] and
[[Pins import]].

## Chunks migration page

The page shows:

- the chunks still in the older stores, as estimated by the database: the documents of the `chunks`
  collection and the files of the GridFS bucket;
- a button to start a migration;
- the last 20 migrations, newest first, each with its state, its counters per store (read, moved, held
  already, failed), its dates, its Hangfire job and, when it failed, the reason; a migration not ended
  has a button to stop it, until a stop is asked.

The page acts through the same operations as the [[Management API]] routes, described on
[[Chunks and storage]].
