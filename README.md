# O4AA-GatewayBuild-Workflows

An Okta Workflows export that demonstrates the Okta for AI Agents (O4AA) Agent Gateway APIs. It builds Agent Gateways from an input table, links AI agents to them, connects MCP servers to them and activates them.

> **Important:** this is sample code and is not officially supported by Okta. It is shared to help customers build their own import mechanisms, and it may contain errors. Review and test it in a non-production tenant before relying on it.

- **Export file:** [`o4AaBuildGateways.folder`](o4AaBuildGateways.folder), a Workflows folder export (`flopack` v1.6.0, created 2026-12-23)
- **Folder name in Workflows:** `O4AA Build Gateways`: "Series of flows to build gateways and assign them to AI Agents and Resources"
- **Connection used:** one `Okta (global)` connection reference. No credentials are included in the export; re-authorise the connection after importing.
- **Companion to:** [`O4AA-AgentBuild-Workflows`](https://github.com/davidaedwards64/O4AA-AgentBuild-Workflows), which builds the AI agents. The agents named in the `aiAgents` column here can be ones created by that set of flows. Its `AGW` (agent gateway) resource type is an empty placeholder, so the agent-to-gateway link is made by this set of flows instead (see `SUB02`).

> **Import note:** `UT00 - Set Env Vars` holds environment values (including the Okta org ID) used by the flows. Edit it for your tenant after importing.

## Table of Contents

- [1. Overview of the pipeline](#1-overview-of-the-pipeline)
- [2. Flow Steps in Detail](#2-flow-steps-in-detail)
  - [2.1 Setup Before Running the Steps](#21-setup-before-running-the-steps)
  - [2.2 REPORT1 - Get All MCP Servers](#22-report1---get-all-mcp-servers)
  - [2.3 BUILDSTEP1 - Read List and Create Gateways](#23-buildstep1---read-list-and-create-gateways)
  - [2.4 BUILDSTEP2 - Assign AI Agents](#24-buildstep2---assign-ai-agents)
  - [2.5 BUILDSTEP3 - Assign Resources](#25-buildstep3---assign-resources)
  - [2.6 BUILDSTEP4 - Activate new Gateways](#26-buildstep4---activate-new-gateways)
- [3. Contents of the export](#3-contents-of-the-export)
  - [3.1 Tables](#31-tables)
  - [3.2 Flows](#32-flows)
  - [3.3 Internal format](#33-internal-format)
- [4. Status](#4-status)

## 1. Overview of the pipeline

The build runs as a series of manually triggered `BUILDSTEP` flows. One table, `NewGateways`, defines the gateways and carries state between the steps. A separate report flow, `REPORT1`, lists the MCP servers in the org.

```mermaid
flowchart TD
    CSV(["Gateway definitions<br/>typed in, or loaded from a CSV"])
    T1[("NewGateways<br/>gwName, gwDesc, resourcePath,<br/>gwOrn, aiAgents, mcpServers")]
    RPT["REPORT1<br/>Get All MCP Servers<br/>optional, run any time"]
    T2[("AllMCPServers<br/>name, desc, asCount, id, orn, resName,<br/>resURL, status, scopesSupported")]
    B1["BUILDSTEP1<br/>Read list and create gateways<br/>NEWGW1 per gateway, UT01 builds the resource path"]
    B2["BUILDSTEP2<br/>Assign AI Agents<br/>NEWGW2 per gateway, SUB02 per agent"]
    B3["BUILDSTEP3<br/>Assign Resources<br/>NEWGW3 per gateway, SUB03 per MCP server"]
    B4["BUILDSTEP4<br/>Activate new Gateways<br/>NEWGW4 per gateway"]

    CSV --> T1
    T1 --> B1
    B1 -->|"gwOrn written back to the row"| B2
    B2 --> B3
    B3 --> B4
    RPT --> T2
    T2 -.->|"find the MCP server names<br/>for the mcpServers column"| T1

    classDef input fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef table fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef step fill:#dcfce7,stroke:#16a34a,color:#1f2937
    classDef report fill:#fef3c7,stroke:#d97706,color:#1f2937
    class CSV input
    class T1,T2 table
    class B1,B2,B3,B4 step
    class RPT report
```

**Legend:** 🟦 table &nbsp; 🟩 BUILDSTEP flow (with the flows it calls) &nbsp; 🟨 optional report &nbsp; 🟪 input

Every step reads **all rows** of `NewGateways` each time it runs. Steps 2 and 3 use the gateway ORN that BUILDSTEP1 writes back to each row, so BUILDSTEP1 must run first. Activation is last, so a gateway is switched on only after its agents and MCP servers are attached.

<!-- Screenshot to add: a view of the Workflows folder showing the flows (suggested name: GatewayBuild-Folder.png) -->

## 2. Flow Steps in Detail

### 2.1 Setup Before Running the Steps

**Prerequisites.** The export file must be imported into an Okta Workflows folder, and there must be an Okta connector connection that the flows in that folder can use. The flows use the Okta connector's **Custom API Action** card for every API call. The export refers to a connection named `Okta (global)` but contains no credentials, so after importing, connect it (or choose an existing Okta connection) for the folder's flows. That connection must be authorized to call the Okta APIs used in the steps below.

Based on the Okta API reference pages for the calls that create and change objects, the connection needs scopes covering the following. The scopes for the lookup calls (agents, MCP servers and client auth settings) were not checked.

| Scope | Used for |
|---|---|
| `okta.resourceServers.virtualMcpServers.manage` | Creating and activating gateways (BUILDSTEP1, BUILDSTEP4). Also accepted for creating the resource connection (BUILDSTEP3) |
| `okta.aiAgents.manage` / `okta.aiAgents.read` | Creating delegation links (BUILDSTEP2). `.read` for the agent lookup |
| `okta.resourceServers.mcpServers.read` | MCP server tool listing (REPORT1) |

Three more things must be in place before BUILDSTEP1 is run: the two environment variables in `UT00`, the rows in the `NewGateways` table and, for steps 2 and 3, the AI agents and MCP servers that those rows name.

#### Environment variables in `UT00 - Set Env Vars`

`UT00` is a helper flow that returns two values to the flows that call it. Edit the two **Assign** values in it for your tenant. Both are plain strings. It is called by `BUILDSTEP2`, `BUILDSTEP3` and `REPORT1`. `BUILDSTEP1` and `BUILDSTEP4` do not need it.

| Variable | Set it to | Used for |
|---|---|---|
| `oktaOrg` | Your Okta org ID (starts `00o`) | Building ORNs: the agent ORN (`SUB02`), the client-auth-settings ORN (`SUB03`) and the tool ORNs (`UT03`) |
| `partitionForOrn` | The ORN partition of your org. The export ships with `oktapreview`; use the partition that your org's ORNs show (for example `okta` on a production org) | The partition segment of those same ORNs (`orn:<partitionForOrn>:...`) |

The exported file contains the original author's org ID. Replace it after importing.

The gateway's own ORN is **not** built by the flows. It is returned by the create call in BUILDSTEP1 and stored in the table.

#### The `NewGateways` table

One row per gateway to create. All six columns are strings. `gwName` must be filled. `resourcePath`, `aiAgents` and `mcpServers` may be left blank. `gwOrn` is filled by BUILDSTEP1 and should be left blank.

| Column | Contents |
|---|---|
| `gwName` | The gateway's display name (`profile.displayName`). It is also the source of the resource path when `resourcePath` is blank. |
| `gwDesc` | The gateway's description (`profile.description`). |
| `resourcePath` | Optional. The gateway's resource path. See the warning in 2.3: as exported, a value entered here is **not** used. |
| `gwOrn` | **Filled by BUILDSTEP1** from the create response. Read by steps 2 to 4. |
| `aiAgents` | Optional. The AI agents to link to the gateway (used by BUILDSTEP2). See below. |
| `mcpServers` | Optional. The MCP servers to connect to the gateway (used by BUILDSTEP3). See below. |

**Example:** one row, before BUILDSTEP1 is run.

| gwName | gwDesc | resourcePath | gwOrn | aiAgents | mcpServers |
|---|---|---|---|---|---|
| Staging Gateway | Gateway for the staging MCP servers | | | Agent One,Agent Two | Salesforce MCP,Jira MCP |

<!-- Screenshot to add: the NewGateways table with a couple of example rows (suggested name: NewGateways-table-example.png) -->

**`aiAgents`** is a comma-separated list of AI agent names, matched against `profile.name`. **`mcpServers`** is a comma-separated list of MCP server display names, matched against `metadata.displayName`. For both:

- Do **not** put quotes or type prefixes around the entries (unlike the `resources` column in the agents set of flows).
- The list is split on commas and the entries are **not trimmed**, so do not put a space after a comma unless it is part of the name. Because `,` is the delimiter, names cannot contain commas.
- Each name must match **exactly one** object, and the match is exact.

> **Note:** the flows assume that every agent and MCP server named in a row **already exists**. They only look them up. They do not create agents, MCP servers or authorization servers.

#### The `AllMCPServers` table

`REPORT1` fills this table with the MCP servers in the org (name, ID, ORN, status and supported scopes). It is a reference to help you find the exact display names to put in `mcpServers`. The build steps do not read it. Its columns are listed in 3.1.

### 2.2 REPORT1 - Get All MCP Servers

An optional report. Run it whenever you want a list of the MCP servers in the org and the exact names to use in `mcpServers`. It clears `AllMCPServers`, calls `UT00` for the org ID and partition, lists the servers, and runs `REPORT1.1` for each one.

`GET /resource-servers/api/v2/mcp-servers?limit=200&expand=agentGateways`

The query string is part of the relative URL. The flow does not check the status of this call, and it reads one page only, so at most 200 servers are listed. The `data` array is then processed one server at a time.

#### REPORT1.1 - Store a MCP Server

Stores one MCP server and looks up its tools. `REPORT1` passes in the server object, `orgId` and `partitionForOrn`.

**1. Store the server.** The flow picks the fields below and writes a new row to `AllMCPServers`. The scopes are written as one comma-separated string.

| Field in the response | `AllMCPServers` column |
|---|---|
| `metadata.displayName` | `name` |
| `metadata.description` | `desc` |
| `authorizationServerCount` | `asCount` |
| `id` | `id` |
| `orn` | `orn` |
| `metadata.resourceName` | `resName` |
| `resourceUrl` | `resURL` |
| `status` | `status` |
| `metadata.scopesSupported` | `scopesSupported` |

**2. List the server's tools.**

`GET /resource-servers/api/v2/mcp-servers/{id}/tools`

| Query parameter | Value |
|---|---|
| `limit` | `200` |
| `search` | `credential.authType eq "CLIENT_AUTH_SETTINGS"` |

The flow does not check the status. If at least one tool is returned, it runs `UT03` for each, which returns the tool's name, ID and ORN. The ORN is built as `orn:<partitionForOrn>:directory:<oktaOrg>:resource-servers:mcp:<mcpId>:tools:<toolId>`. **The result of this step is not stored or used anywhere**, so it has no visible effect in this iteration (see Status).

### 2.3 BUILDSTEP1 - Read List and Create Gateways

BUILDSTEP1 is the first build flow to run. It reads every row of `NewGateways` and runs `NEWGW1` for each row, one at a time. For each gateway, `NEWGW1` works out the resource path, creates the gateway and writes the new gateway's ORN back to the row's `gwOrn` column.

At the completion of BUILDSTEP1 you will have new gateways. A new gateway is created in INACTIVE status; it stays that way until BUILDSTEP4.

<!-- Screenshot to add: the new gateways in the Admin Console, inactive (suggested name: After-BuildStep1.png) -->

#### NEWGW1 - Create a new Gateway

`BUILDSTEP1` passes in the table row (`gwObj`). The export names this flow "Creat a new Gateway".

**1. Work out the resource path.** The flow tests whether the row's `resourcePath` is empty.

| `resourcePath` | What the flow does |
|---|---|
| Blank | Calls `UT01` with `gwName` to derive a path (below) |
| Not blank | Passes `gwName` on **unchanged** (see the warning below) |

> **Warning:** in the export, the branch for a non-blank `resourcePath` does not pass `resourcePath` on. Its Assign card is wired to `gwName`, so the gateway name, exactly as typed, is sent as the resource path. A name with a space in it will not be accepted as a path (the API reference allows only letters, digits and `-` `.` `_` `~`, 1 to 64 characters). Until that card is changed to use `resourcePath`, leave the column blank and let `UT01` derive the path from the name.

**2. Create the gateway.**

`POST /workload-principals/api/v2/agent-gateways`

```json
{
  "resourcePath": "<resourcePath>",
  "profile": {
    "displayName": "<gwName>",
    "description": "<gwDesc>"
  }
}
```

The flow stops with "Gateway creation failed" (500) unless the response status is `201`.

**3. Save the ORN.** The flow takes `orn` from the response body and writes it to the `gwOrn` column of the same row (found by its Row ID). Other columns are left unchanged.

#### UT01 - Name to ResourcePath

Turns a gateway name into a resource path in three steps: convert to lower case, trim leading and trailing spaces, and replace every space with `-`. For example `Staging Gateway` becomes `staging-gateway`. It does not remove other characters or check the length, so a name with other punctuation can still produce a path that the API rejects.

### 2.4 BUILDSTEP2 - Assign AI Agents

BUILDSTEP2 calls `UT00` for the org ID and partition, reads every row of `NewGateways` and runs `NEWGW2` for each, one at a time. `NEWGW2` takes the row's `aiAgents` and `gwOrn`, splits `aiAgents` on commas, and stops for that row with "No agents to assign" unless the split gives at least one item. Otherwise it runs `SUB02` once for each agent name. Whether Workflows returns an empty list or a single empty item for a blank cell is not visible in the export; if a blank `aiAgents` cell produces an "Agent not found" failure instead, add an "is not empty" check as `NEWGW3` has for `mcpServers`.

The flow does not check that `gwOrn` has been filled in. A row that BUILDSTEP1 did not complete will fail in `SUB02`.

At the completion of BUILDSTEP2 each named agent is linked to its gateway.

<!-- Screenshot to add: a gateway's linked agents / delegation in the Admin Console (suggested name: After-BuildStep2.png) -->

#### SUB02 - Assign an Agent to a Gateway

Links one agent to one gateway. `NEWGW2` passes in `gatewayOrn`, `agentName`, `oktaOrg` and `partitionForOrn`.

**1. Find the agent.**

`GET /workload-principals/api/v2/ai-agents`

| Query parameter | Value |
|---|---|
| `search` | `profile.name eq "<agentName>"` |

The flow continues only if the status is `200` ("Agent not found" otherwise) and exactly one agent is returned ("Multiple agents match", which is also the message if none is returned). It keeps the agent's `id`.

**2. Build the agent's ORN.** The flow builds it from the `id`, as the agent API does not return one:

`orn:<partitionForOrn>:directory:<oktaOrg>:workload-principals:ai-agents:<agentId>`

**3. Create the delegation link.**

`POST /workload-principals/api/v2/delegation-links`

```json
{
  "from": {
    "type": "OKTA_AUTHORIZATION_SERVER",
    "clientOrn": "<agentOrn>",
    "tokenType": "ACCESS_TOKEN"
  },
  "to": {
    "resourceOrn": "<gatewayOrn>"
  }
}
```

`from` is a single object, so each agent-and-gateway pair needs its own call. That is why `NEWGW2` runs `SUB02` once per agent. The agent-to-gateway leg uses an Okta-issued access token (`tokenType: ACCESS_TOKEN`), not an ID-JAG.

The call runs inside an inline sub-flow wrapped in an **If Error** card. If that sub-flow raises an error, the handler stops with "Failed to assign agent to gateway" (500). The flow does not check the status of the POST itself. Whether a non-2xx response makes the Custom API Action card raise an error, and so triggers the handler, is not visible in the export; check the flow history after a first run.

### 2.5 BUILDSTEP3 - Assign Resources

BUILDSTEP3 calls `UT00` for the org ID and partition, reads every row of `NewGateways` and runs `NEWGW3` for each, one at a time. Only MCP servers are supported in this iteration.

`NEWGW3` takes the row's `mcpServers` and `gwOrn`. It stops for that row with "No MCP servers for this gateway" if `mcpServers` is empty. Otherwise it:

1. Runs `UT02` to get the gateway's ID from `gwOrn`. `UT02` splits the ORN on `:` and returns the seventh item, so `orn:<partition>:directory:<orgId>:workload-principals:virtual-mcp:<gwWlpId>` gives `<gwWlpId>`.
2. Splits `mcpServers` on commas.
3. Runs `SUB03` once per MCP server name, passing the gateway ID.

At the completion of BUILDSTEP3 each named MCP server is connected to its gateway.

<!-- Screenshot to add: a gateway's resource connections in the Admin Console (suggested name: After-BuildStep3.png) -->

#### SUB03 - Assign MCP Server to Gateway

Connects one MCP server to one gateway using brokered access (STS) with an access token. `NEWGW3` passes in `mcpServerName`, `orgId`, `partitionForOrn` and `gwWlpId`. The gateway is the **actor** of the connection.

**1. Find the MCP server.**

`GET /resource-servers/api/v2/mcp-servers`

| Query parameter | Value |
|---|---|
| `search` | `metadata.displayName eq "<name>"` |

The flow continues only if the status is `200` ("MCP Server not found" otherwise) and exactly one server is returned ("Too many MCP Servers returned", which is also the message if none is returned). It keeps the server's `orn`.

**2. Find its client auth settings.**

`GET /resource-servers/api/v2/client-auth-settings`

| Query parameter | Value |
|---|---|
| `search` | `resourceOrn eq "<MCP server orn>"` |

The flow continues only if the status is `200` ("Auth Setting for MCP not found") and at least one result is returned ("No authorization server found"). It takes the first result's `id` and builds `<authSettingsOrn>` as `orn:<partitionForOrn>:idp:<oktaOrg>:client-auth-settings:<id>`.

**3. Create the connection.**

`POST /resource-connections/api/v2/connections`

```json
{
  "actor": { "wlpId": "<gwWlpId>" },
  "protocol": {
    "protocolType": "STS",
    "credential": {
      "credentialType": "ACCESS_TOKEN",
      "orn": "<authSettingsOrn>"
    }
  },
  "resource": {
    "resourceType": "MCP_SERVER",
    "orn": "<MCP server orn>"
  },
  "resourceIdentifier": "<authSettingsOrn>"
}
```

This is the same body that the agents set of flows sends in `SUB05a`, with the gateway in place of the agent as the actor.

> **Warning:** the POST runs inside an **If Error** card whose handler does nothing. If the connection cannot be created, the flow ends quietly: no error is raised and nothing is recorded. The POST's status code and the new connection's `status` are not checked either. After BUILDSTEP3, confirm in the Admin Console (or with `GET /resource-connections/api/v2/connections` and `search` = `actor.wlpId eq "<gwWlpId>"`) that each connection exists and is active.

### 2.6 BUILDSTEP4 - Activate new Gateways

BUILDSTEP4 reads every row of `NewGateways` and runs `NEWGW4` for each, one at a time. It does not call `UT00`.

At the completion of BUILDSTEP4 each gateway is ACTIVE.

<!-- Screenshot to add: the gateways showing Active (suggested name: After-BuildStep4.png) -->

#### NEWGW4 - Activate a Gateway

Activates one gateway. `BUILDSTEP4` passes in the table row (`gwObj`). The flow runs `UT02` to get the gateway's ID from `gwOrn`, then:

`POST /workload-principals/api/v2/agent-gateways/{gwWlpId}/lifecycle/activate`

No request body is sent. The flow stops with "Gateway not activated" (500) unless the status is `200`. The API reference says a gateway must be INACTIVE to be activated and lists `409` otherwise, so running BUILDSTEP4 again on a gateway that is already ACTIVE fails for that row.

## 3. Contents of the export

Parsed from the export: 1 folder, 1 connection reference, 2 tables, 16 flows (131 cards in total).

### 3.1 Tables
| Table | Purpose | Columns |
|---|---|---|
| `NewGateways` | Definitions for new gateways to be created, and the state carried between the steps | `gwName`, `gwDesc`, `resourcePath`, `gwOrn`, `aiAgents`, `mcpServers` |
| `AllMCPServers` | Report of the MCP servers in the org, including the scopes supported (filled by `REPORT1`) | `name`, `desc`, `asCount`, `id`, `orn`, `resName`, `resURL`, `status`, `scopesSupported` |

### 3.2 Flows
Naming convention: `BUILDSTEPn` (top-level orchestrators) call `NEWGWn` (per-gateway handlers), which call `SUBnn` (per-agent or per-server API building blocks). `UTnn` are utilities. `REPORTn` flows are optional reports.

| Group | Flows |
|---|---|
| Orchestrators | `BUILDSTEP1` Read list and create gateways; `BUILDSTEP2` Assign AI Agents; `BUILDSTEP3` Assign Resources; `BUILDSTEP4` Activate new Gateways |
| Per-gateway handlers | `NEWGW1` Create a new Gateway (named "Creat a new Gateway" in the export); `NEWGW2` Assign Agents to Gateway; `NEWGW3` Assign MCP Server; `NEWGW4` Activate a Gateway |
| API building blocks | `SUB02` Assign an Agent to a Gateway; `SUB03` Assign MCP Server to Gateway |
| Reports | `REPORT1` Get All MCP Servers; `REPORT1.1` Store a MCP Server |
| Utilities | `UT00` Set Env Vars; `UT01` Name to ResourcePath; `UT02` Strip Id from Orn; `UT03` Format MCP Server tools |

There is no `SUB01` in the export.

### 3.3 Internal format
The export is a single-line JSON "flopack" with `data.groups`, `data.configs`, `data.tables` and `data.flos`. Each flow uses the newer async format:
- `methods` is the list of cards. Each has a `uuid`, an `address` (e.g. `root:kernel:control:0.0.1:callable`) and a `node.model` holding inputs, outputs and error policy.
- `orderings` maps each card uuid to its successors (the execution graph).
- `pins` on each card records the data wiring: which output feeds which input of which card.
- `display.aliases` maps card ids to connector names (`okta`, `list`).
- `tree` is empty (the flows use the newer Addressing module).
- The **If Error** cards in `SUB02` and `SUB03` hold a complete inline flow, in `node.model.inputs` (the sub-flow that runs) and `node.model.policy` (the error handler).

## 4. Status

This README documents all four build steps (BUILDSTEP1 to BUILDSTEP4), the optional `REPORT1` and the flows they call, including the API calls, query strings and request bodies, as read from the export (created 2026-12-23).

**Scope and known limitations**

- **Tool selection is not included.** The flows connect MCP servers but do not choose which of their tools the gateway exposes. According to the Agent Gateway material that these notes were written against, a new connection exposes no tools until tools are selected through the connection's capabilities API, which these flows do not call. This has not been verified in a tenant.
- **MCP servers use STS only.** `SUB03` always creates an STS connection with an access token. It does not create an ID-JAG (identity assertion) connection from the gateway to the MCP server.
- **Only MCP servers can be connected.** BUILDSTEP3 says "only MCP Servers atm". Other resource types are not handled.
- **Existing objects are assumed.** The flows do not create the agents or MCP servers they look up (see the `NewGateways` table subsection of 2.1).
- **The tool list in `REPORT1.1` is discarded.** The tool ORNs are built but not stored or used (see 2.2).
- **Linking is one way.** The flows add agents and MCP servers. They do not remove or update them if a row changes.

**Points to check when adapting the flows**

- `NEWGW1` ignores a non-blank `resourcePath` and sends `gwName` instead (see 2.3).
- `UT01` does not check the path against the characters and length that the API allows (see 2.3).
- `SUB03` swallows errors in the connection create, whereas `SUB02` stops with an error (see 2.4 and 2.5).
- `SUB02` and `SUB03` do not check the status of the final POST (see 2.4 and 2.5).
- The "Multiple agents match" and "Too many MCP Servers returned" messages are also what you see when nothing is found.
- `REPORT1` reads one page of at most 200 servers, and `REPORT1.1` reads at most 200 tools per server.

**Hard-coded behaviour** (not configurable without editing the flows)

- **Delegation links:** always `from.type = OKTA_AUTHORIZATION_SERVER` with `tokenType = ACCESS_TOKEN`.
- **Connections:** always `STS` with `credentialType = ACCESS_TOKEN`, to an `MCP_SERVER`.
- **ORNs:** only the partition and org ID come from `UT00`. The other segments (`directory`, `idp`, `workload-principals:ai-agents`, `resource-servers:mcp`) are fixed in the flows. `UT02` assumes the gateway ID is the seventh `:`-separated item of the gateway ORN.
- **Concurrency:** every For Each loop runs one item at a time.
- **Environment values:** `UT00` ships with a partition of `oktapreview` and the original author's org ID.
- **Flow history:** `UT00` has flow history logging switched off, so its runs are not recorded in the flow history.

**Running the flows**

- **Order:** run BUILDSTEP1 first, then BUILDSTEP2 and BUILDSTEP3 (in either order), then BUILDSTEP4. `REPORT1` can be run at any time.
- **No filtering or duplicate checks:** every step processes every row in `NewGateways` each time it runs. BUILDSTEP1 does not check whether a gateway already exists, so running it again may fail (for example on a duplicate resource path). Running BUILDSTEP2 or BUILDSTEP3 again repeats the calls for rows that were already processed. Running BUILDSTEP4 again fails on gateways that are already active.
- **Rows that are not ready:** steps 2 to 4 do not skip a row whose `gwOrn` is blank. If BUILDSTEP1 failed for a row, fix it (or remove the row) before running the later steps.
- **Agent and MCP server names:** they are looked up when each step runs, so an agent or MCP server must exist before BUILDSTEP2 or BUILDSTEP3 is run.
