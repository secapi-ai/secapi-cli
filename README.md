# SEC API CLI

`secapi` is the command-line client for SEC filings and financial data. Use it
to retrieve filings, extract filing sections, search filing text, and run SEC
API workflows from a terminal, script, or agent.

## Install

Install the public npm package globally:

```bash
npm install -g @secapi/cli
```

Check that the API is reachable:

```bash
secapi health
```

It needs no credential. A successful response is JSON containing `"ok": true`
and exits with code `0`. This verifies API reachability only; it does not verify
your account or API key.

## Get started

Create an API key in the [SEC API developer portal](https://secapi.ai/app/api-keys),
then set it for the current shell session and retrieve a filing:

```bash
export SECAPI_API_KEY="secapi_live_..."
secapi filings latest --ticker AAPL --form 10-K --json
```

The command writes the latest matching filing response and exits `0` on
success. Add `--request-summary` when you need the request ID, trace context,
or billing headers on stderr.

## Common workflows

Extract a filing section, such as risk factors:

```bash
secapi sections get --ticker AAPL --form 10-K --section item_1a --view agent
```

Search filing text:

```bash
secapi search fulltext --q "supply chain" --form 10-K --limit 10
```

Retrieve normalized financial statements:

```bash
secapi statements get --ticker AAPL --statement all --period annual --limit 1
```

Set up the hosted MCP server for a supported agent client:

```bash
secapi mcp install --client claude-code
```

For a machine-readable command inventory, run `secapi agent-context`.

## Credentials

The CLI reads `SECAPI_API_KEY` and sends it as the `x-api-key` header. It
deliberately rejects API keys supplied as command-line arguments, which can
leak through shell history and process listings. For a runner that cannot use
environment variables, pipe a key on standard input instead:

```bash
printf '%s' "$SECAPI_API_KEY" | secapi filings latest --ticker AAPL --form 10-K --api-key-stdin
```

`--api-key-stdin` accepts no value; standard input must contain the key. Bearer
tokens are a separate authentication mode for commands that require them; do
not pass an API key as `Authorization: Bearer`.

## Discover commands

```bash
secapi --help
secapi filings latest --help
secapi examples --json=false
```

Run `secapi` without arguments from an interactive terminal to open the
terminal interface. Interactive resource commands render human-readable cards;
use `--json` when you need parseable output for scripts. Non-interactive and
piped output is JSON by default. `--output <file>` writes normal JSON or raw
output to a file with owner-only permissions.

## Failures and retries

CLI and API failures exit nonzero and print an actionable error on stderr. For
a failed read request, correct the configuration or service condition and rerun
it; use `--request-summary` to retain the request ID for support. Do not blindly
retry mutations. Check that command's `--help` first and use `--dry-run` where
the command supports it.

`secapi doctor` reports the configured origin and credential source without
printing secrets, checks health, and checks account context only when a
credential is available. `secapi support bundle` produces a redacted diagnostic
bundle for a support handoff.

## Compatibility

Install `@secapi/cli` and use `secapi` in new scripts. `omni-sec` remains a
compatibility alias.

## Help and documentation

- [SEC API documentation](https://docs.secapi.ai)
- [Developer portal](https://secapi.ai/developers)
- [Support](https://secapi.ai/support)
