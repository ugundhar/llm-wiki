# Self-Attention

**Also called**: Intra-attention

---

## Definition

Self-attention is an attention mechanism that relates different positions of a **single sequence** to compute a representation of that sequence. Unlike traditional attention (which connects encoder and decoder), self-attention allows each position in a sequence to attend to all other positions in the same sequence.

## Mathematical Formulation

Given a sequence, self-attention computes three vectors for each position:
- **Query (Q)**: "What am I looking for?"
- **Key (K)**: "What do I contain?"
- **Value (V)**: "What information do I carry?"

The attention output is a weighted sum of values, where weights are computed by comparing queries with keys.

See [[../methods/scaled-dot-product-attention.md]] for the exact formula.

## Why It Matters in This Paper

Self-attention is the **core building block** of the Transformer. The paper shows that you can build an entire sequence transduction model using *only* self-attention, without any recurrence or convolution.

### Key Advantages

1. **Parallelization**: All positions can be computed simultaneously (no sequential dependency)
2. **Constant path length**: Any two positions connect with O(1) operations (vs O(n) for RNNs)
3. **Long-range dependencies**: Can directly model relationships between distant tokens
4. **Interpretability**: Attention weights show which positions the model focuses on

## Where It's Used in the Transformer

1. **Encoder self-attention** (§3.2.3): Each encoder position attends to all positions in the previous encoder layer
2. **Decoder self-attention** (§3.2.3): Each decoder position attends to all previous decoder positions (masked to prevent looking ahead)
3. **Not used** in encoder-decoder attention (that's cross-attention, not self-attention)

## Complexity Analysis

From Table 1 (§4):

| Metric | Self-Attention | Recurrent | Convolutional |
|--------|----------------|-----------|---------------|
| Complexity per layer | O(n² · d) | O(n · d²) | O(k · n · d²) |
| Sequential operations | O(1) | O(n) | O(1) |
| Maximum path length | O(1) | O(n) | O(log_k(n)) |

**Trade-off**: Self-attention is O(n²) in sequence length, which can be expensive for very long sequences. But for typical sentence lengths (n < d), it's faster than recurrent layers.

## Historical Context

Self-attention had been used before this paper in tasks like:
- Reading comprehension
- Abstractive summarization
- Textual entailment
- Sentence representation learning

**But**: Prior work always used self-attention *in conjunction with* RNNs or CNNs.

**This paper's innovation**: First model to use self-attention *exclusively*, without any recurrence or convolution (§2).

## Related Concepts

- [[multi-head-attention.md]] - Running multiple self-attention operations in parallel
- [[masked-self-attention.md]] - Self-attention with masking to prevent future information flow
- [[../methods/transformer-architecture.md]] - How self-attention is stacked into the full model
- [[../connections/self-attention-vs-rnns.md]] - Comparison with recurrent models

## Section References

- Definition: §2
- Complexity analysis: §4, Table 1
- Usage in encoder: §3.2.3
- Usage in decoder: §3.2.3
