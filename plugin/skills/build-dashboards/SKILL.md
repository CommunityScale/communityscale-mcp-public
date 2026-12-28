---
name: build-dashboards
description: Build or edit a CommunityScale Studio dashboard. Use when asked to make a dashboard for a set of places, to add or change its pages, cards, charts, tables, or text, or to turn a report's findings into dashboard pages.
---

# Build dashboards in CommunityScale Studio

The Studio tools change dashboards the person can edit in Studio: their own, and an organization's when they may edit it and the organization has premium. Every edit changes the private draft, so do not say a change is live until `publishDashboard` has published it.

## Read before you write

- `listDashboards` finds the dashboard. `getDashboard` gives its pages and each page's sections in reading order, with the id of every section and card, and the chart and revision a chart section draws.
- `getCard` reads a static card as it is stored. Read a card before you change it, and again when you need to confirm what a call wrote.
- `listCards` gives the cards a dashboard can hold. Pass `query` to get the matching cards with their whole descriptions.

## Make a dashboard

1. `findPlaces` gives the places: search by name, or list what is inside a place with `within`.
2. `previewPlaces` shows the outline they make. Check it with the person before you create anything.
3. `createDashboard` makes it from a starter page.

A dashboard covers one kind of place. Counties bring their municipalities, so for two counties and every municipality in them, choose the two counties.

## Shape the pages

- A page is an ordered list of sections, and each section shows one card. `addCards`, `addPage`, `moveSection`, and `arrangePage` shape it, and `configureSection` sets a section's title, note, comparison, and a live card's settings.
- Live cards are CommunityScale's and follow its data. Use one when it answers the question, before you make a chart of your own.
- Only the cards `listCards` marks `can_be_subchart` can go under another section, one level deep.

## Put a finding on a page

- Give each finding one card with its chart or table. `createChart` makes the chart from rows you supply, so aggregate first and record where the rows came from in `provenance`. `placeChart` puts it on a page, and its `intro` holds the finding. A table card's `text` does the same for a table.
- `text_beside` draws the text beside the chart or table, not above it. That leaves the chart a little over half the card's width. A line chart with long labels at the ends of its lines gets squeezed there, so keep that chart's text above it.
- Text that stands alone on the page is a prose card (`writeStaticCard` with `kind: "prose"`). A divider starts a group of sections.
- Get the figures from the data tools or from the person. Never fill a chart or table with figures you have not been given or looked up.

## Change in place

- To revise a card, pass `card` to `writeStaticCard` or `placeChart`. It keeps the card's sections and position. `createChart` with `chart` makes a new revision, and `placeChart` with `card` points the placed card at it.
- Do not delete a card and make it again. A dashboard holds a limited number of static cards and creates a limited number over its life, deleted ones included.
- `removeSection` takes a card off a page and keeps the card. `removeCard` deletes a card no page shows. `archiveChart` takes a chart off the chart list, and a card that shows it keeps drawing it.

## Check and report

- A tool error gives the reason: a version conflict, an unknown section, a size limit, or a nesting rule. Correct the call and retry it once. Do not repeat a call that failed the same way.
- After the edits, call `getDashboard` and give the person the preview link of each page you changed. Use the links the tools return and never write one yourself.
- Say what changed, page by page, and what you could not do.
- Call `publishDashboard` only when the person asks to publish, after they have seen the preview. Give it the `draft` from `getDashboard`, read after the last edit. If it says the draft has changed, read it again and check with the person before you publish.
