This page covers the pins Beehive keeps: how a content gets pinned, how to read a pin's state and what
removing it does.

A pin belongs to Beehive, not to a node: it is a document of the `chunkPins` collection, and every chunk
of the pinned content carries it in its document, in the `swarmChunks` collection or, for a chunk of an
older version, in the `chunks` collection (see [[Chunks and storage]]).

## Pinning a content

| Way | What happens |
|-----|--------------|
| Upload with the header `Swarm-Pin: true` | A new pin is created with the upload, complete when the upload answers. |
| `POST /pins/{reference}` | Bee's route. Beehive collects every chunk of the content during the request, reading from the nodes the ones it doesn't hold, and answers `201` `{"message":"Created","code":201}`, or `200` `{"message":"OK","code":200}` when the content was already pinned. When a chunk can't be found, Beehive removes the partial pin and answers `404`. |
| `POST /ev1/pins/{reference}` | Beehive's route. Creates the pin and collects its chunks in a background job (Hangfire queue `pin_contents`), answering `200` at once; the pin's state tells the outcome. Called again on a pin that didn't complete, it runs a new job. |
| Import of a node's pins | Copies into Beehive the contents pinned on a Bee node: see [[Pins import]]. |

The two `/pins` routes and the import leave a complete pin of the same reference as it is; an upload
with `Swarm-Pin` creates its own pin even when the reference is already pinned.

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
  "reference": "bec0e9b9…",
  "creationTime": 1795103637,
  "processed": true,
  "succeeded": true,
  "missingChunks": [],
  "pinnedChunks": 4
}
```

| Field | Content |
|-------|---------|
| `processed` | The collection of the chunks has ended. |
| `succeeded` | Processed with no chunk missing: the pin is complete. |
| `missingChunks` | The chunks Beehive couldn't find, when processed without success. |
| `pinnedChunks` | The number of chunks carrying the pin in the database. |

## Removing a pin

`DELETE /pins/{reference}` deletes the pin (`200`, or `404` when there is none). The chunks lose their
reference to it in background, within seconds, through the database maintenance jobs; the chunks
themselves stay in the database.

A pin is locked while its chunks are collected: removing it meanwhile answers `423`.
