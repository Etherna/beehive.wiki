# Beehive

**Beehive** runs a cluster of [Bee](https://github.com/ethersphere/bee) Swarm nodes behind a single
API. Clients talk to Beehive as they would talk to a Bee node, and Beehive spreads the work over the
nodes it manages: it keeps the uploaded chunks and the pins in its own MongoDB database, pushes the
chunks to the node owning their postage batch, and maintains the nodes' funds on a schedule.

> **Version.** This wiki documents the **Beehive `0.4`** line. See [[Versions]] for status.

## Feature highlights

- A **Bee compatible Swarm API** (uploads, downloads, chunks, single owner chunks, feeds, pins, postage
  stamps), served at the root and under `/v1`
- A **management API** to register, update and remove Bee nodes at runtime, and to import the contents
  pinned on a node
- **Live status** of every registered node, refreshed by a heartbeat: alive, and in the network or
  isolated
- Chunks and pins stored in **MongoDB**; uploaded chunks **pushed in background** to the node owning
  their postage batch
- **Postage batches** bought on the nodes through Beehive, which tracks their stamps
- Recurring **node maintenance** on [Hangfire](https://www.hangfire.io/): cheque cashout, funding of the
  node addresses, chequebook deposits and withdrawals
- **Dashboards** for the database, the background jobs, the nodes, the pins (with their checks and
  imports) and the chunks migration, and an interactive API reference

## Start here

- **[[Deployment]]**: what Beehive needs and how to run its Docker image
- **[[Configuration]]**: every setting Beehive reads

The full page set is in the sidebar, grouped by topic.

## Resources

- Source code: <https://github.com/Etherna/beehive>
- Docker image: [`etherna/beehive`](https://hub.docker.com/r/etherna/beehive)
- Issue tracker (Jira **BHM**): <https://etherna.atlassian.net/projects/BHM>
- Security reports: follow the [security policy](https://github.com/Etherna/beehive/security/policy)
- Bee documentation: <https://docs.ethswarm.org/>
- License: GNU AGPL-3.0 · Questions: [info@etherna.io](mailto:info@etherna.io)
