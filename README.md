# almyty skills

Agent Skills for [almyty](https://almyty.com): build your team's AI assistant with the models and tools you choose, then use it in Slack, web chat or your application.

The skills follow the [Agent Skills](https://agentskills.io) format, so any coding agent that reads `SKILL.md` files can use them.

| Skill | What it teaches a coding agent |
|-------|--------------------------------|
| [almyty](skills/almyty/SKILL.md) | Use almyty from the terminal: log in, list and run agents, follow their runs, install a gateway's API tools as skills, and connect almyty to an MCP client |

## Install

With the [skills](https://skills.sh) CLI:

```bash
npx skills add almyty-inc/skills
```

Or copy `skills/almyty/` into your agent's skills directory, for example `.claude/skills/` or `.agents/skills/`.

The skill uses the almyty CLIs from npm (`@almyty/auth`, `@almyty/agents`, `@almyty/chat`, `@almyty/skills`, `@almyty/mcp-server`). They need Node.js and an almyty account. Run `npx @almyty/auth@1.5.18 login` to sign in once for all of them.

To install the tools of your own almyty gateways as skills, use [`@almyty/skills`](https://docs.almyty.com/cli/skills):

```bash
npx @almyty/skills@1.5.18 install <org>/<gateway>
```

## Plugin package

To install from a checkout of this version, run these commands from its root:

```bash
claude plugin marketplace add .
claude plugin install almyty@almyty-inc
claude plugin details almyty
```

This repository also packages the skill for coding agents, with a Claude manifest and a portable Agent Plugins manifest. The skill needs a terminal with Node.js, network access and browser login. It can list and run existing almyty agents, follow their runs and install gateway tools as skills. Package commands are pinned to almyty CLI version 1.5.18.

This package does not provide a shared remote MCP connector for ordinary web chat. A ChatGPT or Claude directory connection with browser signup, organization selection and return to chat is a separate release requirement. No public directory approval is claimed.

Commands fetch the named packages from npm and contact the almyty API, or a self-hosted API the user selects. Login opens the user's browser and stores credentials locally; the skill never asks for a token in chat. Running an agent can call its configured models and tools and incur their normal costs. Installing gateway skills writes files only to the selected agent directory. No hooks or background processes run on plugin installation.

## Links

- Documentation: https://docs.almyty.com
- CLI reference: https://docs.almyty.com/cli
- Source: https://github.com/almyty-inc/almyty

## License

MIT-0 (MIT No Attribution)
