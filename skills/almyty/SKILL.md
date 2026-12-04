---
name: almyty
description: Use almyty from the terminal. Log in, list and run almyty agents, follow and inspect their runs, chat with an agent, install a gateway's API tools as skills into coding agents, and connect almyty gateways to an MCP client. Use when the user mentions almyty, an almyty agent, gateway, skill or org/gateway reference, or wants to call their company's APIs through almyty.
license: MIT-0
compatibility: Requires Node.js with npx and network access to the almyty API (https://api.almyty.com by default, or a self-hosted instance). Logging in opens a browser once.
metadata:
  author: almyty-inc
  homepage: https://almyty.com
  docs: https://docs.almyty.com
---

# almyty

almyty is a platform for building AI agents from your own APIs and the models you choose. Agents, gateways (published sets of tools) and credentials are set up in the web app at https://app.almyty.com. From the terminal you use them through a set of small CLIs, all published on npm under `@almyty/`.

Every CLI reads the same credentials file, `~/.almyty/credentials.json`, so one login covers all of them.

## 1. Log in

Check first; log in only when needed:

```bash
npx @almyty/auth@1.5.18 whoami --verify
```

If that exits with code 3 (not authenticated), ask the user to log in. Login opens a browser for the user to sign in; do not try to complete it yourself:

```bash
npx @almyty/auth@1.5.18 login
npx @almyty/auth@1.5.18 login --no-browser                    # print the URL instead of opening a browser
npx @almyty/auth@1.5.18 login --api https://api.example.com --frontend https://app.example.com   # self-hosted
```

In CI, set `ALMYTY_TOKEN` (and `ALMYTY_URL` for a self-hosted API) instead of logging in. Never print, log or commit the token.

## 2. Agents

```bash
npx @almyty/agents@1.5.18 list                        # agents in the organization
npx @almyty/agents@1.5.18 get <name|id>               # mode (workflow or autonomous), status, tools
npx @almyty/agents@1.5.18 run <name|id> --input '"Summarise open tickets"' --watch
npx @almyty/agents@1.5.18 run <name|id> --input '{"orderId":"NW-10428"}'
```

`get` tells you the agent's mode, and the mode decides where its history is:

- Autonomous agents: `runs <agent>` lists runs, `inspect <agent> <runId>` shows steps, models, cost and error, `cancel <agent> <runId>` stops one. `run` accepts `--resume <conversation-id>`, `--max-steps <n>`, `--max-cost-cents <n>`, `--max-duration-ms <ms>`; `--watch` prints each step until the run ends (`--timeout <s>`, default 300).
- Workflow agents: `executions <agent>` lists executions, `trace <agent> <execId>` shows where the calls went.

Add `--json` to any command for machine-readable output. Prefer it when you will parse the result.

To ask an agent one question and get the answer on stdout:

```bash
npx @almyty/chat@1.5.18 <org>/<agent-slug> -m "What changed in the refund policy?"
echo "question" | npx @almyty/chat@1.5.18 <agent-slug> --stdin --json
```

Without `-m` or `--stdin`, `@almyty/chat@1.5.18` is an interactive REPL meant for a person, not for you.

## 3. Install a gateway's tools as skills

A Skills gateway turns each of its tools into a `SKILL.md` file. `@almyty/skills@1.5.18` writes those files into the coding agents in the current project.

```bash
npx @almyty/skills@1.5.18 gateways                          # gateways and the ref to install each
npx @almyty/skills@1.5.18 list <org>/<gateway>              # skills on one gateway
npx @almyty/skills@1.5.18 search "create invoice"           # search by keyword
npx @almyty/skills@1.5.18 install <org>/<gateway> --dry-run # show every file it would write
npx @almyty/skills@1.5.18 install <org>/<gateway> -a claude -a codex
npx @almyty/skills@1.5.18 run <org>/<gateway>/<skill> --someParam value   # call one tool once
npx @almyty/skills@1.5.18 installed                         # what this CLI installed here
npx @almyty/skills@1.5.18 remove                            # remove what this CLI installed here
```

A leading `@` in a ref is optional (`@acme/petstore` is the same as `acme/petstore`). Run `install` with `--dry-run` first and with an explicit `-a <agent>`, `--path <dir>` or `--yes`; without a target flag in a terminal it opens an interactive picker. Installing overwrites a `SKILL.md` of the same name in the target directory.

## 4. Connect almyty to an MCP client

Two different servers, for two different jobs:

- **A gateway's tools** (your organization's APIs). Each gateway has its own address, `https://api.almyty.com/<org>/<gateway>`, shown on the gateway's page in the app. Or run the local proxy, which serves the tools in skill-first mode (two tools, `almyty_execute` and `almyty_search`, plus skills as prompts):

  ```bash
  claude mcp add petstore --transport http https://api.almyty.com/acme/petstore
  claude mcp add petstore -- npx -y @almyty/mcp-server@1.5.18 acme/petstore
  ```

  Other clients take the same command in their config: `{"command": "npx", "args": ["-y", "@almyty/mcp-server@1.5.18", "acme/petstore"]}`. Set `ALMYTY_MODE=full` to register every tool individually instead.

- **Managing almyty itself** (create APIs, gateways and agents, run agents, decide approvals): `https://api.almyty.com/<org>/almyty`. The user signs in through the browser the first time the client connects.

  ```bash
  claude mcp add almyty --transport http https://api.almyty.com/<org>/almyty
  ```

`<org>` is the organization's slug. Ask the user for it, or read it from `npx @almyty/skills@1.5.18 gateways`.

## Exit codes

The same in every almyty CLI:

| Code | Meaning | What to do |
|------|---------|------------|
| 0 | success | |
| 1 | unexpected error | read stderr |
| 2 | usage error | check `--help` for that command |
| 3 | not authenticated | ask the user to run `npx @almyty/auth@1.5.18 login` |
| 4 | not found (agent, gateway, skill or run) | list first, then retry with the exact name |
| 5 | the operation ran and failed (for example a failed run) | inspect the run or trace |

## Rules

- Secrets (API keys, passwords, tokens) are added by the user in the web app or with `npx @almyty/credentials@1.5.18 add <service>`, which prompts for them. Never pass a secret as a command argument or tool argument, and never ask the user to paste one into the chat.
- Every command supports `--help`. When a flag is not listed here, check `--help` rather than guessing.
- The umbrella package `@almyty/cli@1.5.18` provides one `almyty` binary with the same commands (`almyty login`, `almyty agents list`, `almyty skills install ...`); use it if the user has it installed.

More commands (credentials, models, runners) are in [references/commands.md](references/commands.md). Full documentation: https://docs.almyty.com/cli
