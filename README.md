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

In Claude Code, as a plugin from this repository's marketplace:

```
/plugin install almyty --marketplace almyty-inc/skills
```

Or copy `skills/almyty/` into your agent's skills directory, for example `.claude/skills/` or `.agents/skills/`.

The skill uses the almyty CLIs from npm (`@almyty/auth`, `@almyty/agents`, `@almyty/chat`, `@almyty/skills`, `@almyty/mcp-server`). They need Node.js and an almyty account; `npx @almyty/auth login` signs in once for all of them.

To install the tools of your own almyty gateways as skills, use [`@almyty/skills`](https://docs.almyty.com/cli/skills):

```bash
npx @almyty/skills install <org>/<gateway>
```

## Links

- Documentation: https://docs.almyty.com
- CLI reference: https://docs.almyty.com/cli
- Source: https://github.com/almyty-inc/almyty

## License

MIT-0 (MIT No Attribution)
