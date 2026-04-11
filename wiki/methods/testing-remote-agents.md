# Testing Remote Agents

**Type**: Method / Testing Practice  
**Domain**: SAP AI Agents  
**Source**: APP FND Toolkit 7 (§Test Remote Agent)

---

## Definition

Testing remote agents involves verifying that deployed agents work correctly using the A2A (Agent-to-Agent) protocol. Two approaches: automated via skill or manual curl commands.

---

## Approach 1: Use the sap-agent-test-remote Skill

The easiest way to test your deployed agent.

### How to Use

Simply type in Cline:
```
Test my deployed agent
```

Cline uses the **sap-agent-test-remote** skill to guide you through testing.

### What the Skill Provides

- Step-by-step testing instructions
- A2A protocol handling
- Credential management
- Response validation

⚠️ **Important**: Skills are copied from template at repository creation and **not automatically updated**. To get latest version, check source repository and manually update `.claude/skills/` directory.

[View Skills Repository](https://github.tools.sap/application-foundation/agent-skills)

---

## Approach 2: Manual Testing (Quick Start)

### Prerequisites

- **IAS Access**: Valid Identity Authentication Service credentials
- **Agent Endpoint**: URL of deployed agent (from deployment logs)
- **OAuth2 Configuration**: Client ID and Client Secret

### Step 1: Get Authentication Token

```bash
curl --request POST \
  --url https://appfnddev.accounts400.ondemand.com/oauth2/token \
  --header 'accept: application/json' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data grant_type=client_credentials \
  --data token_format=bearer \
  --data client_id=8634ee6e-64a7-43b2-a7cf-5678d06e2ee9 \
  --data client_secret=6T_HepeT4=Z]jbzyQbvzU3hlColS-ZwmN
```

Save the `access_token` from response.

### Step 2: Invoke Agent Endpoint

```bash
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

**What This Does**:
- Sends test message to deployed agent
- Uses A2A protocol format
- Asks: "What is App Foundation?"

---

## Verify Response

### Expected Behavior

- ✅ Agent responds with valid JSON-RPC response
- ✅ Response contains agent's answer to question
- ✅ No authentication or connection errors

### Troubleshooting

| Error | Likely Cause |
|-------|--------------|
| **401 Unauthorized** | Check token and credentials |
| **404 Not Found** | Verify agent endpoint URL |
| **500 Server Error** | Check agent logs in deployment |
| **Connection refused** | Ensure agent is deployed and running |

---

## Success Criteria

If you receive a valid response, your agent is:
- ✅ Deployed correctly
- ✅ Accessible via A2A protocol
- ✅ Processing requests
- ✅ Ready to use

---

## Next Step

Need to troubleshoot issues? Check [[agent-debugging.md|debugging guide]].

---

## Related Concepts

- [[a2a-protocol.md]] - Agent-to-Agent communication protocol
- [[local-agent-testing.md]] - Running and testing agents locally
- [[agent-debugging.md]] - Debugging deployed agents

---

**Why It Matters**: Remote testing verifies that deployment was successful and the agent is accessible. Critical before integrating with other systems or exposing to users.
