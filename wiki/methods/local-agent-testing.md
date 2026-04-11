# Local Agent Testing

**Type**: Method / Development Practice  
**Domain**: SAP AI Agents  
**Source**: APP FND Toolkit 8 (§Run Locally)

---

## Definition

Running agents locally enables rapid development and testing without deploying to the cloud. Two approaches: automated via skill or manual setup.

---

## Approach 1: Use the sap-agent-run-local Skill

The easiest way to run your agent locally.

### How to Use

Simply type in Cline:
```
Run my agent locally
```

Cline uses the **sap-agent-run-local** skill to guide you through the entire setup process.

### What the Skill Provides

- Step-by-step instructions for your specific OS (Mac, Linux, Windows)
- Environment setup with Artifactory and AI Core credentials
- Choice between Docker or Python virtual environment (.venv)
- Dependency installation from SAP Artifactory
- Running the agent with proper configuration

⚠️ **Important**: Skills are copied from template at repository creation and **not automatically updated**. To get latest version, check source repository and manually update `.claude/skills/` directory.

[View Skills Repository](https://github.tools.sap/application-foundation/agent-skills)

---

## Approach 2: Manual Setup (Quick Start)

### 🎉 Simplified Setup with Open Source SDK

The SAP Cloud SDK is now open source! Installation is much simpler - **no Artifactory credentials needed**.

### Prerequisites

- Python 3.11+ installed on your system
- AI Core credentials (if using AI features)

### Environment Setup

Create `app/.env.local` with:

```bash
AICORE_CLIENT_ID=<your-client-id>
AICORE_CLIENT_SECRET=<your-client-secret>
AICORE_AUTH_URL=<your-auth-url>
AICORE_BASE_URL=<your-base-url>
AICORE_GROUP=<your-group>
```

### Install Dependencies

```bash
pip3 install -r requirements.txt
```

### Run the Agent

```bash
python3 app/main.py --host 0.0.0.0 --port 9000
```

---

## Test Your Local Agent

### Check Agent Descriptor

```bash
curl http://localhost:9000/.well-known/agent.json
```

This verifies the agent is running and properly exposing its descriptor.

### Send a Test Message

```bash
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

### Testing Checklist

- ✅ Verify agent responds with expected output
- ✅ Check console logs for errors or warnings
- ✅ Test different input scenarios and edge cases
- ✅ Monitor response times and performance

---

## Ready to Deploy!

Once your local tests pass:
1. Commit your changes
2. Push to trigger CI/CD pipeline
3. Deploy to cloud environment

---

## Next Step

Once local tests pass, [[testing-remote-agents.md|deploy and test remotely]].

---

## Related Concepts

- [[app-fnd-sdk.md]] - SAP Cloud SDK (now open source!)
- [[testing-remote-agents.md]] - Testing deployed agents
- [[agent-debugging.md]] - Debugging agents

---

**Why It Matters**: Local testing enables rapid iteration without deployment delays. Critical for development workflow and catching issues early.
