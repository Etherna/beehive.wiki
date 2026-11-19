This page covers the three web pages Beehive offers to operators.

None of them asks for credentials: whoever reaches Beehive reaches them (see [[Security]]).

| Path | Page |
|------|------|
| `/admin/db` | Database dashboard of [Scrinium](https://github.com/Etherna/scrinium/wiki/Admin-dashboard), the persistence library of Beehive: monitors the application database and runs its migrations. See [[Document migrations]]. |
| `/admin/hangfire` | [Hangfire](https://docs.hangfire.io/en/latest/) dashboard: the jobs enqueued, running, succeeded and failed, the recurring jobs, each with a button to trigger it now, the servers of the instances. See [[Background tasks]]. |
| `/admin/pins-imports` | The imports of the nodes' pins, see below. |

## Pins imports page

One section per registered node, with:

- whether the node is alive, and the contents pinned on it that Beehive doesn't hold in full yet (a
  node not alive is not asked);
- the running or last import, with its counters and up to 200 of its pin records, newest first; a
  checkbox limits them to the failed ones;
- a form to start an import: the references to import, one per line (empty for every pin of the node),
  and whether to unpin on the node what Beehive holds in full;
- buttons to delete the node's finished imports: completed, failed, or both.

The page acts through the same operations as the [[Management API]] routes, described on
[[Pins import]].
