# Wiki Index

Last updated: 2026-04-09

---

## Overview
- [[overview.md]] - "Attention is All You Need" paper summary [2026-04-08]

---

## Transformer Paper

### Concepts
- [[concepts/self-attention.md]] - Mechanism for relating different positions in a sequence [2026-04-08, §2, §4]
- [[concepts/multi-head-attention.md]] - Running multiple self-attention operations in parallel [2026-04-08, §3.2.2]
- [[concepts/positional-encoding.md]] - Adding sequence position information without recurrence [2026-04-08, §3.5]
- [[concepts/residual-connections.md]] - Skip connections around sub-layers [2026-04-08, §3.1]
- [[concepts/masked-self-attention.md]] - Self-attention with masking to prevent future information flow [2026-04-08, §3.1, §3.2.3]
- [[concepts/layer-normalization.md]] - Normalization across features after residual connections [2026-04-08, §3.1]

### Methods
- [[methods/scaled-dot-product-attention.md]] - The specific attention function used in Transformer [2026-04-08, §3.2.1]
- [[methods/transformer-architecture.md]] - Full encoder-decoder architecture using attention [2026-04-08, §3]
- [[methods/feed-forward-network.md]] - Position-wise fully connected network in each layer [2026-04-08, §3.3]

### Experiments
- [[experiments/training-details.md]] - Training regime, optimizer, hardware, regularization [2026-04-08, §5]
- [[experiments/machine-translation-results.md]] - WMT 2014 EN-DE and EN-FR results [2026-04-08, §6.1]
- [[experiments/parsing-results.md]] - English constituency parsing results [2026-04-08, §6.3]

### Connections
- [[connections/self-attention-vs-rnns.md]] - Comparison with recurrent models [2026-04-08, §4]
- [[connections/attention-interpretability.md]] - Visualizing and understanding attention patterns [2026-04-08, §4, Figures 3-5]
- [[connections/why-attention-is-all-you-need.md]] - The paper's central thesis and impact [2026-04-08, §1-4]

---

## SAP APP FND Toolkit (AI Agents)

### Concepts
- [[concepts/a2a-protocol.md]] - Agent-to-Agent communication protocol [2026-04-09]
- [[concepts/sap-ai-core.md]] - SAP's managed AI/ML service [2026-04-09]
- [[concepts/mcp-integration.md]] - Model Context Protocol for agent skills [2026-04-09]
- [[concepts/mcp-hub.md]] - No-code platform for creating MCP Servers from APIs [2026-04-11]
- [[concepts/document-grounding.md]] - RAG via SAP AI Core Orchestration Service [2026-04-11]
- [[concepts/btp-destinations.md]] - Configuration objects for external service connections [2026-04-11]
- [[concepts/transparent-proxy.md]] - Routing requests through connectivity proxy for on-premise [2026-04-11]
- [[concepts/principal-propagation.md]] - Forwarding user identity to downstream services [2026-04-11]
- [[concepts/agent-telemetry.md]] - Monitoring with traces, metrics, and logs via OctoRoute [2026-04-11]
- [[concepts/app-fnd-sdk.md]] - SAP Cloud SDK for Python (open source) [2026-04-11]

### Methods
- [[methods/app-fnd-toolkit.md]] - Complete training course for building AI agents on SAP [2026-04-09, 2026-04-11]
- [[methods/agent-debugging.md]] - Debugging and tracing agents in Kyma cluster [2026-04-09, 2026-04-11]
- [[methods/local-agent-testing.md]] - Running and testing agents locally [2026-04-11]
- [[methods/testing-remote-agents.md]] - Testing deployed agents with A2A protocol [2026-04-11]
- [[methods/dev-environment-setup.md]] - VS Code, Cline, and SAP AI Core configuration [2026-04-11]
- [[methods/runtime-onboarding.md]] - GitHub organization and BTP infrastructure setup [2026-04-11]

---

**Total pages**: 32 (plus this index)
**Sources ingested**: 13
- Attention Is All You Need (Transformer paper)
- APP FND Toolkit (SAP AI Agents training)
- APP FND Toolkit 1 - Debugging/Tracing
- APP FND Toolkit 2 - MCP Hub Integration
- APP FND Toolkit 3 - Document Grounding
- APP FND Toolkit 4 - Using Destinations
- APP FND Toolkit 5 - Telemetry
- APP FND Toolkit 6 - Debugging/Tracing (detailed)
- APP FND Toolkit 7 - Test Remote Agent
- APP FND Toolkit 8 - Run Locally
- APP FND Toolkit 9 - AppFND SDK
- APP FND Toolkit 10 - Training Course (module overview)
- APP FND Toolkit 11 - Development Environment Setup
- APP FND Toolkit 12 - Runtime Onboarding
