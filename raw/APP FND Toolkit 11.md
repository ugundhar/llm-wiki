---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#dev-env"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Development Environment Setup

#### Install VS Code

Install Visual Studio Code on your machine. Follow the simple installation steps for Windows or macOS.

**Windows Users:** We strongly recommend using WSL (Windows Subsystem for Linux) for development. WSL provides a Linux environment that ensures better compatibility with development tools and workflows. Install WSL first, then install VS Code and follow all subsequent steps within your WSL environment.

⊞

##### Windows (Winget)

1. 1\. Open Windows Terminal or PowerShell
2. 2\. Run the command below
3. 3\. Launch VS Code from Start Menu

`winget install -e --id Microsoft.VisualStudioCode`



##### macOS (Homebrew)

1. 1\. Open Terminal
2. 2\. Ensure Homebrew is installed
3. 3\. Run the command below
4. 4\. Open VS Code from Applications

`brew install --cask visual-studio-code`

Official Download

[https://code.visualstudio.com/download](https://code.visualstudio.com/download)

#### Setup Cline (VS Code Extension)

Install Cline, an AI coding assistant extension in VS Code.

##### Install via VS Code

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "Cline"
4. Click "Install" on the Cline extension
5. Reload VS Code if prompted

Marketplace

[Search Cline on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)

#### Configure SAP AI Core API in Cline

Add your SAP AI Core API configuration to Cline so it can securely call your AI Core services.

##### How to get SAP AI Core credentials

To obtain your SAP AI Core service credentials, follow these steps:

1. Open the Subaccount
	Navigate to your BTP subaccount in the SAP BTP Cockpit
2. Go to Services → Instances and Subscriptions
	Find the services section in the left navigation menu
3. Search for 'aicore-instance'
	Locate the AI Core service instance in the list
4. Open the binding
	Click on the instance to view and access the service binding credentials

🔒 Administrator Access Required

Only the **subaccount administrator** can view the service binding credentials. If you don't have administrator access, contact your subaccount admin to obtain the credentials.

##### Add config to Cline

1. Open VS Code Settings and locate the "Cline" section
2. Find API configuration or plugin settings for external services
3. Choose the appropriate credentials for your region from the table below
4. Paste the JSON and replace placeholders with your Service Key values

| US East (Virginia) | ``` {   "sapAiCore": {     "baseUrl": "https://api.ai.prod.us-east-1.aws.ml.hana.ondemand.com",     "resourceGroup": "default",     "oauth": {       "tokenUrl": "https://aicore-us10-allin-1234567.authentication.us10.hana.ondemand.com",       "clientId": "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",       "clientSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"     }   } } ``` |
| --- | --- |
| Europe (Frankfurt) | ``` {   "sapAiCore": {     "baseUrl": "https://api.ai.intprod-eu12.eu-central-1.aws.ml.hana.ondemand.com",     "resourceGroup": "default",     "oauth": {       "tokenUrl": "https://wdf-agent-workshop-eu12-157071.authentication.eu12.hana.ondemand.com",       "clientId": "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",       "clientSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"     }   } } ``` |

After saving, test a simple API call or command within Cline to verify connectivity to SAP AI Core.

**Warning:** These credentials will be revoked on January 30, 2026. Please rotate to your own credentials before this date.

##### Security Notes

- Store secrets securely; do not commit to source control
- Rotate credentials periodically per organizational policy
- Use environment-specific keys (dev/stage/prod)

Recommended Terminal Settings

For optimal performance with Cline, configure the following settings in the **Terminal** tab of Cline settings:

- **Default Terminal:** zsh
- **Shell Integration Timeout:** 300
- **Enable Aggressive Terminal Reuse:** Unchecked (disabled)
- **Terminal Mode:** Background Execution
- **Terminal Output Limit:** 5000