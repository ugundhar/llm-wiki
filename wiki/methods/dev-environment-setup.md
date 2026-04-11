# Development Environment Setup

**Type**: Method / Setup Guide  
**Domain**: SAP AI Agents  
**Source**: APP FND Toolkit 11 (§Development Environment Setup)

---

## Overview

Complete guide for setting up VS Code, Cline extension, and SAP AI Core API configuration for agent development.

---

## Step 1: Install VS Code

### Windows (with WSL)

⚠️ **Windows Users**: Strongly recommend using **WSL (Windows Subsystem for Linux)** for better compatibility with development tools.

**Installation via Winget**:
```powershell
# Open Windows Terminal or PowerShell
winget install -e --id Microsoft.VisualStudioCode
# Launch VS Code from Start Menu
```

### macOS (Homebrew)

```bash
# Open Terminal
# Ensure Homebrew is installed
brew install --cask visual-studio-code
# Open VS Code from Applications
```

### Official Download

[https://code.visualstudio.com/download](https://code.visualstudio.com/download)

---

## Step 2: Setup Cline Extension

**Cline** is an AI coding assistant extension for VS Code.

### Install via VS Code

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Search for "Cline"
4. Click "Install" on the Cline extension
5. Reload VS Code if prompted

[VS Code Marketplace - Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)

---

## Step 3: Configure SAP AI Core API in Cline

Add your SAP AI Core API configuration to Cline for secure service calls.

### How to Get SAP AI Core Credentials

🔒 **Administrator Access Required** - Only subaccount admin can view service binding credentials.

**Steps**:
1. Open BTP Cockpit → Navigate to your **Subaccount**
2. Go to **Services** → **Instances and Subscriptions**
3. Search for **'aicore-instance'**
4. Click instance → Open **binding** to view credentials

### Add Configuration to Cline

1. Open VS Code Settings → Locate "Cline" section
2. Find API configuration for external services
3. Choose appropriate region from table below
4. Paste JSON and replace placeholders with your Service Key values

#### US East (Virginia)

```json
{
  "sapAiCore": {
    "baseUrl": "https://api.ai.prod.us-east-1.aws.ml.hana.ondemand.com",
    "resourceGroup": "default",
    "oauth": {
      "tokenUrl": "https://aicore-us10-allin-1234567.authentication.us10.hana.ondemand.com",
      "clientId": "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",
      "clientSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    }
  }
}
```

#### Europe (Frankfurt)

```json
{
  "sapAiCore": {
    "baseUrl": "https://api.ai.intprod-eu12.eu-central-1.aws.ml.hana.ondemand.com",
    "resourceGroup": "default",
    "oauth": {
      "tokenUrl": "https://wdf-agent-workshop-eu12-157071.authentication.eu12.hana.ondemand.com",
      "clientId": "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",
      "clientSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    }
  }
}
```

⚠️ **Warning**: These example credentials will be revoked on January 30, 2026. Use your own credentials.

### Verify Configuration

After saving, test a simple API call within Cline to verify connectivity to SAP AI Core.

---

## Security Best Practices

- 🔒 Store secrets securely; **do not commit to source control**
- 🔄 Rotate credentials periodically per organizational policy
- 🌍 Use environment-specific keys (dev/stage/prod)

---

## Recommended Terminal Settings

For optimal performance with Cline, configure in **Terminal** tab:

| Setting | Value |
|---------|-------|
| **Default Terminal** | zsh |
| **Shell Integration Timeout** | 300 |
| **Enable Aggressive Terminal Reuse** | ❌ Unchecked (disabled) |
| **Terminal Mode** | Background Execution |
| **Terminal Output Limit** | 5000 |

---

## Related Concepts

- [[sap-ai-core.md]] - SAP's AI/ML service being configured
- [[app-fnd-toolkit.md]] - Complete training course (Module 2.2)
- [[local-agent-testing.md]] - Using the environment for local development

---

**Why It Matters**: Proper environment setup is the foundation for productive agent development. Cline + SAP AI Core enables AI-assisted coding with access to SAP's LLM infrastructure.
