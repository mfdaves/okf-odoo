# okf-odoo

`okf-odoo` reads the technical metadata of an Odoo 18, 19 or 20 database
over Odoo's JSON-2 API (Odoo 19 and later) or JSON-RPC (Odoo 18) and
produces an Open Knowledge Format v0.2 bundle with explicit generation
provenance.

It documents installed modules and their dependencies, models with their
fields and selection values, access rights and record rules, groups and the
groups they imply, top-level menus down to the models their window actions
open, scheduled jobs, reports and, on request, server actions. It never reads
business records, system parameter values or server-action code, and never
calls a method that writes.

The package is a Producer API v1 producer. It has no command line of its
own: a host such as [`okf-mcp`](https://github.com/mfdaves/okf-mcp) loads it,
validates the candidate bundle and publishes it through
`okf producer preview` and `okf producer run`.

It also ships an experimental tool pack with tools for live Odoo records
([Odoo data tools](#odoo-data-tools-experimental)): seven that read and two
that create and update. Those never touch the metadata reader: they ask an
Odoo addon to run each call as the signed-in user.

## Requirements

- Node.js 22 or newer and `@mfdaves/okf-mcp` 0.13.0-rc.1 or newer
  (Producer API v1 and, for the data tools, tool-pack API v1), published
  under npm's `next` tag.
- Odoo 18, 19 or 20. On 19 and 20 the producer uses the JSON-2 endpoint
  `/json/2/<model>/<method>` from the `rpc` module, which Odoo installs
  automatically. Odoo 18 has no JSON-2 API; set `api: jsonrpc` and the
  producer calls `execute_kw` on `/jsonrpc` with the user's login, resolved
  once per run, and the API key as password. The protocol is configured,
  never guessed.
- An Odoo API key (as the user interface creates them, or with the `rpc`
  scope) of a user allowed to read the selected sections.

## API key and access rights

What a key can read depends on its user's groups. Group names shown in the
tables are resolved through `res.groups` and `ir.model.data`, so every
section that shows groups reads those too. Every run also reads the installed
version of `base`, which any internal user can, to pick the field names of
that Odoo version. Measured on Odoo 18, 19 and 20:

| Section | Odoo models read | Lowest group that can read it |
| --- | --- | --- |
| `modules` | `ir.module.module`, `ir.module.module.dependency` | Internal user (Settings on Odoo 18, where only administrators read module dependencies) |
| `models` | `ir.model`, `ir.model.data`, `ir.model.fields`, `ir.model.fields.selection`, `res.groups` | Administration: Access Rights |
| `access` | `ir.access` (Odoo 20) or `ir.model.access` and `ir.rule` (Odoo 18 and 19), `res.groups`, `ir.model.data` | Administration: Access Rights |
| `groups` | `res.groups`, `ir.model.data` | Administration: Access Rights |
| `reports` | `ir.actions.report`, `res.groups`, `ir.model.data` | Administration: Access Rights |
| `menus` | `ir.ui.menu`, `ir.actions.act_window`, `res.groups`, `ir.model.data` | Administration: Settings |
| `crons` | `ir.cron` | Administration: Settings |
| `serverActions` | `ir.actions.server` (name, model, type, binding, groups), `res.groups`, `ir.model.data` | Administration: Settings |
| `mcpActions` | `o3p.mcp.action` of the `o3p_mcp` addon, 1.49 or newer (the actions exposed to MCP users: name, title, description, kind, models, groups, what it runs and asks for), `res.groups`, `ir.model.data` | Administration: Settings |

The default sections include `menus` and `crons`, so the full catalog needs
the API key of a Settings administrator. Use a dedicated technical user for
it rather than a person's account:

1. Create an internal user, for example `okf-reader`, and give it
   *Administration: Settings*.
2. Sign in as that user and create an API key from the user's preferences
   (*Account Security*). A Settings administrator may choose a key without
   an expiry date.
3. Put the key in an environment variable of the process that runs the host.
   Configuration names the variable, never the key.

A key whose user cannot read a selected section fails the run with
`access_denied` and the section's name. The producer never drops a section
silently; remove the section from `sections` to publish without it.

## Install

Install the producer next to the host in the project that owns the bundle:

```bash
npm install @mfdaves/okf-mcp@next @mfdaves/okf-odoo
```

## Configure

Declare the bundle, the relation types the producer emits, and the producer
in `okf.project.yaml`:

```yaml
project: Odoo catalog
bundles:
  - id: odoo
    root: okf/odoo
relationTypes:
  - defined_in
  - extended_by
  - references
  - implies
  - opens
producers:
  - name: odoo
    type: odoo
    package: "@mfdaves/okf-odoo"
    bundle: odoo
    config:
      url: https://odoo.example.com
      database: production
      apiKeyEnv: ODOO_API_KEY       # on Odoo 18 add: api: jsonrpc, login: okf-reader
      source: odoo-production
      modules:
        include: ["x_*"]
```

`depends_on`, the sixth relation type the producer emits, is built into
`okf-mcp`.

| Key | Default | Meaning |
| --- | --- | --- |
| `url` | required | Base URL of the Odoo server without credentials, query or fragment. It must use `https`, except for a loopback host (`localhost`, `127.0.0.0/8`, `[::1]`), because the API key travels as a bearer token. |
| `api` | `json2` | `json2` for Odoo 19 and 20, `jsonrpc` for Odoo 18 (JSON-RPC also works on 19 and 20). |
| `database` | none; required with `jsonrpc` | With `json2`, sent as the `X-Odoo-Database` header and needed when the server hosts several databases; with `jsonrpc`, the database of every call. |
| `login` | required with `jsonrpc`, refused with `json2` | Login of the API key's user, used once per run to resolve its user id. |
| `apiKeyEnv` | required | Name of the environment variable that holds the API key. The host hands a producer only the variables its configuration names. |
| `source` | `odoo` | Stable, non-secret alias used in `odoo://` resource locators and in the index title. |
| `lang` | `en_US` | Language of labels, help texts and menu names. |
| `sections` | all but `serverActions` and `mcpActions` | Which parts of the catalog to read: `modules`, `models`, `access`, `groups`, `menus`, `crons`, `reports`, `serverActions`, `mcpActions`. `access`, `crons`, `reports` and `serverActions` are tables on model concepts and require `models`. `mcpActions` needs the `o3p_mcp` addon on the server: without it the run fails, as for any section that cannot be read. |
| `modules.include` | every installed module | Module names to document in full; `*` matches any characters. |
| `modules.exclude` | none | Module names never documented, applied after `include`. |
| `otherModules` | `summary` | What happens to installed modules that `modules.include` does not select: `summary` renders a module concept without their own models, `none` leaves them out. |

A model is documented when one of the modules that define or extend it is
selected. Models created in the database, which belong to no module, are
documented only when `modules.include` is not set. Odoo cannot tell standard
modules from custom ones (manifest authors vary), so the selection is always
by name.

## Run

```bash
export ODOO_API_KEY=…
okf --project okf.project.yaml producer preview odoo
okf --project okf.project.yaml producer run odoo --write --actor process:odoo-refresh
```

`preview` reads the catalog and reports the publication diff without writing.
`run` publishes it. The host compares each file with the published one
ignoring `generated.at`, so a database whose metadata did not change reports
every file `unchanged`. The receipt's `summary` counts modules, models,
fields, access entries, groups, applications, scheduled jobs, reports, server
actions and files.

`okf-mcp` reports any exception from a producer as `producer_execution_failed`.
The specific code (`access_denied` with its `section`, `invalid_api_key`,
`model_not_found`, `json2_unavailable`, `jsonrpc_unavailable`,
`unsupported_odoo_version`, `timeout`, `connection_failed`) is on the error
`generate()` throws when it is called directly. Pointing `api: json2` at
Odoo 18 reports `json2_unavailable`.

## Output

```text
index.md                 links to every concept below
modules/<name>.md        installed version (and the version on disk when it differs), category,
                         dependencies, models defined and extended
models/<model>.md        fields, selection values, access, scheduled jobs, reports, server actions
groups/<xmlid>.md        implied groups, groups implying it, access on documented models
apps/<xmlid>.md          a top-level menu, its submenus and the models they open
actions/<name>.md        with mcpActions: an action exposed to MCP users (a record button, a server
                         action or a wizard): what it does and runs, the records and values it
                         takes, who may run it; linked from its model's and its wizard's concept
.okf-producer.json       written by the host: owned paths and digests
```

The properties column of a field table marks one2many and many2many fields
as "not stored (no column)", although Odoo reflects them as stored, and adds
"not searchable" for a field that is neither stored nor has a search method
(`ir.model.fields.selectable`) and "not groupable" for a one2many or a field
that is neither stored nor related. These hints follow from the metadata;
on Odoo 20 a field computed in SQL may still be searched and grouped, and
the data tools' `odoo_describe_model` reports the exact flags for a user.

Field-level groups come from `ir.model.fields.groups`. Odoo 20 records them
for every field; Odoo 18 and 19 leave them empty for fields defined in code,
so on those versions each model concept states that field groups are not
available instead of showing every field as unrestricted. Odoo 18 does not
record which models are abstract, so their kind reads "model or abstract
model", and it groups access groups by application category, shown as
*Application* where 19 and 20 show the *Privilege*.

Groups and menus created in the database have no XML id and are named
`group-<id>` and `menu-<id>`. A name made of anything but lowercase letters,
digits, `_`, `.` and `-` gets a short hash appended to its file name, so two
names that differ only by case stay apart on case-insensitive file systems.
The same applies to `index` and `log`, whose file names OKF reserves. Typed relations: a model is `defined_in` the
module that registered it first and `extended_by` the others, and
`references` the models its relational fields point to; a module
`depends_on` its dependencies; a group `implies` other groups; an application
`opens` the models of its window actions. A relation or link is emitted only
when its target is part of the bundle.

Every concept carries `generated.by` (`okf-odoo/<version>`) and
`generated.at`, a `resource` such as `odoo://<source>/sale.order`, and
`sources` naming the Odoo models the metadata was read from. The server
address, database name and API key never appear in the output.

## Producer API

```js
const { okfProducer } = require("@mfdaves/okf-odoo");

const result = await okfProducer.generate({
  bundleId: "odoo",
  generatedAt: new Date().toISOString(),
  config: { url: "https://odoo.example.com", apiKeyEnv: "ODOO_API_KEY" },
  getSecret: (name) => process.env[name],
});
```

The descriptor declares API version 1, OKF version 0.2, id `odoo` and its
relation types. `validateConfig()` returns the normalised configuration and
one diagnostic per invalid key. `generate()` returns sorted
`{ path, content }` files and the numeric summary; it writes nothing.
`readCatalog()`, `buildBundle()` and `createOdooClient()` are exported for
reuse.

## Odoo data tools (experimental)

`okfToolPack` gives an MCP host such as `okf-mcp` (tool-pack API v1, which is
experimental and may still change) nine read-only tools for live records, three that change them and one that reports to the helpdesk:

| Tool | Data API operation | Purpose |
| --- | --- | --- |
| `odoo_context` | `context` | The signed-in user, the language and time zone of the answers, the user's default company and all the user's companies, the current time and today's date in the user's time zone (needs `o3p_mcp` 1.42 or newer; an older server answers `unknown_op`) |
| `odoo_find_models` | `models` | Find models the signed-in user may read, by name or label, paged with `offset` (`total`, `truncated`) |
| `odoo_describe_model` | `describe` | The fields of a model as that user sees them, with whether each is stored, searchable, sortable and groupable |
| `odoo_search` | `search` | Records matching a domain, with the requested fields (at most 200 per call) |
| `odoo_read` | `read` | Records by id (at most 100) |
| `odoo_group` | `group` | Grouped totals such as `amount_total:sum` and `__count` (at most 500 groups); without `groupby`, one group of totals over all matching records (`o3p_mcp` 1.42 or newer) |
| `odoo_create` | `create` | Create 1 to 20 records of a model as the signed-in user, on the models the Odoo administrator opened for writing (`o3p_mcp` 1.43 or newer) |
| `odoo_update` | `update` | Set fields of existing records, given by their ids (at most 100), all or none (`o3p_mcp` 1.43 or newer) |
| `odoo_find_actions` | `actions` | The actions the signed-in user may run: buttons, server actions and wizards the Odoo administrator exposed one by one, with what each does, the model and number of records it takes and the names of the values it asks for (`o3p_mcp` 1.48 or newer) |
| `odoo_describe_action` | `describe_action` | One exposed action: what it runs in words, the buttons it presses and, for a wizard, each value it asks for with its label, type, selection keys and default (`o3p_mcp` 1.48 or newer) |
| `odoo_run_action` | `run_action` | Run one exposed action on records given by their ids, with a wizard's values, as the signed-in user; the answer has the records, what the wizard shows after its last button and what Odoo would open next (`o3p_mcp` 1.48 or newer) |
| `odoo_sql` | `sql` | One read-only `SELECT`, `VALUES` or `TABLE` statement on the database tables, over only the rows and fields the user may read (at most 1000 rows; default 100) |
| `odoo_report` | `report` | Report a problem, a suggestion or a question to the people who look after Odoo: a helpdesk ticket with the user as its contact, the records it is about and the user's MCP calls of the last 30 minutes, refusals included; the answer gives the ticket's number (`o3p_mcp_helpdesk`, with OCA `helpdesk_mgmt`; elsewhere `unknown_op`) |

Each tool requires the `odoo.read` scope, `odoo_sql` the `odoo.sql` scope, `odoo_create`, `odoo_update` and `odoo_run_action` the `odoo.write` scope (`odoo_report` writes its one ticket with `odoo.read`: reporting is open to every signed-in user); the four are announced as not read-only (`readOnlyHint: false`), `odoo_update` and `odoo_run_action` also as destructive. When Odoo itself refuses a change or an action, their `query_error` carries Odoo's message for the user in `details.message` (at most 500 characters). A client names an exposed action, never a method: what an action runs is fixed in Odoo by the administrator. The tools do not read Odoo
directly: every call is a `POST {url}/o3p_mcp/api/v1/{op}` to the data API of
the `o3p_mcp` Odoo addon, authenticated with the MCP server's
resource-server client credentials (HTTP Basic) and carrying the signed-in
user's access token as the subject. The addon checks the token and runs the
query as that user, so Odoo's access rights, record rules and the addon's
denylist decide what comes back. The tools therefore work only when the host
serves MCP over HTTP with users signing in through Odoo; without a subject
token they fail with `subject_token_required`.

```yaml
toolPacks:
  - package: "@mfdaves/okf-odoo"
    config:
      url: https://odoo.example.com
      clientIdEnv: O3P_MCP_CLIENT_ID
      clientSecretEnv: O3P_MCP_CLIENT_SECRET
```

| Key | Default | Meaning |
| --- | --- | --- |
| `url` | required | Base URL of the Odoo server; `https`, or `http` for a loopback host only. |
| `clientIdEnv` | required | Environment variable holding the resource-server client id. |
| `clientSecretEnv` | required | Environment variable holding the resource-server client secret. |
| `timeoutMs` | `25000` | Time limit per call, including any wait for a busy server, 1000 to 120000 ms. Keep it below the host's own limit (okf-mcp: the `timeoutMs` of the `toolPacks` entry, 30 s by default), or the host answers `tool_pack_timeout` before the pack can report `timeout`. |

When the data API explains a refusal, the tool error's `details` carry its
`field`, `reason` and `hint` (schema names and fixed texts, each at most 200
characters, dropped if they hold the token or a credential), so an agent can
correct its call; `odoo_sql`'s `query_error` adds PostgreSQL's answer.

A call refused with `too_many_requests` (all of the user's SQL slots, or all
of the sandbox's connections, are taken by running queries) is not failed at
once: the pack waits 250 ms, 500 ms, then one second between attempts and
sends it again, for up to 12 s and only while the last attempt keeps at least
5 s of `timeoutMs`. Agents that send several queries at once get them run one
after another. A refusal that lasts longer reaches the agent with a hint to
send its queries one after another.

Every tool declares `requiresSubjectToken: true`, so the host lists it only
where a signed-in user's token exists. Arguments are checked against each
tool's input schema before any request; an `invalid_arguments` error carries
`details.field` (the offending parameter) and `details.path` so an agent can
correct its call.

`odoo_sql` returns `{ columns: [{ name, type }], rows, truncated, elapsedMs,
tables: [{ name, model, rows }] }`: numbers for numeric columns, ISO 8601
strings for dates and times, seconds for intervals, `\x…` hexadecimal for
`bytea`. The Odoo addon copies only the readable rows and the named columns
of the tables a query names into a separate sandbox and runs the query
there, so its errors cannot reveal anything else: a `query_error` from
`odoo_sql` carries PostgreSQL's answer in `details` (`sqlstate`, 1-based
`position`, `message` of at most 500 characters; `0A000` for a statement
other than one `SELECT`, `42601` for a syntax error, `42P01` for a table
that is unknown, hidden or not readable alike). A message that contains the
token or a credential is dropped. The description tells an agent to name
columns rather than `SELECT *` and to take table and column names from the
`odoo` knowledge bundle or `odoo_describe_model`.

Errors are bounded codes with fixed messages: the data API's own
(`invalid_params`, `invalid_client`, `invalid_token`, `insufficient_scope`,
`access_denied`, `unknown_op`, `unknown_model`, `result_too_large`,
`query_error`, `timeout`, and for `odoo_sql` `too_many_requests` and
`unavailable`) and the connector's (`invalid_arguments`,
`subject_token_required`, `client_credentials_unavailable`, `invalid_config`,
`data_api_unavailable`, `connection_failed`, `invalid_response`, `aborted`,
`server_error`). Odoo's error text, the user's token and the client
credentials never appear in a result or an error. The tool descriptions ask
an agent to consult the generated `odoo` knowledge bundle, or
`odoo_describe_model`, before it searches.

## Security boundary

- Only `fields_get`, `read` and `search_read` can be called, each read names
  its fields, and `ir.config_parameter` is refused by the client.
- Every field requested is listed in one allowlist per Odoo model
  (`FIELDS` in `src/catalog.js`); record counts, scheduling timestamps,
  server-action code and webhook URLs are not in it.
- Text read from Odoo is written through one escaping module
  (`src/markdown.js`) with a context per position: inline text, line-start
  text, code span, table cell and link text. Labels, help texts, domains and
  names therefore read back as the same text and cannot add links, images,
  HTML, headings, lists, fences or table columns.
- Error messages carry a fixed text per code, never the server's response.
- Responses are read as a stream and abandoned once they pass 32 MiB.
- The API key is read from the environment variable the host hands over and
  is never rendered.

## Development

```bash
npm install
npm test
npm run lint
npm run format:check
npm run smoke
npm run self:validate
npm run pack:check
```

The unit tests replay responses recorded from Odoo 18 (JSON-RPC), 19 and 20
(JSON-2) with
`base` and `sale` installed (`test/fixtures/odoo-<version>/calls.json`) and
compare the result with committed snapshots; `UPDATE_SNAPSHOTS=1 npm test`
rewrites them. `npm run smoke` and `npm run self:validate` need the sibling
`../okf-mcp` checkout; the smoke publishes the recordings through okf-mcp's
producer host and checks that a second run is unchanged.

The live gates run against a disposable Odoo in Docker (ports 18068 for 18,
18069 for 19 and 18070 for 20). The script prints the protocol, the logins
and the API keys of two technical users:

```bash
scripts/live-odoo.sh up 19 > odoo.env   # holds the API keys; ignored by Git
set -a; . ./odoo.env; set +a
OKF_ODOO_LIVE_TEST=1 npm run live:shape
OKF_ODOO_LIVE_TEST=1 npm run live:smoke
npm run live:record            # re-record test/fixtures/odoo-19
scripts/live-odoo.sh down
```

`live:shape` compares the server's field types, requests and row shapes with
the recorded fixture. `live:smoke` publishes through `okf producer preview`
and `run` with the package linked into a project, checks the second run is
unchanged, and reads each section with the key of an Access Rights manager,
expecting exactly the denials of the table above.

## Release

Releases go through the Release workflow, dispatched with a tag `vX.Y.Z`
that matches `package.json` and an npm dist tag (`next` for prereleases,
`latest` otherwise). After the same checks as CI, it publishes the package
with npm provenance through the trusted publisher configured on npm, without
a stored token. 0.1.0 was published by hand, because npm cannot configure a
trusted publisher for a package that does not exist yet.
