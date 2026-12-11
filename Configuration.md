This page lists every setting Beehive reads, and what each environment changes.

Beehive reads the standard ASP.NET Core configuration sources: `appsettings.json`,
`appsettings.<environment>.json`, then environment variables, which win. In an environment variable
the sections are separated by a double underscore and array items are numbered:
`ConnectionStrings:BeehiveDb` is `ConnectionStrings__BeehiveDb`, the first item of `Elastic:Urls` is
`Elastic__Urls__0`.

## Required

The host stops at startup when any of these is missing.

| Setting | Content |
|---------|---------|
| `ASPNETCORE_ENVIRONMENT` | Environment variable: `Development`, `Staging` or `Production` (see [Environments](#environments)). |
| `ConnectionStrings:BeehiveDb` | MongoDB connection string of the application database, database name included (`mongodb://mongo:27017/beehive`). |
| `ConnectionStrings:HangfireDb` | MongoDB connection string of the background jobs database. Beehive appends `socketTimeoutMS=30000` to it unless it already sets `socketTimeoutMS`. |
| `Elastic:Urls` | Array of Elasticsearch URLs receiving the logs. |

## Host

| Setting | Default | Content |
|---------|---------|---------|
| `HTTP_PORTS` | `1633` | Port the host listens on, set in `appsettings.json`. `ASPNETCORE_URLS` overrides it (`http://0.0.0.0:8080`). |
| `PushChunks:Enabled` | `true` | Runs the background push of the uploaded chunks to the nodes owning their postage batches. |
| `PushChunks:Parallelism` | `32` | Chunks of a postage batch an instance sends to its owner node at the same time (see [[Chunks and storage]]). Below `1` the host stops at startup. |
| `BeeNodes:MinConnectedPeers` | `5` | The connected peers below which a node is isolated: no chunk push and no postage batch purchase reach it (see [[Bee nodes]]). |
| `DevNode:Enabled` | `false` | With no Bee node registered, Beehive uses an emulated node living in its memory, which sells postage batches and keeps the uploaded chunks; it is removed as soon as a real node is registered. For development only. |

## Logging

| Setting | Content |
|---------|---------|
| `Elastic:Username`, `Elastic:Password` | Basic authentication on Elasticsearch, applied only when both are set. |
| `Serilog` | Serilog settings, read from configuration: `appsettings.json` sets `MinimumLevel:Default` to `Information`, and the `Microsoft` categories to `Warning`. |

Where the logs go and what each level means: [[Logging]].

## Nodes seeded on a new database

`SeedDb:BeeNodes` registers Bee nodes when Beehive starts on an **empty** application database, and only
then: on a database already initialized it is ignored, and nodes are managed through the management API.

| Setting | Default | Content |
|---------|---------|---------|
| `SeedDb:BeeNodes:<n>:ConnectionString` | | API URL of the node (`http://bee-node-1:1633/`). |
| `SeedDb:BeeNodes:<n>:EnableBatchCreation` | `true` | Whether Beehive buys new postage batches on this node. |

## Node maintenance

Three recurring jobs maintain the funds of every registered node. A job does nothing until the settings
it needs are set.

### Cheque cashout (`CashoutCheques`)

Daily at 05:00 UTC, for each node, cashes out the cheques of every peer whose uncashed amount is at
least the trigger.

| Setting | Default | Content |
|---------|---------|---------|
| `CashoutCheques:BzzMaxTrigger` | `1` | Minimum uncashed amount of a peer, in BZZ, to cash it out. |

### Chequebook balance (`ChequebookLimits`)

Daily at 05:15 UTC, for each node, brings the available chequebook balance back to the target when it
leaves the limits: deposits when it is below the minimum, withdraws when it is above the maximum.

| Setting | Content |
|---------|---------|
| `ChequebookLimits:BzzTargetAmount` | Balance restored, in BZZ. Required by both deposits and withdrawals. |
| `ChequebookLimits:BzzMinTrigger` | Balance under which Beehive deposits. Enables the deposits. |
| `ChequebookLimits:BzzMaxTrigger` | Balance over which Beehive withdraws. Enables the withdrawals. |

### Node address funding (`FundNodes`)

Hourly at minute 5, for each node, transfers BZZ and xDAI from a funding account to the node's Ethereum
address when its balance is under the minimum, bringing it to the target.

| Setting | Content |
|---------|---------|
| `FundNodes:ChainId` | Chain id of the network (`100` for Gnosis Chain). |
| `FundNodes:ChestPrivateKey` | Private key of the funding account. |
| `FundNodes:WebsocketEndpoint` or `FundNodes:RPCEndpoint` | Blockchain node to send the transactions through; the WebSocket endpoint wins when both are set. |
| `FundNodes:BzzContractAddress` | Address of the BZZ token contract. Required by the BZZ funding only. |
| `FundNodes:BzzMinTrigger`, `FundNodes:BzzTargetAmount` | BZZ balance under which Beehive funds a node, and balance restored. The target must be greater than the minimum. |
| `FundNodes:XDaiMinTrigger`, `FundNodes:XDaiTargetAmount` | The same for xDAI. |

The BZZ funding runs when the chain id, the private key, an endpoint, the contract address and both BZZ
amounts are set; the xDAI funding when the chain id, the private key, an endpoint and both xDAI amounts
are set.

> **Warning**
> `FundNodes:ChestPrivateKey` holds the key of an account with funds: pass it as a secret of your
> orchestrator, never in a file of the image or of a repository.

## Environments

| Environment | What changes |
|-------------|--------------|
| `Development` | `appsettings.Development.json` enables the dev node and disables the push of the chunks. CORS accepts any origin; unhandled errors are answered with the developer exception page. |
| `Staging` | The Hangfire server doesn't start: no background job runs, recurring or enqueued. The dashboard stays available. |
| `Production` | `appsettings.Production.json` sets `FundNodes:ChainId` to `100` and `FundNodes:BzzContractAddress` to the BZZ contract of Gnosis Chain. |

Outside `Development`, CORS accepts the origin `https://etherna.io` only.
