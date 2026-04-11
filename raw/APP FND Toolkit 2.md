---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#mcp-hub"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### MCP Hub Integration

#### Understanding MCP Hub

MCP Hub is a no-code platform for creating MCP Servers from your existing APIs (OData/REST). It enables your AI agents to discover and use your API capabilities as tools without custom integration code.

High-level Overview

Your agent connects to MCP Hub via the BTP Destination Service. MCP Hub then routes tool calls to your APIs.

AI Agent

(LangGraph)

Destination

Service

MCP Hub

(MCP Server)

Your APIs

(OData/REST)

Why MCP Hub & MCP Servers?

- Agents automatically discover and understand API capabilities exposed through MCP Servers
- One MCP Server can serve multiple agents—build once, use everywhere
- Toggle tools on/off in MCP Hub—no code changes or deployments needed
- Cross-cutting concerns handled by MCP Hub:
	- ORD/UMS registration
		- Principal propagation
		- Scalability
		- Rate limiting
	**Note:** Some of these features are still in development.

Supported Sources

- **OData API** — MCP Hub auto-parses metadata to discover operations using destination
- **OpenAPI/REST API** — You have to upload the specification file

Coming Soon

- **Existing MCP Servers** — Expose other MCP Servers through MCP Hub

⚠️ The Problem with Direct API Integrations

Without MCP Servers, every new API capability requires custom code in your agent:

- **Tight coupling** — Agent code is directly tied to API schemas; any API change breaks your agent
- **Duplicated effort** — Every team writes their own integration code for the same APIs
- **Manual tool definitions** — You must manually define tool schemas, input validation, and error handling for each operation
- **Slow iteration cycles** — Adding or removing capabilities requires code changes, PR reviews, and full deployments

**With MCP Hub:** Register your API once, create an MCP Server, and any agent attached to it can instantly use the capabilities you expose. Add or remove tools with a toggle—no code changes required.

#### Prerequisites

Before integrating MCP Hub with your agent, ensure you have the following prerequisites in place.

Prerequisites:

- MCP Hub instance (BTP subscription)
- MCP Hub Destination pointing to MCP Hub's MCP Service - agents will use this Destination to connect to MCP servers built on MCP Hub
- API Destination(s) pointing to your APIs
- AI Core Service instance and Destination Service instance - required for testing agents locally and only if you don't have these instances already created
- **Vibe Coding only (optional):** Destination pointing to MCP Hub's API + Generator\_MCP server created in MCP Hub

To complete the setup, you will need the following which must be provided by the MCP Hub team:

- `certificate.p12` — Certificate for MCP Hub authentication
- Certificate password — Password for the certificate file
- `MCP_HUB.json` — Destination for accessing MCP Servers
- `MCP_HUB_GENERATOR.json` — Destination for accessing MCP Hub API (optional)

**Contact us to get these files:**

Setup Steps

1MCP Hub Subscription

Your global account/subaccount needs access to MCP Hub.

- If your global account does not have access, provide your **Global Account ID** to the MCP Hub team to enable it
- Your global account administrator must grant the MCP Hub entitlement to your subaccount

2Subscribe to MCP Hub

Go to your BTP Cockpit → Services → Instances and Subscriptions → Create and subscribe to **MCP Hub**.

3Upload Certificate

Upload the MCP Hub certificate in your subaccount:

1. Go to **Connectivity → Destination Certificates**
2. Click **Create** → **Import**
3. Select the `certificate.p12` file

**Note:** If the certificate filename contains spaces, you must remove them before uploading.

4Create MCP Hub Destination

This destination is used by your Agent to connect to MCP Servers. It serves **all** MCP Servers you have in MCP Hub.

1. Go to **Connectivity → Destinations** → **Create** → **From file**
2. Select the `MCP_HUB.json` file
3. After uploading, **edit the Destination** to configure these settings:

Destination Details

- **Token Service Key Store Location** — Select the certificate you uploaded in step 3
- **Token Service Key Store Password** — Enter the password provided by the MCP Hub team
- **Token Service URL** — Must match your Custom Identity Provider for Applications (found in Security → Trust Configuration). The field is pre-filled with `https://appfndconhosdevmt.accounts400.ondemand.com/oauth2/token`. If your Identity Provider differs from `appfndconhosdevmt.accounts400.ondemand.com`, update it to `https://<YOUR_IDENTITY_PROVIDER>/oauth2/token`

Additional Properties

- **tokenService.body.app\_tid** — Change the value to your **Subaccount ID** (pre-filled with a placeholder ID)

5Create API Destination(s)

Create a destination pointing to each API you want to expose through MCP Hub:

- Go to **Connectivity → Destinations** → **Create**
- Configure the destination with your API endpoint
- Ensure the URL includes the **full base path** (MCP Hub appends operation paths to it)

✅ https://services.odata.org/V4/Northwind/Northwind.svc/

❌ https://services.odata.org (missing base path)

6Create Required Service Instances

Ensure these service instances exist in your subaccount (under **Services → Instances and Subscriptions → Instances**):

- **AI Core instance** — Required for LLM access
- **Destination Service instance** — Required for MCP Hub connectivity

**Tip:** These are necessary if you want to test your Agent locally.

7Additional Prerequisites for Vibe Coding (optional)

If you want to use AI-powered skills to create and manage MCP Servers through prompts (e.g., with Cline), you need additional setup:

7.1 Create MCP Hub Generator Destination

1. Go to **Connectivity → Destinations** → **Create** → **From file**
2. Select the `MCP_HUB_GENERATOR.json` file
3. Edit the Destination with the same settings as step 4 (Token Service Key Store Location, Password, URL, and app\_tid)

7.2 Register Generator API in MCP Hub

Go to **MCP Hub UI → Sources → APIs** and register an API using the destination from step 7.1.

7.3 Create Generator\_MCP Server

Create an MCP Server with all tools from the API registered in step 7.2. This is the **Generator\_MCP** server.

#### Choose Your Path

Now that you understand MCP Hub and have the prerequisites in place, choose how you want to integrate MCP Servers into your agent.

#### Manual Development

Walkthrough with example code samples showing each step used to integrate MCP Hub into an agent. Useful for developers to understand how MCP Hub integration can be achieved — this is an example approach, not a fixed structure.

#### Vibe Coding

Use AI-powered skills to create and integrate MCP Servers with natural language prompts. Ideal for rapid development and automation.