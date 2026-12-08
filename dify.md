---
title: Dify
description: The lobstr.io plugin on the Dify Marketplace. It gives a Dify agent five tools, and runs any operation as a step of a workflow. You give your API key once.
---

## Install

<Steps>
<Step title="Install the plugin">

In Dify, open **Marketplace**, search for **lobstr.io** and click **Install**. You can also install it from [its page](https://marketplace.dify.ai/plugin/lobstrio/lobstr-io). It works on Dify Cloud and on a self-hosted Dify, 1.0 or later.

</Step>
<Step title="Authorize it with your API key">

Your key is in the app, under [API](https://app.lobstr.io/dashboard/api). The free plan has 100 credits a month, no card needed.

In Dify, open **Integrations**, then **Tools**, and click lobstr.io. Click **API Key Authorization Configuration**, paste your key in **lobstr.io API key** and save. Dify checks the key by reading your balance, which is free. The key is then stored encrypted, and every member of the workspace can use the tools.

</Step>
</Steps>

## In an agent

Add the lobstr.io tools to an Agent app, or to an **Agent** node in a workflow, and ask:

> The 5 best-rated bakeries in Austin, TX, with their phone number.

The agent finds `google_maps/places/search`, reads its options, and runs it with only the fields it needs: `name,rating,phone`. That costs 1 credit. To get more places, it runs it again with the answer's `next`, at 1 credit a page.

## In a workflow

Add the **Run an operation** tool as a node:

| Field | Value |
| --- | --- |
| Operation | `google_maps/places/search` |
| Options | `{"query": "bakeries in Austin, TX"}` |
| Fields | `name,rating,phone,address.full`. Leave it empty to get every field. |
| Limit | `10` |

To put a variable from an earlier node in a field, type `/` and pick it.

The node's `json` output holds `results` (the records), `count`, `cost`, `balance` and `next`. If the call fails, for example on a wrong option or when no credits are left, the node fails with lobstr.io's error message and a link to its doc.

## The tools

These are the same five tools as the [MCP server](/agents):

<ResponseField name="Find operations" type="tool">
Finds the operations that return the data you need, from a plain-words description, with their price. Free.
</ResponseField>
<ResponseField name="Get an operation" type="tool">
Gives one operation's options, the fields of its records, and its price. Free.
</ResponseField>
<ResponseField name="Run an operation" type="tool">
Returns one page of records, with `count`, `cost`, `balance` and `next`, the call for the following page. Use `fields` to keep only the fields you need, and `limit` to keep only the first N records.
</ResponseField>
<ResponseField name="Get the balance" type="tool">
Gives the credits your account can spend now, and your plan. Free.
</ResponseField>
<ResponseField name="Send feedback" type="tool">
Sends a problem or a request to lobstr.io's team. Free.
</ResponseField>

## What it costs

- Running an operation costs that operation's credits, for each page. `google_maps/places/search` costs 1 credit for up to 20 places. See every operation and its price in [Operations](/operations).
- Finding and reading operations, checking the balance and sending feedback are free. An empty page and a failed call are free too.
- The model your agent uses is billed by Dify or by its provider, not by lobstr.io.

The plugin's code is open: [lobstrio/lobstr-mcp](https://github.com/lobstrio/lobstr-mcp/tree/main/dify-plugin).
