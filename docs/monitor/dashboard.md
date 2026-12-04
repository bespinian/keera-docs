# Dashboard and usage

## Dashboard

The **Dashboard** shows the last 24 hours, 7 days or 30 days at a glance:
requests, tokens, cost and the time to the first token, the traffic over time,
and the projects and models that use the most.

![The dashboard](../assets/images/dashboard.webp){ .screenshot }

## Usage

**Usage** breaks the numbers down by project, model, client, key, user or day.
Pick a breakdown and a time window. **CSV** downloads the table.

The chart shows the five largest groups over time, and the rest as one line.
Switch it between **Requests** and **Cost**. They can rank groups differently:
a few requests to an expensive model can cost more than many cheap ones.

![The usage report, by project](../assets/images/usage.webp){ .screenshot }

The same report on the command line:

```sh
keera usage --by project
keera usage --by model --since 30d
keera usage --by client
```

## Zoom in

Drag across a chart to zoom in on that stretch of time. Everything on the page
then shows only that stretch. Two days or less are drawn hour by hour. This
works on every chart over time: the dashboard, usage, and the page of a
project, key, model, user, filter or MCP server.

The zoom is part of the address, so you can share the link. To zoom out, click
the dates beside the time buttons, or go back in the browser.

## What a cost means

Costs come from the prices set on each model, in CHF.

- For a hosted model, this is the provider's list price; see
  [Billing](../manage/billing.md).
- For your own model, it is the
  [gateway fee](../manage/billing.md#the-gateway-fee).
- A request cut off by the client is charged on an estimate, and marked as
  such in the request log.
