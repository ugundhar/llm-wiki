---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#test-agent"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Test Remote Agent

#### Use the sap-agent-test-remote Skill

The easiest way to test your deployed agent is by using the **sap-agent-test-remote** skill that comes pre-installed with the agent template.

How to Use

Simply type in Cline:

`Test my deployed agent`

Cline will use the **sap-agent-test-remote** skill to guide you through testing your deployed agent using the A2A protocol.

What the Skill Provides

**Important:** Skills are copied from the template at repository creation time and are **not automatically updated**. To get the latest version of skills, check the source repository and manually update the `.claude/skills/` directory.

[View Skills Repository](https://github.tools.sap/application-foundation/agent-skills)

#### Quick Start (Manual Testing)

If you prefer to test manually or want a quick verification, follow these steps:

Prerequisites:

- **IAS Access:** Valid IAS (Identity Authentication Service) credentials
- **Agent Endpoint:** The URL of your deployed agent (found in deployment logs)
- **OAuth2 Configuration:** Client ID and Client Secret for authentication

1\. Get Authentication Token:

```
curl --request POST \
  --url https://appfnddev.accounts400.ondemand.com/oauth2/token \
  --header 'accept: application/json' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data grant_type=client_credentials \
  --data token_format=bearer \
  --data client_id=8634ee6e-64a7-43b2-a7cf-5678d06e2ee9 \
  --data client_secret=6T_HepeT4=Z]jbzyQbvzU3hlColS-ZwmN
```

Save the `access_token` from the response for the next step.

2\. Invoke Agent Endpoint:

```
curl --request POST \
 --url https://sample-procode-agent.c-34681ce.stage.kyma.ondemand.com/ \
  --header 'authorization: Bearer <YOUR_TOKEN>' \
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
          "text": "What is App Foundation?"
        }
      ]
    }
  }
}'
```

What this does:

- Sends a test message to your deployed agent
- Uses the A2A (Agent-to-Agent) protocol format
- Asks the question: "What is App Foundation?"

#### Verify Response

Check the response from your deployed agent to ensure everything is working correctly.

Expected behavior:

- Agent responds with a valid JSON-RPC response
- Response contains the agent's answer to your question
- No authentication or connection errors

Troubleshooting:

- **401 Unauthorized:** Check your token and credentials
- **404 Not Found:** Verify the agent endpoint URL
- **500 Server Error:** Check agent logs in deployment
- **Connection refused:** Ensure agent is deployed and running

Success!

If you receive a valid response, your agent is working correctly and ready to use!

Next Step

Need to troubleshoot issues with your deployed agent? Check the debugging guide.