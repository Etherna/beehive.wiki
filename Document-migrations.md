This page covers how the documents stored by an older Beehive version are kept readable, and how to
rewrite them on the current format.

## Old documents stay readable

When a version changes the shape of a stored document, it keeps reading the documents in the old shape:
each one is converted in memory after the read, and stays in the old shape in the database. A Beehive
upgrade therefore needs no migration to start and to serve the old data.

The documents still in the old shape have one limit: a query filtering on the new shape doesn't match them.
When a release needs them rewritten, its [release notes](https://github.com/Etherna/beehive/releases)
say so in their upgrade steps.

## Rewriting the documents

The rewrite runs from the database dashboard `/admin/db` (see [[Admin dashboards]]), never by itself at
startup:

1. Run the migration as a **dry run** first: it reports what it would rewrite, writing nothing.
2. Run it for real. The instance running it takes **exclusive access** to the application database for
   the duration: on that instance every other access to the database is refused, so its requests answer
   `401` (see [[Errors and status codes]]), its `GET /readiness` answers `notReady` (see [[Swarm API]])
   and its node heartbeat skips its rounds. The other instances keep working normally; a migration
   started on one of them meanwhile is refused.

The migration also builds the indexes a version added, and drops the ones the running version doesn't
define: at startup Beehive builds the indexes only on a new, empty database.

The dashboard itself, and the migration options, are documented on the
[Scrinium wiki](https://github.com/Etherna/scrinium/wiki/Migrations).

## Hangfire storage

The Hangfire database migrates itself at startup when a Beehive upgrade brings a newer Hangfire storage
version, after copying its collections as a backup in the same database.
