This page covers the pins Beehive keeps: how a content gets pinned, how to read a pin's state, how to
check that Beehive holds the pinned content and what removing a pin does.

A pin belongs to Beehive, not to a node: it is a document of the `chunkPins` collection, one per
reference, and every chunk of the pinned content carries it in its document, in the `swarmChunks`
collection or, for a chunk of an older version, in the `chunks` collection (see [[Chunks and storage]]).

## Pinning a content

| Way | What happens |
|-----|--------------|
| Upload with the header `Swarm-Pin: true` | A pin is created with the upload, complete when the upload answers. When the reference is pinned already, the upload keeps that pin and removes its own; a kept pin not in state `Succeeded` collects its chunks again in a background job (Hangfire queue `pin_contents`). An upload that fails deletes the pin it created. |
| `POST /pins/{reference}` | Bee's route. Beehive collects every chunk of the content during the request, reading from the nodes the ones it doesn't hold, and answers `201` `{"message":"Created","code":201}`, or `200` `{"message":"OK","code":200}` when the content was already pinned. When a chunk can't be found, Beehive removes the partial pin and answers `404`. When the read of a chunk fails, it answers the failure (see [[Chunks and storage]]) and leaves the pin `Unprocessed`. |
| `POST /ev1/pins/{reference}` | Beehive's route. Creates the pin and collects its chunks in a background job (Hangfire queue `pin_contents`), answering `200` at once; the pin's state tells the outcome. Called again on a pin that didn't complete, it runs a new job. |
| Import of a node's pins | Copies into Beehive the contents pinned on a Bee node: see [[Pins import]]. |

Pinning a reference pinned already works on its pin. The two `/pins` routes leave a pin in state
`Succeeded` as it is, without checking its content; the import checks it first (see [[Pins import]]).

A pinning takes each chunk from the database or from a node. A chunk that neither has is missing, also when
the parities or the replicas the content was uploaded with can rebuild it.

> **Note**: one pin per reference holds across the instances sharing the database through a unique index
> of the `chunkPins` collection. While that index is missing (see [[Document migrations]]), two pinnings
> of the same reference running at once can leave two pins, which the check of the pins merges (see
> below). The migration doesn't build the index while a reference has two pins: it fails on `chunkPins`
> with the duplicate key it met, and builds none of the new indexes of that collection. Run a check of
> every pin, then the migration again.

## Reading the pins

| Route | Answer |
|-------|--------|
| `GET /pins` | Bee's format: the references of the complete pins. |
| `GET /pins/{reference}` | Bee's format: `{"reference": …}` when the pin is complete, `404` otherwise. |
| `GET /ev1/pins?page=0&take=500` | Every pin, newest first, with its state. |
| `GET /ev1/pins/{reference}` | One pin with its state. |

The `/ev1` routes are served at the root only, not under `/v1`. A pin's state:

```json
{
  "reference": "b61a0398…",
  "creationTime": 1795433995,
  "state": "Succeeded",
  "processed": true,
  "succeeded": true,
  "missingChunks": [],
  "pinnedChunks": 153
}
```

| Field | Content |
|-------|---------|
| `state` | `Unprocessed`: the collection of the chunks has not ended. `Incomplete`: it ended with chunks missing. `Succeeded`: it ended with no chunk missing, the pin is complete. |
| `processed` | The state is not `Unprocessed`. |
| `succeeded` | The state is `Succeeded`. |
| `missingChunks` | The chunks of the content Beehive doesn't hold, or holds invalid, in state `Incomplete`. |
| `pinnedChunks` | The number of chunks carrying the pin in the database. |

## Checking the pins

A check walks the content of a pinned reference reading the chunks of the `swarmChunks` collection only,
never the nodes, and counts:

| Count | Chunks |
|-------|--------|
| `total` | The chunks of the content the check met, held or not. |
| `missing` | The ones Beehive doesn't hold. |
| `invalid` | The ones Beehive holds with data that is not the chunk at their address, or that is not a well formed node of the content's tree. The check of a content stops at a chunk of the second kind. |

```bash
curl 'http://beehive:1633/pins/check?ref=<reference>'
```

```json
{"reference":"5b740d55…","missing":1,"invalid":0,"total":153}
```

`GET /pins/check` is Bee's route. It answers a stream of `application/x-ndjson` with one line per
reference, written as each reference is checked: the reference of `ref` or, without `ref`, every pinned
reference, from the oldest pin. A reference with more than one pin has one line; a reference Beehive
doesn't pin answers its line with every count at `0`.

