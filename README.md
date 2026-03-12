# MIO Agent Templates

Community catalog of agent templates for the [MIO Orchestration Platform](https://aiagentworkbench.com/developers). Agent templates define complete AI personas with skills, personality, and default settings.

## What is an Agent Template?

An **agent template** = **skills** + **personality** (SOUL.md) + **first-run guide** (BOOT.md)

Templates let users create production-ready AI agents in one click. MIO resolves all skill and plugin dependencies automatically.

## Available Templates

| Template | Description | Skills | Style |
|---|---|---|---|
| `research-assistant` | Thorough researcher with web synthesis | web-research | professional / helpful |
| `devops-bot` | Infrastructure monitoring and automation | system-admin | concise / technical |
| `social-media-manager` | Creative content strategist | social-media, communication | creative / enthusiastic |

## Directory Structure

```
templates/
├── research-assistant/
│   ├── agent.json        ← manifest
│   ├── SOUL.md           ← agent identity & personality
│   └── BOOT.md           ← first-run instructions
├── devops-bot/
│   ├── agent.json
│   ├── SOUL.md
│   └── BOOT.md
└── catalog.json           ← auto-generated index
```

## Adding a Template

1. **Design your agent** following the [Agent Template Guide](https://aiagentworkbench.com/developers/docs)
2. **Write `agent.json`** declaring skill dependencies and defaults
3. **Write `SOUL.md`** defining the agent's identity, personality, and boundaries
4. **Write `BOOT.md`** with a welcome message and getting-started examples
5. **Validate** with `mio_test --validate-agent agent.json`
6. **Fork this repo** and add your template directory under `templates/`
7. **Open a PR** — CI validates automatically

## Agent Manifest

Every template needs an `agent.json`:

```json
{
  "id": "my-agent",
  "name": "My Agent",
  "version": "1.0.0",
  "vendor": "Your Name",
  "description": "What this agent does",
  "skills": {
    "required": ["skill-a"],
    "suggested": ["skill-b"]
  },
  "personality": {
    "soul_md": "SOUL.md",
    "boot_md": "BOOT.md",
    "style": "professional",
    "tone": "helpful"
  },
  "defaults": {
    "model": "auto",
    "temperature": 0.3
  }
}
```

See the [Agent Template Spec](https://github.com/octal-networks/mio-plugin-sdk/blob/main/docs/AGENT_TEMPLATE_SPEC.md) for the full schema.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Links

- [MIO Plugin SDK](https://github.com/octal-networks/mio-plugin-sdk)
- [Plugin Catalog](https://github.com/octal-networks/mio-plugins)
- [Skills Catalog](https://github.com/octal-networks/mio-skills)
- [Developer Portal](https://aiagentworkbench.com/developers)
