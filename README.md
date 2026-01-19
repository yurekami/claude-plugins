# Yurekami's Claude Code Plugins

A marketplace of Claude Code plugins for escaping AI sameness and unlocking creative diversity.

## Installation

Add this marketplace to Claude Code:

```bash
/plugin marketplace add yurekami/claude-plugins
```

## Available Plugins

### anti-sameness

Escape mode collapse with Verbalized Sampling techniques.

**Install:**
```bash
/plugin install anti-sameness@yurekami/claude-plugins
```

**Features:**
- 7 Skills (auto-triggered based on context)
- 6 Slash Commands

**Commands:**
| Command | Description |
|---------|-------------|
| `/anti-sameness:diverge [task]` | General Verbalized Sampling |
| `/anti-sameness:design [task]` | UI/UX design diversification |
| `/anti-sameness:write [task]` | Creative writing without cliches |
| `/anti-sameness:brainstorm [task]` | Ideation across multiple frames |
| `/anti-sameness:vuln [target]` | LLM vulnerability research |
| `/anti-sameness:help` | Show all commands |

**Skills:**
- `verbalized-sampling` - General creative diversity
- `design-diverge` - Non-generic UI/UX designs
- `creative-writing-diverge` - Non-generic prose
- `brainstorm-diverge` - Diverse ideation
- `llm-vuln-research` - Security vulnerability research
- `code-context-bundling` - XML bundling for LLM analysis
- `false-positive-farming` - Triage strategy for findings

## The Core Concept

Instead of asking for ONE output from the model's collapsed mode, ask it to describe its ENTIRE DISTRIBUTION over possible outputs with Typicality Scores (T-scores).

**The 4-Step Loop:**
1. **Identify the Default** - State the obvious/typical response
2. **Forbid It** - Make that default off-limits
3. **Generate Alternatives** - Create options with T-scores (0-1)
4. **Select for Creativity** - Pick lowest T-score that meets requirements

## Contributing

Want to add a plugin to this marketplace? Open a PR adding your plugin to `.claude-plugin/marketplace.json`.

## License

MIT
