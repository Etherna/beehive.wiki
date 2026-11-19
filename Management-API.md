This page lists the routes of Beehive's own management API: the Bee nodes and the imports of their pins.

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
