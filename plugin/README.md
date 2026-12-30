# CommunityScale

Ask Claude about housing in any US municipality or county and get figures with their sources. This plugin connects Claude to the data behind the CommunityScale dashboards and teaches it how to answer well: resolve the place first, use the fewest lookups, check what a table measures before ranking on it, and link every place and source. It also lets Claude build and edit the dashboards you can edit in CommunityScale Studio.

## What it can answer

- Housing supply targets, cost burden by income group, affordability, income thresholds and population forecasts for a place
- Trends in home prices, income, wages, inflation, population and building permits
- Rankings and custom questions over Census tables, down to block groups
- What the zoning allows in a district or at an address, for the communities on code.communityscale.io
- What datasets exist on a topic, how current they are and what each variable means
- The published dashboard report for a place

## What it can build

- A Studio dashboard for a set of places, from a starter page
- Pages of CommunityScale's live cards, with their settings and comparison communities
- Your own charts, tables, text, and schedules, with a finding beside its chart

It changes the dashboards you can edit in Studio. For an organization's dashboards, the organization needs premium. Every edit changes a dashboard's private draft, and a person publishes it in Studio.

## What it includes

- `skills/get-started`: guidance on using the data tools and writing answers
- `skills/build-dashboards`: guidance on building and editing a Studio dashboard
- `.mcp.json`: the connection to `https://api.communityscale.io/mcp/v1`

## What it sends and stores

The plugin runs no local code and stores nothing on your computer. Tool calls go to the CommunityScale MCP server named above and to no other service. When you ask about the zoning at an address or a point, our server sends that address or point to the U.S. Census Bureau's geocoder to find where it is. The data tools are read-only. `sendFeedback` sends our team a message you approve, and the Studio tools change the drafts of dashboards you can edit.

You sign in with a CommunityScale account the first time you connect. Create one at [app.communityscale.io/sign-up](https://app.communityscale.io/sign-up). The [privacy policy](https://communityscale.com/privacy-policy/) explains what the server records.

## Try it

- "How many homes does Worcester, Massachusetts need to add, and what drives that number?"
- "Which five large US counties have the highest share of renter households?"
- "What does CommunityScale have on building permits, and how current is it?"
- "Make a dashboard for Addison County, Vermont and its towns, starting from the housing overview."

Documentation: [docs.communityscale.io/docs/mcp](https://docs.communityscale.io/docs/mcp). Support: [communityscale.com/contact](https://communityscale.com/contact/).
