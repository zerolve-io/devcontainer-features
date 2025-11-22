# DevContainer Features

Official DevContainer Features for adding Claude Code with GitHub Copilot to any project.

## Features

### `claude-copilot`

Adds Claude Code CLI with GitHub Copilot integration to your devcontainer.

**Usage:**

```json
{
  "features": {
    "ghcr.io/zerolve-io/devcontainer-features/claude-copilot:1": {}
  }
}
```

**What it provides:**
- ✅ copilot-api proxy
- ✅ Claude Code CLI (`claude` command)
- ✅ `claudecopilot` helper function
- ✅ `stopcopilot` alias
- ✅ Pre-configured settings for GitHub Copilot integration

**Options:**

```json
{
  "features": {
    "ghcr.io/zerolve-io/devcontainer-features/claude-copilot:1": {
      "model": "claude-sonnet-4.5",
      "haiku-model": "gpt-5-mini"
    }
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `model` | `claude-sonnet-4.5` | Primary Claude model to use |
| `haiku-model` | `gpt-5-mini` | Fast model for quick tasks |

## Requirements

- Active GitHub Copilot subscription
- Docker or compatible container runtime

## Quick Start

1. Add the feature to your `.devcontainer/devcontainer.json`
2. Rebuild your container
3. Run `claudecopilot` in the terminal
4. Authenticate with GitHub when prompted

## Documentation

See the main repository for full documentation:
https://github.com/zerolve-io/claude-copilot-setup

## License

MIT
