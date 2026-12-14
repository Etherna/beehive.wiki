This page covers what protects a Beehive deployment, and how to report a vulnerability.

## No access control, by design

Beehive, like Bee, authenticates nobody. Every route answers whoever reaches it: the [[Swarm API]], the
[[Management API]] (registering and removing nodes, starting imports), the [[Metrics]] and the
[[Admin dashboards]] (running migrations, deleting jobs and pins, registering and removing nodes). Postage batches are spent by whoever uploads with their id.

The protection is the network:

- don't publish Beehive's port; reach it on a private network from the services that use it;
- put an authenticating gateway in front of it for any client outside that network;
- reach the dashboards and the management API through an operators' private access (a VPN, an SSH
  tunnel).

Beehive reachable from a public network is a defect of the infrastructure in front of it.

## CORS

Outside `Development`, browsers may call Beehive from the origin `https://etherna.io` only; in
`Development`, from any origin. CORS restricts browsers, not other clients.

## Requests from other sites

CORS doesn't stop a site from submitting a plain HTML form to Beehive. The [[Admin dashboards]] validate
no antiforgery token, and the API asks for none: a site opened in a browser that reaches Beehive can post
to the admin pages, and to the API routes that need no body, as `POST /stamps/{amount}/{depth}`. A private
network doesn't prevent it, since the request comes from the operator's browser: reach Beehive from a
browser profile that opens no other site.

## Secrets

The one secret Beehive reads is `FundNodes:ChestPrivateKey`, the key of the account funding the nodes
(see [[Configuration]]): pass it as a secret of your orchestrator. The connection strings carry the
MongoDB credentials, `Elastic:Password` the Elasticsearch one.

## Reporting a vulnerability

Don't open a public issue: report it privately through GitHub, **Security → Report a vulnerability** on
the [repository](https://github.com/Etherna/beehive/security), as the
[security policy](https://github.com/Etherna/beehive/security/policy) explains.
