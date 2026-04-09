# MCP Integration

**Model Context Protocol**

---

## Definition

MCP (Model Context Protocol) is a framework for extending AI agent capabilities through modular "skills". It allows agents to gain new abilities without modifying core agent code.

## How It Works

```
┌─────────────────┐
│    AI Agent     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   MCP Server    │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌───────┐
│Skill 1│ │Skill 2│
└───────┘ └───────┘
```

## In APP FND Toolkit

From Module 4.2 (Agent Skills and Capabilities):

- **Pre-built skills** - Ready-to-use capabilities
- **MCP integration** - Standard protocol for skills
- **Extensibility** - Add custom skills easily

## Example Skills

Common pre-built skills in SAP ecosystem:
- Object Store access
- Subscription management
- Audit logging
- Destination management
- Document processing

## Why MCP?

- **Modularity** - Add/remove skills without changing agent
- **Reusability** - Skills work across different agents
- **Standardization** - Common protocol for all skills
- **Ecosystem** - Growing library of pre-built skills

## Related Concepts

- [[../methods/app-fnd-toolkit.md]] - Training covering MCP
- [[a2a-protocol.md]] - Agent communication
- [[sap-ai-core.md]] - Runtime infrastructure

## Source

[APP FND Toolkit Training - Module 4.2](https://share.synthesia.io/5c9d6285-aa2a-4dd3-a4cd-b8f833347527)
