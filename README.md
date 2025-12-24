# PIM-Azure

PowerShell script for managing Azure Privileged Identity Management (PIM) role activations with an interactive terminal UI.

## Overview

Self-service tool to activate and deactivate eligible Azure Resource roles (subscriptions, resource groups, resources) directly from the command line.

## Features

- **Interactive Checkbox UI** - Navigate and multi-select roles with keyboard controls
- **Self-Activation** - Activate eligible PIM roles with custom justification and duration
- **Self-Deactivation** - Deactivate active roles with 5-minute rule countdown handling
- **Multi-Subscription Support** - Query and manage roles across multiple Azure subscriptions
- **Role Caching** - Performance-optimized with intelligent caching (60-80% faster repeated calls)
- **MFA Enforced** - Secure authentication via Azure AD / MSAL browser login

## Script

| Script | Purpose |
|--------|---------|
| `PIM-Azure-Resources-SelfActivate.ps1` | Manage Azure Resource PIM roles (Subscriptions, Resource Groups, Resources) |

## Requirements

- **PowerShell 5.1+** (PowerShell 7+ recommended for parallel processing)
- **Az PowerShell Module**
- Eligible PIM role assignments in your Azure tenant

## Installation

1. Clone the repository:
   ```powershell
   git clone https://github.com/markorr321/Azure-PIM.git
   ```

2. Install required module:
   ```powershell
   Install-Module -Name Az -Scope CurrentUser
   ```

## Usage

```powershell
.\PIM-Azure-Resources-SelfActivate.ps1
```

## Keyboard Controls

| Key | Action |
|-----|--------|
| `↑` / `↓` | Navigate through roles |
| `SPACE` | Toggle selection |
| `ENTER` | Confirm selection |
| `Ctrl+A` | Select all |
| `Ctrl+D` | Deselect all |
| `Ctrl+Q` | Exit application |
| `ESC` | Cancel current operation |

## License

MIT License
