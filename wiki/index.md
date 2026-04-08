# Wiki Index

Last updated: 2026-04-08

## Overview
- [[overview.md]] - "Attention is All You Need" paper summary [2026-04-08]

## Concepts
- [[concepts/self-attention.md]] - Mechanism for relating different positions in a sequence [2026-04-08, §2, §4]
- [[concepts/multi-head-attention.md]] - Running multiple self-attention operations in parallel [2026-04-08, §3.2.2]
- [[concepts/positional-encoding.md]] - Adding sequence position information without recurrence [2026-04-08, §3.5]
- [[concepts/residual-connections.md]] - Skip connections around sub-layers [2026-04-08, §3.1]
- [[concepts/masked-self-attention.md]] - Self-attention with masking to prevent future information flow [2026-04-08, §3.1, §3.2.3]
- [[concepts/layer-normalization.md]] - Normalization across features after residual connections [2026-04-08, §3.1]

## Methods
- [[methods/scaled-dot-product-attention.md]] - The specific attention function used in Transformer [2026-04-08, §3.2.1]
- [[methods/transformer-architecture.md]] - Full encoder-decoder architecture using attention [2026-04-08, §3]
- [[methods/feed-forward-network.md]] - Position-wise fully connected network in each layer [2026-04-08, §3.3]

## Experiments
- [[experiments/training-details.md]] - Training regime, optimizer, hardware, regularization [2026-04-08, §5]
- [[experiments/machine-translation-results.md]] - WMT 2014 EN-DE and EN-FR results [2026-04-08, §6.1]
- [[experiments/parsing-results.md]] - English constituency parsing results [2026-04-08, §6.3]

## Connections
- [[connections/self-attention-vs-rnns.md]] - Comparison with recurrent models [2026-04-08, §4]
- [[connections/attention-interpretability.md]] - Visualizing and understanding attention patterns [2026-04-08, §4, Figures 3-5]
- [[connections/why-attention-is-all-you-need.md]] - The paper's central thesis and impact [2026-04-08, §1-4]

---

**Total pages**: 16 (plus this index)
**Sections covered**: All major sections (§1-7)
**Key results**: BLEU scores, training costs, ablation studies
**Visualizations**: Attention patterns, architecture diagrams
