This page lists the routes of Beehive's own management API: the Bee nodes, the imports of their pins,
the runs of the pins check and the migration of the chunks of the older stores.

The routes are at the root, with no prefix, and are described by the OpenAPI document
`/openapi/beehive04.json` (browsable at `/scalar`). An error answers its message as a JSON string
(`"Not found"`), see [[Errors and status codes]].

## Nodes

| Route | Answer |
|-------|--------|
| `GET /nodes` | Every registered node with its live status. |
| `GET /nodes/{id}` | One node; `404` when unknown, `400` when the id is malformed. |
| `POST /nodes` | Registers a node from `{"connectionString": "…", "enableBatchCreation": true}`: `201`. |
| `PUT /nodes/{id}` | Replaces the URL and the batch creation flag of a node, same body: `200`. |
| `DELETE /nodes/{id}` | Removes a node: `200`. Its postage batches become unusable for good. |

The fields, the live status and what each operation does with the nodes are on [[Bee nodes]] and
[[Postage batches]].

## Pins imports

An import copies into Beehive's own [[Pins]] the contents pinned on a Bee node, as a background job.

| Route | Answer |
|-------|--------|
| `POST /nodes/{id}/pins/imports` | Starts an import of the node: `202` with the import. Query `unpin=true` unpins each content on the node once Beehive holds it in full. Optional body `{"references": ["…"]}` to import only those contents. `423` while another import of the node runs. |
| `GET /nodes/{id}/pins/imports` | The imports of a node, newest first. Query `page` (from `0`), `take` (default `100`). |
| `GET /nodes/pins/imports` | The imports of every node, newest first, the running ones first. Same paging. |
| `GET /nodes/{id}/pins/imports/{importId}/pins` | One record per content of an import. Query `failedOnly=true` for the failed ones; `page`, `take` (default `500`). |
| `DELETE /nodes/{id}/pins/imports` | Deletes the finished imports of a node with their records, answering how many: query `failed=true` the failed ones only, `failed=false` the completed ones only, none for both. A running import is never deleted. |
| `GET /nodes/{id}/pins/not-imported` | Asks the node for its pinned contents and answers the references Beehive doesn't hold in full: what an import would read. `503` when the node can't answer. |

## Runs of the pins check

A run checks that Beehive holds the content of its [[Pins]] and corrects them, as a background job.

| Route | Answer |
|-------|--------|
| `POST /pins/check/runs` | Starts a run: `202` with the run. Query `state`, once per state (`succeeded`, `incomplete`, `unprocessed`), to check the pins in those states; optional body `{"references": ["…"]}` to check those references; a state together with a body answers `400`. `423` while another run is pending or running or a check of every pin is being answered, `409` while an older store holds chunks. |
| `GET /pins/check/runs` | The runs, newest first. Query `page` (from `0`), `take` (default `100`). |
| `GET /pins/check/runs/{id}` | One run; `404` when unknown, `400` when the id is malformed. |
| `GET /pins/check/runs/{id}/pins` | One record per reference checked by a run, newest first. Query `outcome` (`complete`, `incomplete`, `invalid`, `failed`) for the records of that outcome; `page`, `take` (default `500`). |
| `POST /pins/check/runs/{id}/stop` | Asks a run to stop: `200` with the run, which ends as stopped once the reference it is checking is checked. A run already ended is answered as it is. `404` when unknown, `400` when the id is malformed. |
| `DELETE /pins/check/runs` | Deletes the ended runs with their records, answering how many: query `failed=true` the failed ones only, `failed=false` the completed and the stopped ones only, none for all of them. A run not ended is never deleted. |

The fields and the behavior of a run are on [[Pins]].

## Chunks of the older stores

A migration moves into the `swarmChunks` collection the chunks of the two older stores, as a background
job.

| Route | Answer |
|-------|--------|
| `GET /deprecated-chunks` | The chunks still in the older stores, as estimated by the database: `{"legacyChunks": …, "gridFsFiles": …}`, the documents of the `chunks` collection and the files of the GridFS bucket. |
| `POST /deprecated-chunks/migrations` | Starts a migration: `202` with the migration. `423` while another migration is pending or running. |
| `GET /deprecated-chunks/migrations` | The migrations, newest first, with their counters per store. Query `page` (from `0`), `take` (default `100`). |
| `POST /deprecated-chunks/migrations/{id}/stop` | Asks a migration to stop: `200` with the migration, which ends as stopped once the chunks it is moving are moved. A migration already ended is answered as it is. `404` when unknown, `400` when the id is malformed. |

The fields and the behavior of a migration are on [[Chunks and storage]].
