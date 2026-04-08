# Multi-Head Attention

---

## Definition

Instead of performing a single attention function with d_model-dimensional keys, values, and queries, multi-head attention projects the queries, keys, and values **h times** with different learned linear projections. The attention function is performed in parallel on each of these projections, and the results are concatenated and projected again.

## Why Multiple Heads?

With a single attention head, averaging inhibits the model's ability to attend to information from different representation subspaces at different positions. Multiple heads allow the model to **jointly attend to information from different representation subspaces**.

### Intuition

Different heads can learn to focus on different types of relationships:
- One head might focus on syntactic dependencies
- Another might focus on semantic relationships
- Another might track coreference (pronouns referring to entities)

The attention visualizations (Figures 3-5, pages 13-15) show this empirically.

## Mathematical Formulation

```
MultiHead(Q, K, V) = Concat(head₁, ..., head_h)W^O

where head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)
```

**Parameters**:
- W_i^Q ∈ ℝ^(d_model × d_k)
- W_i^K ∈ ℝ^(d_model × d_k)
- W_i^V ∈ ℝ^(d_model × d_v)
- W^O ∈ ℝ^(h·d_v × d_model)

**In this paper** (§3.2.2):
- h = 8 parallel attention heads
- d_k = d_v = d_model/h = 64 (for d_model = 512)

**Key insight**: Due to the reduced dimension of each head (64 instead of 512), the total computational cost is similar to single-head attention with full dimensionality.

## Three Different Uses in the Transformer

From §3.2.3:

### 1. Encoder-Decoder Attention Layers
- **Queries**: Come from the previous decoder layer
- **Keys and Values**: Come from the encoder output
- Every decoder position can attend to all encoder positions
- This is standard seq2seq attention

### 2. Encoder Self-Attention Layers
- **Queries, Keys, Values**: All come from the same place (previous encoder layer)
- Each encoder position can attend to all positions in the previous encoder layer
- Fully parallelizable

### 3. Decoder Self-Attention Layers (Masked)
- **Queries, Keys, Values**: All come from the previous decoder layer
- Each decoder position can attend to all positions up to and including itself
- **Masked** to prevent leftward information flow (preserve auto-regressive property)
- Implemented by setting illegal connections to -∞ in the softmax input

## Empirical Results

From Table 3, row (A) - varying number of heads:

| Heads | d_k | d_v | BLEU |
|-------|-----|-----|------|
| 1 | 512 | 512 | 24.9 |
| 4 | 128 | 128 | 25.5 |
| 8 | 64 | 64 | 25.8 |
| 16 | 32 | 32 | 25.8 |
| 32 | 16 | 16 | 25.4 |

**Finding**: Single-head attention is 0.9 BLEU worse than best setting. But too many heads (32) also hurts. **8 heads is optimal.**

## Attention Visualizations

The paper includes attention visualizations (Figures 3-5) showing that different heads learn different patterns:

**Figure 3**: One head learns long-distance dependencies (verb "making" attending to "difficult")

**Figure 4**: Some heads learn anaphora resolution (pronoun "its" attending to antecedent "Law")

**Figure 5**: Some heads learn syntactic structure (attending to different depths in parse tree)

This shows multi-head attention provides **interpretable** and **diverse** learned behaviors.

## Related Concepts

- [[self-attention.md]] - The base attention mechanism being parallelized
- [[../methods/scaled-dot-product-attention.md]] - The specific attention function used in each head
- [[masked-self-attention.md]] - How masking works in decoder self-attention
- [[../methods/transformer-architecture.md]] - How multi-head attention fits into the full model

## Section References

- Definition and formula: §3.2.2
- Three different uses: §3.2.3
- Ablation study: §6.2, Table 3 row (A)
- Visualizations: Appendix, Figures 3-5
