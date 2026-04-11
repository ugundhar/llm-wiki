# MCP Hub

**Type**: Platform  
**Domain**: SAP AI Agents  
**Source**: APP FND Toolkit 2 (§MCP Hub Integration)

---

## Definition

MCP Hub is a **no-code platform** for creating MCP Servers from existing APIs (OData/REST). It enables AI agents to automatically discover and use API capabilities as tools without requiring custom integration code.

## How It Works

```
AI Agent (LangGraph) → Destination Service → MCP Hub (MCP Server) → Your APIs (OData/REST)
```

The agent connects to MCP Hub via BTP Destination Service, and MCP Hub routes tool calls to your registered APIs.

## Key Benefits

1. **Automatic Discovery** - Agents automatically discover and understand API capabilities exposed through MCP Servers
2. **Build Once, Use Everywhere** - One MCP Server can serve multiple agents
3. **No-Code Configuration** - Toggle tools on/off in MCP Hub without code changes or deployments
4. **Cross-Cutting Concerns Handled**:
   - ORD/UMS registration
   - Principal propagation
   - Scalability
   - Rate limiting
   
   ⚠️ Note: Some features still in development

## Supported Sources

- **OData API** - MCP Hub auto-parses metadata to discover operations using destination
- **OpenAPI/REST API** - Upload the specification file
- **Existing MCP Servers** (Coming Soon) - Expose other MCP Servers through MCP Hub

## The Problem It Solves

**Without MCP Hub** (direct API integrations):
- ❌ Tight coupling - Agent code directly tied to API schemas; API changes break agents
- ❌ Duplicated effort - Every team writes their own integration code for the same APIs
- ❌ Manual tool definitions - Must manually define tool schemas, input validation, error handling
- ❌ Slow iteration - Adding/removing capabilities requires code changes, PRs, deployments

**With MCP Hub**:
- ✅ Register API once, create MCP Server, any agent can use it instantly
- ✅ Add or remove tools with a toggle - no code changes required

## Prerequisites

1. **MCP Hub instance** (BTP subscription)
2. **MCP Hub Destination** - Points to MCP Hub's MCP Service
3. **API Destination(s)** - Point to your APIs
4. **AI Core Service instance** - For testing locally
5. **Destination Service instance** - For testing locally
6. **(Optional) Vibe Coding**: Destination to MCP Hub API + Generator_MCP server

**Required files from MCP Hub team:**
- `certificate.p12` - Certificate for authentication
- Certificate password
- `MCP_HUB.json` - Destination for accessing MCP Servers
- `MCP_HUB_GENERATOR.json` - Destination for MCP Hub API (optional)

## Setup Overview

1. **MCP Hub Subscription** - Get access in your BTP global account/subaccount
2. **Subscribe** - Go to BTP Cockpit → Services → Create subscription
3. **Upload Certificate** - Connectivity → Destination Certificates → Import `certificate.p12`
4. **Create MCP Hub Destination** - From `MCP_HUB.json` file:
   - Configure Token Service Key Store Location (certificate)
   - Enter Token Service Key Store Password
   - Update Token Service URL to match your Custom Identity Provider
   - Set `tokenService.body.app_tid` to your Subaccount ID
5. **Create API Destination(s)** - Point to each API you want to expose
   - ✅ Must include full base path: `https://services.odata.org/V4/Northwind/Northwind.svc/`
   - ❌ Not just: `https://services.odata.org`
6. **Create Service Instances** - AI Core and Destination Service
7. **(Optional) Vibe Coding Setup**:
   - Create MCP Hub Generator Destination
   - Register Generator API in MCP Hub UI
   - Create Generator_MCP Server with all tools

## Integration Approaches

### Manual Development
Step-by-step walkthrough with code samples showing how to integrate MCP Hub into an agent. Example approach, not a fixed structure.

### Vibe Coding
Use AI-powered skills to create and integrate MCP Servers with natural language prompts. Ideal for rapid development and automation.

## Related Concepts

- [[mcp-integration.md]] - Model Context Protocol overview
- [[sap-ai-core.md]] - SAP's AI/ML service used with MCP Hub
- [[document-grounding.md]] - RAG capabilities for agents

---

**Why It Matters**: MCP Hub decouples agent development from API integration, enabling faster iteration and reuse across teams. It's the recommended approach for exposing enterprise APIs to AI agents on SAP BTP.
