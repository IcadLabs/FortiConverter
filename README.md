# FortiConverter

OpenCode agent for FortiGate configuration migration between different hardware models
and FortiOS versions.

## Overview

FortiConverter automates the complex process of migrating FortiGate configurations from
one model to another — handling port mapping, OS version adaptation, feature
compatibility, and validation.

| Capability | Detail |
|------------|--------|
| **Hardware models** | 60F, 100E, 100F, 121G, 200F, 600F, 1801F and more |
| **OS versions** | FortiOS 7.0.x, 7.2.x, 7.4.x — auto adapts feature differences |
| **Port mapping** | Direct 1:1 matching or configurable custom mapping |
| **Version adaptation** | Strips/adds features per OS version compatibility matrix |
| **ENC password** | Detects and warns on cross-version hash incompatibility |
| **Validation** | Block balance check, object count comparison, section completeness |

## Prerequisites

### 1. Install OpenCode (Recommended: DeepSeek V4 Pro)

OpenCode is the AI coding agent that runs FortiConverter. We recommend
**DeepSeek V4 Pro** as the brain for best results with FortiGate config parsing.

```bash
# Install OpenCode
curl -fsSL https://opencode.ai/install | bash
```

```bash
# Or via Homebrew (macOS)
brew install anomalyco/tap/opencode
```

### 2. Configure DeepSeek V4 Pro as Provider

After installation, configure your DeepSeek API key:

```bash
opencode
```

In the OpenCode TUI, run the `/connect` command and select DeepSeek as your provider.
Or add directly to your config:

```json
{
  "provider": {
    "deepseek": {
      "apiKey": "sk-your-deepseek-api-key"
    }
  },
  "model": "deepseek/deepseek-v4-pro"
}
```

Save to `~/.config/opencode/opencode.json`.

### 3. Install FortiConverter Agent

```bash
# Create agent directory
mkdir -p ~/.config/opencode/agents

# Copy the agent file
cp FortiConverter.md ~/.config/opencode/agents/forticonverter.md
```

## Usage

In any OpenCode session, invoke FortiConverter with `@forticonverter`:

```
@forticonverter migrate config from FortiGate-121G 7.4.11 to FortiGate-600F 7.4.5,
source file at ~/Downloads/FGT-121G.conf
```

### Example Workflow

```
@forticonverter I want to split this FortiGate config
~/Downloads/FortiGate-121G-DJKI_7.4.conf into separate .txt files by section
(Addresses, Firewall Policy, VPN, Users, Routes, etc.)
```

```
@forticonverter migrate this 121G config to 600F. The 600F is already on
7.4.5 (backup at ~/Downloads/600F-7.4.5.conf). Adjust ports and features.
```

### Output

FortiConverter always produces a single migrated config file:

```
<Model>-<Hostname>_<Version>_migrated.conf
```

Plus a summary table of all changes applied.

## Features

### OS Version Compatibility Matrix

| Feature | 7.0.x | 7.2.x | 7.4.x |
|---------|-------|-------|-------|
| `config system federated-upgrade` | No | No | Yes |
| `config system ipam` | No | No | Yes |
| `config casb *` | No | No | Yes |
| `config virtual-patch profile` | No | No | Yes |
| `config firewall internet-service-definition` | No | No | Yes |
| `set protocol dot` (DNS-over-TLS) | No | No | Yes |
| ENC password scheme | SHA256 | SHA256 | SHA256 + suffix |

### ENC Password Warnings

FortiConverter automatically detects FortiOS version-specific password hashes and
warns you when passwords need to be manually reset after migration.

## Repository Structure

```
FortiConverter/
├── README.md              # This file
└── FortiConverter.md      # OpenCode agent definition
```

## Requirements

- OpenCode AI Coding Agent
- DeepSeek API key (V4 Pro recommended)
- FortiGate configuration files (`.conf` format)
- Python 3 (for config parsing utilities)

## License

MIT License

## Author

IcadLabs
