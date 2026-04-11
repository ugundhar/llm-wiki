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

### Methods
- [[methods/app-fnd-toolkit.md]] - Complete training course for building AI agents on SAP [2026-04-09]
- [[methods/agent-debugging.md]] - Debugging and tracing agents in Kyma cluster [2026-04-09]

---

**Total pages**: 26 (plus this index)
**Sources ingested**: 6
- Attention Is All You Need (Transformer paper)
- APP FND Toolkit (SAP AI Agents training)
- APP FND Toolkit - Debugging/Tracing
- APP FND Toolkit - MCP Hub Integration
- APP FND Toolkit - Document Grounding
- APP FND Toolkit - Using Destinations
