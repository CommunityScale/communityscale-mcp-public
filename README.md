# CommunityScale MCP

Connect your AI assistant to US housing data. CommunityScale's [Model Context Protocol](https://modelcontextprotocol.io) server gives Claude, ChatGPT, OpenCode, Hermes Agent and any other MCP client the data behind our community dashboards: housing supply targets, cost burden, affordability, population forecasts, Census tables down to block groups, and a data dictionary that explains every variable. The same connection lets your assistant build and edit the dashboards you can edit in CommunityScale Studio.

| Setting | Value |
|---|---|
| URL | `https://api.communityscale.io/mcp/v1` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with a CommunityScale account. Your client opens the sign-in page, and dynamic client registration means there is no client ID or secret to enter |
| Access | The data tools are read-only, except `sendFeedback`, which sends a message you approve to our team. The Studio tools change the drafts of dashboards you can edit |
| Rate limit | 120 requests per minute per signed-in connection |

You need a CommunityScale account. Create one at [app.communityscale.io/sign-up](https://app.communityscale.io/sign-up), or from the sign-in page the first time you connect.

## Connect

### Claude (web and desktop)

[claude.ai/directory/communityscale](https://claude.ai/directory/communityscale)

### Claude Code

If you sign in to Claude Code with your Claude account, a connector you added in Claude is already available; run `/mcp` to see it. Or install the plugin, which adds the connection and a skill that teaches Claude how to answer with this data:

```text
/plugin marketplace add CommunityScale/communityscale-mcp-public
/plugin install communityscale@communityscale
```

To add only the connection:

```bash
claude mcp add --transport http communityscale https://api.communityscale.io/mcp/v1
```

Then run `/mcp` in Claude Code and sign in.

### ChatGPT

[CommunityScale in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6af1e5154d8081919ee687c0781b2543)

### OpenCode

Add the server to `opencode.json` in your project, or to `~/.config/opencode/opencode.json` for every project:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "communityscale": {
      "type": "remote",
      "url": "https://api.communityscale.io/mcp/v1"
    }
  }
}
```

OpenCode asks you to sign in the first time it uses the server. To sign in right away:

```bash
opencode mcp auth communityscale
```

### Hermes Agent

```bash
hermes mcp add --url https://api.communityscale.io/mcp/v1 --auth oauth communityscale
hermes mcp test communityscale
```

Hermes opens your browser to sign in and keeps the token under `~/.hermes/mcp-tokens/`. In a running session, run `/reload-mcp` to load the tools. On a remote or SSH host, forward the sign-in callback's loopback port to your machine.

### Codex CLI

```bash
codex mcp add communityscale --url https://api.communityscale.io/mcp/v1
codex mcp login communityscale
```

### Gemini CLI

```bash
gemini mcp add --transport http communityscale https://api.communityscale.io/mcp/v1
```

Then run `/mcp auth communityscale` in Gemini CLI to sign in.

### Cursor

Add to `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "communityscale": {
      "url": "https://api.communityscale.io/mcp/v1"
    }
  }
}
```

Cursor shows a sign-in button for the server under Settings, MCP.

### VS Code (GitHub Copilot agent mode)

Add to `.vscode/mcp.json` in a workspace, or run **MCP: Add Server** from the command palette:

```json
{
  "servers": {
    "communityscale": {
      "type": "http",
      "url": "https://api.communityscale.io/mcp/v1"
    }
  }
}
```

VS Code prompts you to sign in when the server starts.

### Other clients and your own agent

Any client that speaks MCP over Streamable HTTP with OAuth can connect with the URL alone. The server publishes its OAuth details at `https://api.communityscale.io/.well-known/oauth-protected-resource/mcp/v1`, and the sign-in service supports dynamic client registration and client ID metadata documents, so a client registers itself.

