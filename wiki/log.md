# Wiki Log

Chronological record of all operations on this wiki.

## [2026-04-08] setup | Initial wiki structure created

Created directory structure and schema (CLAUDE.md) for paper reading companion wiki.

**Paper**: "Attention is All You Need" (Vaswani et al., 2017)
**Status**: Ready for ingest

## [2026-04-08] ingest | Created overview page

Read the full paper and created comprehensive overview.md covering:
- Abstract summary and main contributions
- Key results (BLEU scores, training costs)
- Historical context and impact
- Reading status tracker

**Next**: User will read sections incrementally and we'll build out concept/method pages as they go.

## [2026-04-08] ingest | Full paper comprehensive ingest

User read the complete paper. Created comprehensive wiki with 16 pages covering all major concepts, methods, experiments, and connections.

**Pages created**:

### Concepts (6 pages)
- `self-attention.md` - Core mechanism for relating sequence positions
- `multi-head-attention.md` - Parallel attention with multiple heads
- `positional-encoding.md` - Adding position information via sinusoids
- `residual-connections.md` - Skip connections for deep networks
- `masked-self-attention.md` - Preventing future information flow in decoder
- `layer-normalization.md` - Normalizing activations across features

### Methods (3 pages)
- `scaled-dot-product-attention.md` - The specific attention formula used
- `transformer-architecture.md` - Complete encoder-decoder architecture
- `feed-forward-network.md` - Position-wise FFN in each layer

### Experiments (3 pages)
- `training-details.md` - Training regime, optimizer, hardware, regularization
- `machine-translation-results.md` - WMT 2014 results (28.4 BLEU EN-DE)
- `parsing-results.md` - Constituency parsing results (91.3 F1)

### Connections (3 pages)
- `self-attention-vs-rnns.md` - Detailed comparison with recurrent architectures
- `attention-interpretability.md` - Visualizations and understanding learned patterns
- `why-attention-is-all-you-need.md` - Central thesis and historical impact

**Coverage**:
- All major sections (§1-7)
- All key results and ablations
- Cross-references between related concepts
- Section citations throughout

**Status**: Wiki is complete and comprehensive. Ready for exploration and queries.

## [2026-04-09] ingest | APP FND Toolkit - SAP AI Agents Training

Ingested SAP Application Foundation training course documentation.

**Source**: APP FND Toolkit.md

**Pages created**:
- `methods/app-fnd-toolkit.md` - Complete training course breakdown (6 modules)
- `concepts/a2a-protocol.md` - Agent-to-Agent protocol
- `concepts/sap-ai-core.md` - SAP AI Core service
- `concepts/mcp-integration.md` - Model Context Protocol for skills

**Key topics covered**:
- AI Agents concepts and architecture
- SAP Application Foundation overview
- Development environment setup (VS Code, Cline, AI Core)
- SAP Cloud SDK for Python
- Agent creation from templates
- A2A protocol and MCP integration
- CI/CD deployment and monitoring
- Langfuse observability

**Total wiki pages**: 20

## [2026-04-09] ingest | APP FND Toolkit - Debugging and Tracing

Ingested debugging documentation for SAP Application Foundation agents.

**Source**: APP FND Toolkit 1.md

**Pages created**:
- `methods/agent-debugging.md` - Complete debugging guide

**Key topics covered**:
- Debug logging setup in Python
- Finding pods in Kyma cluster
- kubectl download and configuration
- Viewing logs via UI (Kyma Dashboard)
- Viewing logs via CLI (kubectl)
- Advanced debugging (exec, port-forward, log aggregation)

**Total wiki pages**: 21

## [2026-04-11] ingest | APP FND Toolkit - MCP Hub Integration

Ingested MCP Hub documentation covering no-code MCP Server creation from APIs.

**Source**: APP FND Toolkit 2.md

**Pages created**:
- `concepts/mcp-hub.md` - No-code platform for MCP Servers from OData/REST APIs

**Key topics covered**:
- MCP Hub architecture (Agent → Destination → MCP Hub → APIs)
- Benefits: automatic discovery, build once use everywhere, no-code toggles
- Supported sources: OData (auto-parse), OpenAPI (upload spec), existing MCP Servers (coming soon)
- Problem solved: tight coupling, duplicated effort, manual tool definitions, slow iteration
- Prerequisites: BTP subscription, certificates, destinations, service instances
- Setup steps: subscription, certificate upload, destination configuration
- Integration approaches: manual development vs vibe coding

**Total wiki pages**: 22

## [2026-04-11] ingest | APP FND Toolkit - Document Grounding

Ingested Document Grounding documentation covering RAG capabilities via SAP AI Core.

**Source**: APP FND Toolkit 3.md

**Pages created**:
- `concepts/document-grounding.md` - RAG through SAP AI Core Orchestration Service

**Key topics covered**:
- Document Grounding enables RAG without managing vector stores directly
- LiteLLM unified API for vector stores, Help Center, Enterprise Search
- Interim solution notice: multitenancy/security limitations, ADM-based solution coming
- RAG complexity warning: understand technique before integrating
- Installation: SAP-contributed LiteLLM branch (draft version)
- Knowledge base preparation: data pipeline or direct Vector API
- Usage examples: LiteLLM and LangChain with grounding parameter
- Placeholder syntax: `{{?user_query}}` and `{{?grounding_response}}`

**Total wiki pages**: 23

## [2026-04-11] ingest | APP FND Toolkit - Using Destinations

Ingested Destinations documentation covering BTP connectivity for agents.

**Source**: APP FND Toolkit 4.md

**Pages created**:
- `concepts/btp-destinations.md` - Configuration objects for external service connections
- `concepts/transparent-proxy.md` - Routing requests through connectivity proxy for on-premise systems
- `concepts/principal-propagation.md` - Forwarding user identity to downstream services

**Key topics covered**:
- Destinations: store connection details and credentials for external services
- Configuration: authentication types (OAuth2, Basic Auth), proxy types (Internet, OnPremise)
- Naming conventions: lowercase, dashes, max 32 chars
- SDK usage: create_client, get_destination, V1 Admin API vs V2 Runtime API
- Transparent Proxy: SDK support for on-premise connectivity via Cloud Connector
  - Client-level, explicit, per-request configuration options
  - TransparentProxyDestination structure (url, headers)
  - Cloud-only (not available locally)
- Principal Propagation: two approaches
  - Internet (OAuth2JWTBearer): automatic token exchange via Destination Service V2 API
  - On-Premise (PrincipalPropagation): manual header setting with Transparent Proxy
- Agent Identity: alternative to principal propagation (agent uses own identity)

**Total wiki pages**: 26

---
