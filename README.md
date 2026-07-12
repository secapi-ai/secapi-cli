# SEC API CLI

`secapi` is a command-line client for retrieving SEC filings and related SEC
data from terminals, scripts, and agent workflows.

## Install

Install the public npm package globally:

```bash
npm install -g @secapi/cli
```

Verify that the CLI can reach the SEC API:

```bash
secapi health
```

`health` does not require authentication.

## First request

Create an API key in the [SEC API developer portal](https://secapi.ai/developers),
then set it for the current shell session:

```bash
export SECAPI_API_KEY="secapi_live_..."
secapi filings latest --ticker AAPL --form 10-K --json
```

This keeps the key out of command flags and source files. The command writes a
JSON response for Apple's latest matching annual filing. To retrieve a filing
section from the same issuer, such as risk factors, run:

```bash
secapi sections get --ticker AAPL --form 10-K --section item_1a --view agent
```

The CLI deliberately rejects API keys supplied as command-line arguments. For
non-interactive runners that cannot use environment variables, pipe the key to
standard input with `--api-key-stdin`; see command help for the exact usage.

## Discover commands

```bash
secapi --help
secapi filings latest --help
secapi examples --json=false
```

Run `secapi` without arguments from an interactive terminal to open the
terminal interface. Pipes, `--json`, and `--output` suppress rich TTY
rendering for resource commands; `--output` writes that command's normal JSON
or raw output. A plain interactive TTY uses rich rendering.

## Compatibility and status

The published package is `@secapi/cli` (version `1.3.0` in this release).
Use `secapi` in new scripts. The package also provides `omni-sec` as a
compatibility alias. The package metadata does not declare a Node.js version
range.

## Help and documentation

- [SEC API documentation](https://docs.secapi.ai)
- [Developer portal](https://secapi.ai/developers)
- [Support](https://secapi.ai/support)
