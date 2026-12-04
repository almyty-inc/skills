# More almyty commands

Each package also works through the umbrella binary: `npx @almyty/credentials@1.5.18 list` is the same as `almyty credentials list`. Run any command with `--help` for its full options.

## Credentials (`@almyty/credentials@1.5.18`)

Keys, tokens and sign-ins for the services agents, tools and models use. The secret is stored encrypted in almyty and is never returned.

```bash
npx @almyty/credentials@1.5.18 services                  # services a credential can be added for
npx @almyty/credentials@1.5.18 services --kind inference # filter: inference|deployment|memory|mcp|tool_source|channel|cloud|registry
npx @almyty/credentials@1.5.18 list                      # every credential, with whether it works
npx @almyty/credentials@1.5.18 get <id>
npx @almyty/credentials@1.5.18 add <service>             # prompts for each field; secrets are not echoed
npx @almyty/credentials@1.5.18 add <service> --open      # a sign-in service: opens the browser
npx @almyty/credentials@1.5.18 validate <id>             # check it with the service again
npx @almyty/credentials@1.5.18 grants <id>               # who may use it
```

`add` and `rotate` are for the user to run, because they prompt for secrets. To supply fields without a prompt use `--input-file <path>` or `--input-stdin`; `--input '<json>'` accepts non-secret fields only.

## Models (`@almyty/models@1.5.18`)

```bash
npx @almyty/models@1.5.18 list --selectable   # models that can be used now
npx @almyty/models@1.5.18 get <id>            # one model: capabilities, pricing, last check
npx @almyty/models@1.5.18 sync                # import what each connected provider lists
npx @almyty/models@1.5.18 validate <id>       # one real short call through the model
npx @almyty/models@1.5.18 route --objective cheapest --needs tools
                                       # which model a policy would choose, and why others were rejected
```

`list` says for each model whether it is selectable, or why not.

## Runner (`@almyty/runner@1.5.18`)

A runner is a daemon that lets almyty agents run work on this machine.

```bash
npx @almyty/runner@1.5.18 start --name my-laptop
npx @almyty/runner@1.5.18 status
npx @almyty/runner@1.5.18 stop
```

The runner's exit codes differ from the other CLIs: 1 means the command ran and failed, 2 is a usage error.

## Serving

```bash
npx @almyty/mcp-server@1.5.18 <org>/<gateway>   # MCP over stdio, for an MCP client to launch
npx @almyty/mcp-server@1.5.18                   # every gateway the token can see
```

Environment for `@almyty/mcp-server@1.5.18`: `ALMYTY_MODE` (`skill-first`, the default, or `full`), `ALMYTY_GATEWAY_ID` (`org/gateway`, instead of the argument), `ALMYTY_URL`, `ALMYTY_TOKEN`.

## Environment (all CLIs)

| Variable | Use |
|----------|-----|
| `ALMYTY_TOKEN` | Token, instead of `~/.almyty/credentials.json` |
| `ALMYTY_URL` | API URL, for a self-hosted instance |
| `NO_COLOR` | Honoured |