A client that only runs local (stdio) servers can reach it through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "communityscale": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.communityscale.io/mcp/v1"]
    }
  }
}
```

The Claude API and the OpenAI Responses API also accept remote MCP servers by URL, given an access token from the same OAuth flow.

## Add the skills to other agents

The plugin has two skills. [`get-started`](plugin/skills/get-started/SKILL.md) teaches an assistant to answer well with the data tools: resolve the place first, use the fewest calls, check what a table measures before ranking on it, and link every place and source. [`build-dashboards`](plugin/skills/build-dashboards/SKILL.md) teaches it to build and edit a Studio dashboard: read before writing, give each finding one card with its chart or table, change a card in place, and hand back the preview links. Claude Code gets both from the plugin. They follow the [Agent Skills](https://agentskills.io) format, so other agents can load them too. Copy each folder, keeping its name:

| Agent | Skills folder |
|---|---|
| OpenCode, and other agents that read the shared folder | `~/.agents/skills/` |
| Hermes Agent | `~/.hermes/skills/`, or add `~/.agents/skills` under `skills.external_dirs` in `~/.hermes/config.yaml` |
| Claude Code, without the plugin | `~/.claude/skills/` |

```bash
git clone https://github.com/CommunityScale/communityscale-mcp-public
mkdir -p ~/.agents/skills
cp -R communityscale-mcp-public/plugin/skills/get-started communityscale-mcp-public/plugin/skills/build-dashboards ~/.agents/skills/
```

An agent without skill support works without them: the server also sends its own instructions, metric definitions and data cautions when a client connects.

## Tools

The app's [connect page](https://app.communityscale.io/connect) shows the address, your access, and every tool the server offers today.

### Data tools

| Tool | What it does | With premium MCP |
|---|---|---|
| `findEntity` | Resolves a place name or FIPS code to a municipality or county, with a link to its dashboard and the keys the other tools take. Call it first. |  |
| `exploreData` | Trends and custom breakdowns from our curated sources, sorted as you ask: income, home prices and affordability over time, wages and inflation, population, building permits, HUD income limits and survey-weighted ACS microdata. |  |
| `dataSchema` | The fields `exploreData` accepts for a source, with the data dictionary entry for the data behind it: publisher, license, datasets and latest vintage. |  |
| `getForecast` | Our computed dashboard figures for a place: housing supply targets, cost burden by income group, affordability, AMI thresholds and population forecasts. Takes a place name or a geoid. |  |
| `getReport` | The published dashboard report for a municipality or county, as Markdown. Takes a place name or a geoid. |  |
| `findLakeTables` | Finds lake tables to query by a word in their name, columns or description, each linked to its dictionary page, with its partition columns and what each matching column means. | Lists RentCast's rental, sale and property tables. |
| `queryLake` | Runs a read-only SQL query over the data lake's tables, such as ACS at any geography down to block groups, with joins. A ranking names its places by joining `app.geo_search`. | Returns up to 2,000 rows a query instead of 200, runs for up to 3 minutes instead of 1, and reads RentCast's listings. |
| `searchDataDictionary` | Searches the data dictionary for datasets on a topic and names the `exploreData` source and lake tables that can query each one. | Includes RentCast's datasets. |
| `describeDataset` | The variables of one dataset in the data dictionary, a page at a time, with each one's definition and unit. | Describes RentCast's datasets. |
| `sendFeedback` | Sends your feedback to CommunityScale's team: a wrong or missing figure, a tool that did not do what you asked, a workflow to add, a bug or an idea. The assistant shows you the message first; it reaches us with your name and email and nothing else from the conversation. |  |

Premium MCP comes with an organization's MCP plan, or CommunityScale can turn it on for an organization. CommunityScale staff connect to the same address and also get the internal tools.

### Workflows

The server offers these [workflows](https://app.communityscale.io/workflows) as prompts, each taking the place to run it for. In Claude they are under the attachment menu's CommunityScale entry. Instant workflows read our computed figures; intensive ones query the data lake's raw tables and come with premium MCP.

| Workflow | What it does | Kind | Premium |
|---|---|---|---|
| Housing needs assessment | How many homes a place needs over the next five years, by income and tenure, and who is cost burdened now. | Instant |  |
| Housing market study | Demand for new rental and for-sale homes by price point, checked against what is listed for rent and sale today. | Intensive | Yes |
| Affordability gap | What households earn against what homes cost, and how far apart they have grown. | Instant |  |
| Rent and sale price trends | Asking rents and sale prices from listings, by bedrooms and property type, month by month. | Intensive | Yes |
| Displacement risk | Who is at risk of being priced out, read from incomes, home prices and cost burden. | Instant |  |
| Jobs and wages | The jobs located in a place by salary bracket and sector, and the homes those wages can afford. | Intensive | Yes |
| Population and household forecast | A one-page brief of how a place's population and households are expected to grow. | Instant |  |
| Compare places | Several places side by side on income, prices, cost burden, growth and supply need. | Instant |  |

### Studio tools

Build and edit the dashboards you can edit in Studio. For an organization's dashboards, the organization needs premium. Every edit changes a dashboard's private draft, and `getDashboard` gives a preview link for each page. Publishing is done by a person in Studio.

A dashboard is a set of pages, and each page is an ordered list of sections that each show one card. Live cards are CommunityScale's and follow its data. Static cards hold what you give them: text, tables, schedules, and charts.

| Tool | What it does |
|---|---|
| **Places** | |
| `findPlaces` | Looks up the places a dashboard can cover: states, counties, and municipalities by name, or what is inside a place, such as a county's municipalities or census tracts. |
| `previewPlaces` | Shows the outline a set of places makes before a dashboard is created or changed: the region they combine into, the places visitors can open within it, and the municipalities a county brings. Saves nothing. |
| **Dashboards** | |
| `listDashboards` | The dashboards you can edit here. |
| `getDashboard` | A dashboard's details and its pages, with each page's sections in reading order, the chart and revision a chart section draws, and a private preview link. |
| `listOrganizations` | The organizations you can make a dashboard for. |
| `createDashboard` | Makes a dashboard for a set of places, with a starter page: CommunityScale's core housing cards, a planning update, or blank. It stays a private draft until a person publishes it in Studio. |
| `updateDashboard` | Changes a dashboard's title, description, places, what its header shows, or its web address before it is first published. |
| **Pages** | |
| `listCards` | The cards that can go on a dashboard: CommunityScale's live cards with the settings each one takes, and the static cards already made for it. |
| `listComparisonCommunities` | The communities a dashboard's sections can compare with. |
| `addPage` | Adds a page: blank, with cards on it, or a copy of another page or of the published dashboard. |
| `renamePage` | Gives a page a new name, which visitors see in the dashboard's page tabs. |
| `removePage` | Removes a draft page and its sections. A page that is live on the published dashboard cannot be removed. |
| `addCards` | Puts cards on a page, at the end, from a position, or under another section as subcharts. |
| `removeSection` | Takes a section off a page. A static card it showed stays available to add again. |
| `moveSection` | Moves a section to a position, under another section, or to another page, with its settings. |
| `arrangePage` | Puts a page's sections in the order given, in one step. |
| `configureSection` | Edits one section: its title, a note, comparison with other communities, a card's forecast and calculation settings, and whether a chart or table card draws its text beside it. |
| **Charts and cards** | |
| `writeStaticCard` | Makes or updates a static card: text, text drawn on the page with no card around it, acknowledgements, a table, a link to an Engage page, or a divider that starts a group of sections. It can change a card in place and put a new one at a position on the page. |
| `writeSchedule` | Makes or updates a schedule of meetings, forums, and deadlines. |
| `getCard` | Reads a static card as it is stored: its kind, title, and text; its table, schedule, link, or chart; and the sections that show it. |
| `removeCard` | Deletes a static card that no page shows. |
| `listChartTypes` | The chart types `createChart` accepts, each with the settings it takes. |
| `listCharts` | The charts made for a dashboard, each with its current revision, and the archived ones on request. |
| `createChart` | Makes a chart, or a new revision of one, from rows you give it. Aggregate first: the tool says how many rows and columns a chart takes. |
| `placeChart` | Puts a chart on a page as a card, at the end or at a position, with the text that goes with it above the chart or beside it, so a finding and its chart share one card. It can also change a chart card already placed, such as to the chart's new revision. |
| `archiveChart` | Takes a chart off a dashboard's chart list, or puts it back. A card that already shows the chart keeps drawing it. |

The data tools read only. `sendFeedback` sends a message, and the Studio tools write to dashboards you can edit. The guide to the data tools is at [docs.communityscale.io/docs/mcp](https://docs.communityscale.io/docs/mcp).

## Try it

- "What share of renter households in Worcester, Massachusetts spend more than half their income on housing?"
- "How many homes does Rockland, Maine need to add by its target year, and what drives that number?"
- "Which five large US counties have the highest share of renter households?"
- "What does CommunityScale have on building permits, and how current is it?"

With the Studio tools:

- "Make a dashboard for Addison County, Vermont and its towns, starting from the housing overview."
- "Add a page called Findings with a bar chart of these figures, and put the explanation beside the chart."
- "List my dashboards and what is on each page."

## Privacy

For each tool call the server collects your CommunityScale user ID, the parameters your AI assistant sends (such as a place name, dataset or query), the tool name, time, duration and outcome, your IP address and a one-way fingerprint of your sign-in token. When you send feedback, it also keeps the message, with your name and email, in our feedback inbox. The Studio tools save what you ask them to write to a dashboard's draft, as the Studio editor does. The server does not collect your prompts, your conversation history or your sign-in token, and it does not store the data the tools return. See the [privacy policy](https://communityscale.com/privacy-policy/).

## What is in this repository

The server's code lives in CommunityScale's application repository. This one holds the client side: no server code and no credentials.

| Path | Use |
|---|---|
| `plugin/` | The Claude plugin: manifest, MCP connection, skills, logo, README and license |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repository |
| `chatgpt/` | The ChatGPT plugin manifest with its test cases, its MCP configuration and the ZIP builder. It reuses the skills and logo in `plugin/` |
| `submission/` | Answers for each directory listing, the test prompts and the privacy policy text |

### Validate and build

```bash
claude plugin validate ./plugin
python chatgpt/build_zip.py https://YOUR-DEMO-VIDEO-LINK
```

The ZIP lands in `dist/`, which is not committed.

### Keeping it current

This repository describes a server whose code is elsewhere, so it is changed by hand whenever the server's tools change. The server's own list is the app's [connect page](https://app.communityscale.io/connect), which is written from the tools themselves, and the guide at [docs.communityscale.io/docs/mcp](https://docs.communityscale.io/docs/mcp). When a tool is added, renamed, or removed, or what it does changes:

- **This README:** the Tools section. The data tools and workflows tables are the guide's, row for row. The Studio tools table follows the connect page's Studio tab, in its groups and order.
- **`plugin/README.md`:** what the plugin can do, and what it sends and stores.
- **The skills in `plugin/skills/`:** `get-started` teaches the same habits as the data server's own instructions, and `build-dashboards` the same as Studio's, so a change to either set of instructions changes its skill.
- **`submission/` and `chatgpt/plugin.json`:** the answers and test prompts each directory was given. `submission/README.md` says what has changed on the server since.

Raise `version` in `plugin/.claude-plugin/plugin.json` when the plugin's files change, and in `chatgpt/plugin.json` when a new ChatGPT package is built.

## Support

[communityscale.com/contact](https://communityscale.com/contact/)
