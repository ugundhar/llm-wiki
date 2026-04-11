---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#local-testing"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Run Locally

#### Use the sap-agent-run-local Skill

The easiest way to run your agent locally is by using the **sap-agent-run-local** skill that comes pre-installed with the agent template.

How to Use

Simply type in Cline:

`Run my agent locally`

Cline will use the **sap-agent-run-local** skill to guide you through the entire setup process, including environment configuration, dependency installation, and running the agent.

What the Skill Provides

- Step-by-step instructions for your specific OS (Mac, Linux, or Windows)
- Environment setup with Artifactory and AI Core credentials
- Choice between Docker or Python virtual environment (.venv)
- Dependency installation from SAP Artifactory
- Running the agent with proper configuration

**Important:** Skills are copied from the template at repository creation time and are **not automatically updated**. To get the latest version of skills, check the source repository and manually update the `.claude/skills/` directory.

[View Skills Repository](https://github.tools.sap/application-foundation/agent-skills)

#### Quick Start (Manual Setup)

If you prefer to run your agent manually or want a quick test, follow these steps:

🎉 Simplified Setup with Open Source SDK

The SAP Cloud SDK is now open source! Installation is much simpler - no Artifactory credentials needed.

Prerequisites:

- Python 3.11+ installed on your system
- AI Core credentials (if using AI features)

Environment Setup:

Create `app/.env.local` with:

```
AICORE_CLIENT_ID=<your-client-id>
AICORE_CLIENT_SECRET=<your-client-secret>
AICORE_AUTH_URL=<your-auth-url>
AICORE_BASE_URL=<your-base-url>
AICORE_GROUP=<your-group>
```

Install dependencies:

```
pip3 install -r requirements.txt
```

Run the agent:

```
python3 app/main.py --host 0.0.0.0 --port 9000
```

#### Test Your Local Agent

Once your agent is running locally, verify it's working correctly.

Check agent descriptor:

```
curl http://localhost:9000/.well-known/agent.json
```

Send a message to your agent:

```
curl --request POST \
  --url http://localhost:9000/ \
  --header 'content-type: application/json' \
  --data '{
  "jsonrpc": "2.0",
  "method": "message/send",
  "id": "test-1",
  "params": {
    "message": {
      "messageId": "msg-001",
      "role": "user",
      "parts": [
        {
          "kind": "text",
          "text": "Hello, what can you help me with?"
        }
      ]
    }
  }
}'
```

Testing checklist:

- Verify agent responds with expected output
- Check console logs for any errors or warnings
- Test different input scenarios and edge cases
- Monitor response times and performance

Ready to Deploy!

Once your local tests pass, commit your changes and push to trigger the CI/CD pipeline for deployment.

Next Step

Once your local tests pass, deploy your agent and test it remotely.