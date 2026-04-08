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

---
