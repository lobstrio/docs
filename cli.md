---
title: CLI
description: lobstr, lobstr.io from your terminal. One line to install, a sign-in without a key, operations as JSON, the account you are signed in to in Chrome connected in one command, and lobstr.io added to your AI apps.
---

One binary for macOS and Linux, open source under Apache 2.0: [lobstrio/cli](https://github.com/lobstrio/cli).

## Install

```bash
curl -fsSL https://lobstr.io/install | sh
```

It downloads the binary for your system, checks it against its checksum, and puts it in `$HOME/.lobstr/bin`. No sudo, nothing else to install. The same line updates it, and so does `lobstr update`.

## Sign in

```bash
lobstr login
```

lobstr shows a 6-digit code and opens app.lobstr.io: sign in there, or sign up (100 credits a month, no card), type the code, and the terminal is connected. No key to copy. `lobstr login --key` takes a key you paste instead, and `LOBSTR_API_KEY`, when set, is used before either.

## Run an operation

```bash
lobstr find google maps
lobstr get google_maps/places/search
lobstr run google_maps/places/search query="bakeries in Austin, TX" --limit 5 --fields name,phone
```

`find` lists the operations that hold every word, with their price. `get` gives one's options, the fields of its records and its errors. `run` runs it: one call, one page, JSON out.

Options are `key=value`. The value is read as JSON when it is valid JSON (`5`, `true`, `["a","b"]`), else as a string; dotted keys nest (`near.lat=30.27`).

<ParamField body="--limit" type="number">
Only the first records of a page.
</ParamField>
<ParamField body="--fields" type="string">
Only these fields of each record, as `name,phone`.
</ParamField>
<ParamField body="--all" type="flag">
Every page. Each page is a call, at the operation's price: [Pagination](/pagination).
</ParamField>
<ParamField body="--max-records" type="number">
Stop after that many records. Implies `--all`.
</ParamField>
<ParamField body="--jsonl" type="flag">
The records only, one a line.
</ParamField>

The answer goes to stdout: indented on a terminal, on one line when piped. What it cost and what is left go to stderr, so a pipe gets the data alone:

```bash
lobstr run google_maps/reviews/list place=ChIJCar0f49ZwokR6ozLV-dHNTE --all --max-records 100 --jsonl > reviews.jsonl
```

## Connect an account

Some operations run on [your own account](/accounts) of a site. One command connects the one you use in Chrome:

```bash
lobstr accounts connect amazon
```

```text
✓ Amazon connected in 1.4 s

  Account   Ada (amazon.com, A2C4E6G8I0K2M4)
  ID        acc_7hq2kd5w3b6x4n2m

  Runs on it: amazon/reviews/list
```

No extension to install, no cookie to copy, no password asked. What it does:

1. It looks in Chrome's profiles for the one signed in to the site. When several are, it asks which one: `--profile Work`. When none is, it opens the site in your Chrome: sign in as usual, with your saved passwords, and lobstr goes on by itself as soon as Chrome has saved the sign-in, within 30 seconds.
2. It reads that site's cookies, and only that site's, from Chrome's store, opened read-only. On macOS the system asks for your Mac password the first time: choose **Always Allow** and the next times are instant.
3. It sends them to [`POST /v2/accounts`](/reference/accounts) with the browser's own identity (its user agent, languages and client hints). The site checks the session at once, and the account is kept only once the site accepted it.

Nothing of the session is printed or written to disk. `--dry-run` says what would be sent, names only, without reading a value or sending anything.

<ParamField body="--profile" type="string">
The Chrome profile to read, by its name or its folder (`Profile 4`).
</ParamField>
<ParamField body="--wait" type="flag">
For an agent: when no one is signed in, open the site and wait for the person to sign in. A terminal waits without it.
</ParamField>
<ParamField body="--country" type="string">
The country you use the account from, as `FR` or `US`. Left out, it is the country you connect from.
</ParamField>

Amazon, Facebook, Leboncoin, Pinterest and X connect this way. Each Amazon store is its own account: `lobstr accounts connect amazon.fr`. LinkedIn and Sales Navigator connect through the [extension](/accounts) for now.

```bash
lobstr accounts              # your connected accounts
lobstr accounts rm acc_...   # remove one
```

## Add lobstr.io to your AI apps

```bash
lobstr connect
```

```text
✓ Claude Code  added · sign in: claude mcp login lobstr-io
✓ Codex        already there
✓ Cursor       added · restart Cursor, then Connect on lobstr-io in its MCP settings
✓ VS Code      added
```

It finds the AI apps on your machine and adds the [MCP server](/agents) to each: Claude Code, Codex, Cursor, VS Code, Gemini CLI, Grok, Hermes, Devin and Claude. Each app signs you in to lobstr.io the first time a tool needs your account.

Each app gets the server the way its own documentation says: through its own command, or by one key set in its settings file, the rest left as it was. `lobstr connect cursor` does one app; `--dry-run` says what would be run or written and changes nothing.

## For agents

Every command works without a terminal.

- `--json` gives data only, on one line, and errors as `{"error": {"code", "message", "hint"}}` on stderr.
- Exit codes: `0`, `1` when the API or the machine said no, `2` for a mistake in the command line.
- An agent signs its person in with `lobstr login ada@example.com --no-browser --json`: it prints the link and the code to hand over, then waits.

```bash
lobstr find reviews --json | jq -r '.[].id'
```

## Every command

<ResponseField name="lobstr login" type="command">
Sign in with a code. `--key` to paste a key, `--no-browser` to print the link.
</ResponseField>
<ResponseField name="lobstr find" type="command">
The operations that hold every word, with their price. No key needed.
</ResponseField>
<ResponseField name="lobstr get" type="command">
An operation's options, record and errors. The contract as JSON with `--json`. No key needed.
</ResponseField>
<ResponseField name="lobstr run" type="command">
Run an operation.
</ResponseField>
<ResponseField name="lobstr balance" type="command">
Your credits, and the price of one on your plan.
</ResponseField>
<ResponseField name="lobstr runs" type="command">
Your last calls, newest first.
</ResponseField>
<ResponseField name="lobstr accounts" type="command">
Your connected accounts; `connect <site>` adds one, `rm <id>` removes one.
</ResponseField>
<ResponseField name="lobstr connect" type="command">
Add lobstr.io to your AI apps.
</ResponseField>
<ResponseField name="lobstr feedback" type="command">
Tell lobstr.io's team what went wrong or what you need. Free.
</ResponseField>
<ResponseField name="lobstr whoami" type="command">
The account this terminal is signed in to. `lobstr logout` forgets it.
</ResponseField>
