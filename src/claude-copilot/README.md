# Claude Code with GitHub Copilot Feature

Adds Claude Code CLI with GitHub Copilot integration to your devcontainer.

## Usage

```json
{
  "features": {
    "ghcr.io/zerolve-io/devcontainer-features/claude-copilot:1": {}
  }
}
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `model` | string | `claude-sonnet-4.5` | Primary Claude model to use |
| `haikuModel` | string | `gpt-5-mini` | Fast model for quick tasks |

## Example with Options

```json
{
  "features": {
    "ghcr.io/zerolve-io/devcontainer-features/claude-copilot:1": {
      "model": "claude-sonnet-4.5",
      "haikuModel": "gpt-5-mini"
    }
  }
}
```

## What's Included

- **copilot-api** - Proxy that connects Claude to GitHub Copilot
- **Claude Code CLI** - The `claude` command
- **Helper functions**:
  - `claudecopilot` - Start Claude Code with Copilot
  - `stopcopilot` - Stop the Copilot API proxy

## Prerequisites

- Active GitHub Copilot subscription
- Node.js feature (automatically installed if not present)

## After Installation

1. **Reload your shell** or open a new terminal
2. **Run:** `claudecopilot`
3. **Authenticate** with GitHub when prompted (first time only)
4. **Start coding** with Claude!

## Available Models

When using GitHub Copilot, you have access to:
- `claude-sonnet-4.5` - Main Claude model (default)
- `claude-haiku-4.5` - Fast Claude model
- `gpt-5-mini` - Fast GPT model (default for quick tasks)
- `gpt-4.1`, `gpt-5`, `gpt-4o` - Various GPT models
- `gemini-2.5-pro`, `gemini-3-pro-preview` - Gemini models

## Project-Specific Settings

Override settings per-project by creating `.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_MODEL": "claude-sonnet-4.5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gpt-5-mini"
  }
}
```

## Troubleshooting

### Command not found after installation

Reload your shell:
```bash
source ~/.bashrc
```

### Proxy authentication issues

Stop and restart:
```bash
stopcopilot
claudecopilot
```

### Check logs

```bash
cat /tmp/copilot-api.log
```

## Learn More

- [Main Repository](https://github.com/zerolve-io/claude-copilot-setup)
- [GitHub Copilot](https://github.com/features/copilot)
- [Claude Code](https://www.anthropic.com/news/claude-code)
