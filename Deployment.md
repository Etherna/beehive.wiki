This page covers what Beehive needs to run and how to run its Docker image.

## Requirements

| Dependency | Why |
|------------|-----|
| **An `x86-64-v2` CPU** | The image is built for `linux/amd64` and runs on .NET 11, which [doesn't start](https://learn.microsoft.com/en-us/dotnet/core/compatibility/jit/11/minimum-hardware-requirements) on an older CPU. |
| **MongoDB** | Two databases: the application one (nodes, chunks, pins, postage batches) and the [Hangfire](https://www.hangfire.io/) one (background jobs). A replica set is recommended, see below. |
| **Elasticsearch** | Destination of the logs. Its URL is required: the host doesn't start without one. An unreachable cluster doesn't stop the host: the failed exports are written to the console (`Failure to export events over to Elasticsearch`). |
| **Bee nodes** | The nodes Beehive manages, reachable from Beehive at their API URL. With none registered, Beehive answers with no node behind it, unless the emulated dev node is enabled (see [[Configuration]]). |

**MongoDB replica set.** Beehive runs on a standalone server too, with two differences: its saves run
without a transaction (a replica set, a sharded cluster or a load balanced deployment runs them in one),
and Hangfire's storage, which watches its jobs with a change stream, logs at every start that the server
refuses it (`The $changeStream stage is only supported on replica sets or mongos`).

## Docker image

The image is [`etherna/beehive`](https://hub.docker.com/r/etherna/beehive) on Docker Hub:

| Tag | Content |
|-----|---------|
| `vX.Y.Z` | One release, e.g. `v0.4.11` |
| `vX.Y`, `vX` | The latest release of that line, e.g. `v0.4`, `v0` |
| `latest` | The latest release |
| `dev` | The development branch, rebuilt on every change: not for production |

The container listens on port **1633**, the port of Bee's API (the image's `ASPNETCORE_HTTP_PORTS`
variable doesn't apply: Beehive's own settings set the port, see [[Configuration]]).

**User of the container.** Beehive runs as the unprivileged user `app` (uid `1654`), which writes only in
`/tmp` and in its home, `/home/app`: give it read access to every file and folder you mount.

**Health of the container.** The image declares a
[`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck) that asks
`http://localhost:1633/livez` from inside the container every 30 seconds: 3 failures in a row turn the
container `unhealthy`. `/livez` answers `200` as long as the Beehive process answers requests, whatever
the state of MongoDB, Elasticsearch and the Bee nodes.

- Docker Swarm replaces an unhealthy task; Docker Compose only reports the status (`docker compose ps`).
- If you set another port, override the `test` of the `healthcheck` in your stack, or the container turns
  `unhealthy`.

## Docker Compose

A minimal deployment with a single-member MongoDB replica set:

```yaml
services:
  beehive:
    image: etherna/beehive:v0.4
    stop_grace_period: 60s
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ConnectionStrings__BeehiveDb: mongodb://mongo:27017/beehive?replicaSet=rs0
      ConnectionStrings__HangfireDb: mongodb://mongo:27017/beehiveHangfire?replicaSet=rs0
      Elastic__Urls__0: http://elasticsearch:9200
      SeedDb__BeeNodes__0__ConnectionString: http://bee-node-1:1633/
    depends_on:
      mongo:
        condition: service_healthy
    restart: unless-stopped

  mongo:
    image: mongo:8.0
    command: ["--replSet", "rs0", "--bind_ip_all"]
    healthcheck:
      test:
        - CMD
        - mongosh
        - --quiet
        - --eval
        - "try { rs.status() } catch (e) { rs.initiate({ _id: 'rs0', members: [{ _id: 0, host: 'mongo:27017' }] }) } if (!db.hello().isWritablePrimary) quit(1)"
      interval: 5s
      start_period: 10s
    volumes:
      - mongo-configdb:/data/configdb
      - mongo-db:/data/db
    restart: unless-stopped

volumes:
  mongo-configdb:
  mongo-db:
```

`elasticsearch` and `bee-node-1` stand for your Elasticsearch cluster and your first Bee node; more
nodes are registered through the management API at any time.

- **No published port.** Beehive authenticates nobody: keep it on a private network, see [[Security]].
- **Stop timeout.** At shutdown Beehive cancels its running background jobs and waits for them to stop:
  give the container more than Docker's default of 10 seconds (`stop_grace_period`).

To try Beehive on one machine, the
[Docker Compose sample](https://github.com/Etherna/beehive/tree/main/samples/docker-beehive-sample) of
the repository adds a single-node Elasticsearch to this deployment, publishes port 1633 on `127.0.0.1`
and starts with no Bee node.

## Endpoints of a running instance

| Path | Content |
|------|---------|
| `/` | Landing page |
| `/scalar` | Interactive API reference of the three APIs |
| `/openapi/swarm.json`, `/openapi/swarmv1.json`, `/openapi/beehive04.json` | OpenAPI 3.2 documents: Swarm API at the root, Swarm API under `/v1`, management API |
| `/health`, `/readiness` | Health and readiness, in Bee's format |
| `/livez` | Liveness of the process, for the check of the container: `404` through any host but `localhost` |
| `/metrics` | Prometheus metrics, see [[Metrics]] |
| `/admin/db` | Database dashboard |
| `/admin/hangfire` | Background jobs dashboard |
| `/admin/nodes` | Bee nodes, their status and their registration |
| `/admin/pins` | Pins, the runs of their check and the imports of the nodes' pins |
| `/admin/chunks-migration` | Migration of the chunks of the older stores |
