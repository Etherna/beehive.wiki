# Beehive Wiki

This repository is the **GitHub wiki** for [Beehive](https://github.com/Etherna/beehive), the
application that runs a cluster of [Bee](https://github.com/ethersphere/bee) Swarm nodes behind a
single Bee compatible API. It is the user-facing documentation: how to deploy and configure Beehive,
how it works, how to call its APIs and how to operate it. It contains **only Markdown content**, no
source code. Published at <https://github.com/Etherna/beehive/wiki> from the `master` branch of
`https://github.com/Etherna/beehive.wiki.git`, which holds released documentation only: the work
happens on the branches mirroring the code repository (see "Branches mirror the code repository").

## Source of truth

The **code is the source of truth**, this wiki follows it. Never document a behavior, a route or a
setting from memory or from an older wiki page: every statement, route, status code, configuration key
and default must be verified against the actual Beehive source before writing it. Every statement must
also be **unambiguous**: written so it admits exactly one reading, with no vague qualifiers or unclear
referents. If a sentence could be read two ways, rewrite it as the single precise claim the code
supports.

## Verification rules

Concrete checks for every statement. Apply them when writing a page and again when the code a page
depends on changes:

1. **Trace every behavior claim to its code.** For "X happens when Y", read the implementing code (the
   route, the handler, the service, the task) before writing. Verify the *direction* (who calls whom),
   the *trigger* (what really enqueues, schedules or retries, not what plausibly would) and the *actor*
   (Beehive, the Bee node, Hangfire, MongoDB). A claim you cannot point to a line for does not get
   published.
2. **Run every operational instruction.** A command, a configuration example, a `curl` call or a status
   code shown on a page is run against a live instance (a scratch MongoDB plus the host in Development,
   whose dev node answers without a real Bee node) before it is written, and its output is what the page
   shows. Configuration keys are spelled as the host reads them, in both forms when the page shows both
   (`ConnectionStrings:BeehiveDb` in JSON, `ConnectionStrings__BeehiveDb` as an environment variable).
3. **State the boundary of every guarantee.** Locks, caches, retries and any "never/always/only" must
   name their scope: per instance, per node, per postage batch, per database. An unqualified guarantee is
   assumed wrong until the code shows it holds across every instance sharing the databases.
4. **Use only names that exist, spelled exactly.** Grep the current source for every route, query
   parameter, header, JSON property, configuration key, queue and task id cited. When the code renames
   one, grep the whole wiki for the old name in the same work line.
5. **Attribute behavior to its real component.** Behavior of Bee, of the SwarmSdk, of Scrinium or of
   Hangfire is documented as theirs, with a link to their documentation; this wiki documents what
   Beehive does with it.
6. **No purpose claims without code evidence.** Document what a route or a task *does*; state what it is
   *for* only when the code, its comments or the configuration show that use.
7. **Keep pages consistent with each other.** Before changing or adding a claim, grep the other pages for
   the same topic and align every occurrence in the same change: two pages disagreeing means at least
   one is wrong.
8. **Tripwire words, rewrite on sight**: "no longer", "previously", "used to", version comparisons
   outside the Since/Changed-in convention; "not yet", "coming", "will be", "proposal"; "generally",
   "usually", "typically", "can be" where the code is deterministic.

- The Beehive repo is checked out next to this one: `../beehive`. Read from it to verify anything you
  document, with both checkouts on the same work line (the wiki branch mirroring the code branch).
- The wiki is kept in step with the code by the code changes themselves: every change to the API,
  configuration, features, operations or architecture updates the affected wiki pages in the same work
  line (the `beehive` repo's `AGENTS.md` mandates this).

## Documented version & versioning

The wiki documents **one** line of Beehive at a time, the **current development line**, and tracks its
release status on the [[Versions]] page. Today that line is **`0.4`**.

Version status lives in exactly two places, the banner near the top of `Home` and the `Versions` table,
not on every page. Keep the two in sync.

Versions are always named as `major.minor` lines (`0.4`, `0.5`) in page prose, inline flags, `Versions`
rows, the `Home` banner and wiki tags alike, never as a full `x.y.z`. A hotfix release (`x.y.z` with
`z > 0`) belongs to its line, so the pages state its behavior as plain fact: no **Since**/**Changed in**
mark, no row, no tag, no mention of the hotfix version. Its edits live on the `hotfix/x.y.z` wiki branch
and publish with the release merge into `master`. Deployment steps of a specific release (collections to
drop, queues to drain) belong to the GitHub release notes of that version, not to the wiki.

**When a version ships or a new line opens:**
- On **release** of a line, merge its wiki branch into `master` **and**, as a second merge of the same
  branch, into `dev`: never propagate `master` into `dev`. Then flip that version's row on `Versions`
  from `dev` to released, drop the `dev` mark from the `Home` banner, and tag the wiki repo (e.g. `v0.5`)
  so the released page set stays recoverable. A hotfix release merges its `hotfix/x.y.z` branch the same
  way, touching neither `Versions`, `Home` nor tags. Once both merges are pushed, delete the line branch,
  locally and on origin.
- When the **next line** opens, it becomes the new `dev` entry at the top of `Versions` and the `Home`
  banner; the last released line stays listed. Its pages live on the wiki `dev` branch until it releases.
  Document the new behavior in place and flag what differs **inline** on the affected pages (**Since
  `0.5`** for new behavior, **Changed in `0.5`** / **Until `0.4`** where it changed), so one page set
  serves both lines.

## Branches mirror the code repository

GitHub publishes the wiki from `master`, so `master` holds **released** documentation only: the page set
of the last released version. Every documentation change is made on the wiki branch mirroring the code
branch of its work line, with the same name: `dev` for the `dev` branch of `../beehive`, `hotfix/x.y.z`
for a hotfix line, `release/x.y.z` for a release line. Create the branch from `master` (from `dev` for a
release line) when the code line opens, check it out before editing, commit and push there, and merge it
into `master` only when the code line releases; merge the same branch into `dev` as a second, separate
merge, and delete it afterwards on both sides. Documentation content never lands on `master` directly:
it would publish behavior that isn't released.

`AGENTS.md` and `CLAUDE.md` are process files, not documentation content: a convention change lands on
`master` and merges forward into the open line branches right away, so every branch reads the same
conventions.

## How a GitHub wiki works

- Each `.md` file at the repo root is one page. The filename is the page identity: hyphens render as
  spaces (`Bee-nodes.md` → page "Bee nodes"). Use **kebab-case filenames**, **Sentence-case titles**.
- Internal links use `[[Page title]]` for a full-title link, and standard Markdown
  `[custom text](Page-title-slug)` (slug = filename without `.md`) when the link text must differ.
  **Avoid the piped `[[a|b]]` form**: its argument order is ambiguous across wiki renderers. A link
  whose target page does not exist renders but 404s: only link to pages that exist, or that this change
  creates.
- `Home.md` is the landing page. `_Sidebar.md` (navigation, shown on every page) and `_Footer.md` are
  special reserved pages: keep the sidebar in sync with the pages that actually exist.
- For schematic diagrams use inline **Mermaid** fenced blocks (```` ```mermaid ````), which GitHub
  renders natively; images, when a diagram can't be expressed in Mermaid, live under `img/` and are
  embedded with `[[img/<folder>/<file>.png]]`.
- No page front-matter, no folders for content pages (keep the tree flat); GitHub renders standard
  GitHub-Flavored Markdown.

## Structure & navigation

Pages are grouped into these sidebar sections (a page belongs to exactly one):

1. **Getting started**: Home, Versions, Deployment, Configuration
2. **Concepts**: Architecture overview, Bee nodes, Postage batches, Chunks and storage, Pins
3. **API**: Management API, Swarm API, Errors and status codes
4. **Operations**: Admin dashboards, Background tasks, Pins import, Document migrations, Logging,
   Metrics, Security

When adding a page, place it in the right section, add it to `_Sidebar.md`, and cross-link it from
related pages. Prefer one well-scoped page over a sprawling one; link liberally with `[[...]]`.

## Writing style

- **Audience**: the operators who deploy and run Beehive (Docker, MongoDB, configuration, dashboards,
  logs) and the developers of the clients calling its APIs. Assume familiarity with Swarm and Bee; link
  to the [Bee documentation](https://docs.ethswarm.org/) for Swarm concepts instead of re-explaining
  them. Beehive's internal code structure (layers, classes, persistence mapping) belongs to the code
  repository's `AGENTS.md`, not here: name a type only when an operator meets it (a log event, an
  exception in a response, a collection in the database).
- **Tone**: schematic and modern. Lead each page with a one-sentence statement of what it covers. Prefer
  short sections, tables for routes, settings and status codes, fenced `bash`/`json`/`yaml` blocks, and
  callouts (`> **Note**`, `> **Warning**`) for gotchas. Cut prose that doesn't help the reader act.
- **Dryness is part of correctness.** State each fact once: the page that owns a concept explains it,
  every other page links it with `[[...]]` instead of re-explaining; don't restate in prose what a table
  or snippet already shows. When editing a page for any reason, also trim what doesn't help the reader
  act.
- **Never document an infrastructure**: no host names, addresses, overlay networks, VPNs or deployment
  layouts of a real installation, Etherna's included. Examples use neutral names (`mongo`,
  `bee-node-1`, `beehive.example`).
- American English. Second person ("you configure…"). Keep terminology consistent with the code and with
  Bee (`postage batch`, `chunk`, `pin`, `reference`, `overlay`).

## Maintenance workflow

- One logical change per commit; commit messages read as the team's own work. **Never reference AI
  agents or assistants** in commits or content: no agent names, no "generated/assisted by" notes, no
  `Co-Authored-By` agent trailers.
- Keep `_Sidebar.md` and cross-links consistent when adding, renaming or removing pages. Renaming a file
  changes its URL: update every `[[...]]` and `[...](slug)` reference to it.
- Do not commit `.idea/` or `.vs/` (git-ignored).

## Document only what exists: no todos, no issue references

The wiki documents **only behavior that already exists in the code**, somewhere in `../beehive`, even if
not yet released, never planned, "todo" or future work. Write current behavior in the present tense as
plain fact: a genuine limitation is documented as *how it works today*, with the workaround the code
already supports.

Do **not** cite specific Jira issues (`BHM-<id>`) in published pages to explain a feature or
limitation, and don't frame behavior as pending work: document the observable behavior instead. A plain
link to the issue tracker as a **resource** (in the `Home` resources list or the footer) is fine. This
rule governs the published pages, not this `AGENTS.md`.