The check keeps the oldest pin of the reference, deletes the others, and brings the one it keeps to what
it finds:

| The check finds | The pin |
|-----------------|---------|
| Chunks missing or invalid | Becomes `Incomplete`, with those chunks as `missingChunks`. The chunks whose data is not the chunk at their address are deleted from the database. |
| No chunk missing or invalid | Becomes `Succeeded`. |

A chunk of the content held without the pin it keeps takes it. When a pin of the reference is locked by
another operation, the correction of the reference stops at that pin, which stays as it is, and its line
is answered all the same. With `dry=true` the check writes nothing, and answers the same lines.

| Status | When |
|--------|------|
| `400` | `ref` is not a reference, or `dry` is neither `true` nor `false`. |
| `409` | An older store still holds chunks, which the check doesn't read: migrate them first (see [[Chunks and storage]]). |
| `429` | Without `ref`, while another check of many pins is running: another `GET /pins/check` without `ref`, or a run. |

A pin the check left `Incomplete` is completed by pinning the content again: `POST /ev1/pins/{reference}`
reads from the nodes the chunks Beehive doesn't hold, and an import reads them from the node pinning the
content (see [[Pins import]]).

### Runs of the check

A run executes the same check, with its correction, as a background job on the Hangfire queue
`pin_checks`, and records the outcome of every reference. It is managed from the [[Management API]] or
from the [[Admin dashboards]] page `/admin/pins`.

```bash
curl -X POST 'http://beehive:1633/pins/check/runs?state=incomplete&state=unprocessed'
```

- Without `state` and without a body, the run checks every pin; with `state`, once per state
  (`succeeded`, `incomplete`, `unprocessed`), the pins in those states; with the body
  `{"references": ["<reference>"]}`, those references. A state together with a body answers `400`.
- One check of many pins runs at a time, across the instances sharing the database: a start answers
  `423` while another run is pending or running, or while a `GET /pins/check` without `ref` is being
  answered. It answers `409` while an older store still holds chunks.
- The answer, `202`, is the run in state `Pending`.

`GET /pins/check/runs/{id}` (or `GET /pins/check/runs` for every run, newest first) answers the run:

| Field | Content |
|-------|---------|
| `state` | `Pending`, `Running`, `Completed`, `Stopped` or `Failed`. |
| `requestedPinStates`, `requestedReferences` | The states and the references the run was started with: both empty for every pin. |
| `runningReference` | The reference being checked. |
| `totalPins` | The references to check, known once the run starts. |
| `checkedPins`, `completePins`, `incompletePins`, `invalidPins`, `failedPins` | The references checked, and how many of them by outcome. |
| `error` | Why a failed run failed. |
| `jobId` | The Hangfire job running it. |

`GET /pins/check/runs/{id}/pins` answers one record per reference checked, newest first; the query
`outcome` (`complete`, `incomplete`, `invalid`, `failed`) limits them to one outcome:

| Field | Content |
|-------|---------|
| `outcome` | `Complete`: no chunk missing or invalid. `Incomplete`: chunks missing, none invalid. `Invalid`: at least one invalid chunk. `Failed`: the reference could not be checked. |
| `missing`, `invalid`, `total` | The counts of the check. |
| `failureReason` | Why the reference could not be checked. |

How a run behaves:

- **A pin locked** by another operation postpones its reference, which is tried again once at the end of
  the run; still locked then, the reference is recorded `Failed` with the lock as reason.
- **A requested reference Beehive doesn't pin** is recorded `Failed`.
- **An interrupted run** (shutdown, or the job taken over by another instance) stays `Running`, and its
  job goes on from the references it recorded.
- **A job that disappears** (deleted from the Hangfire dashboard, or failed) fails the run: the next
  read of the run reports it `Failed`.
- **`POST /pins/check/runs/{id}/stop`** asks a run to stop: it ends as `Stopped` once the reference it is
  checking is checked. The pins it corrected stay corrected.
- **A failed run is never retried** automatically: start a new one.
- **`DELETE /pins/check/runs`** deletes the ended runs with their records: `failed=true` the failed ones
  only, `failed=false` the completed and the stopped ones only, no filter all of them. A run not ended is
  never deleted.

## Removing a pin

`DELETE /pins/{reference}` deletes the pin of the reference, every one when it has more than one (`200`,
or `404` when there is none). The chunks lose their reference to it in background, within seconds,
through the database maintenance jobs; the chunks themselves stay in the database.

A pin is locked while its chunks are collected: removing it meanwhile answers `423`.
