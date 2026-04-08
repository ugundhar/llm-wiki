# Residual Connections

**Also called**: Skip connections

---

## Definition

A residual connection adds the input of a sub-layer directly to its output. In mathematical terms:

```
output = Sublayer(x) + x
```

Instead of just `output = Sublayer(x)`.

## Usage in the Transformer

From §3.1:

Every sub-layer in both encoder and decoder has a residual connection **followed by layer normalization**:

```
LayerNorm(x + Sublayer(x))
```

**Sub-layers with residual connections**:
1. Multi-head attention
2. Feed-forward network
3. (In decoder) Encoder-decoder attention

## Why Residual Connections?

Originally introduced in ResNet (He et al., 2016) for computer vision, residual connections solve several problems:

### 1. Gradient Flow
Without residual connections, gradients must flow through many layers during backpropagation. This causes:
- **Vanishing gradients**: Signal gets weaker as it propagates back
- **Exploding gradients**: Signal grows exponentially

Residual connections provide a "highway" for gradients to flow directly backward.

### 2. Deep Networks
Residual connections allow training **much deeper** networks. The Transformer uses N=6 layers, but the technique scales to 100+ layers in vision models.

### 3. Identity Function Learning
Residual connections make it easier for the network to learn the **identity function** (do nothing). This is useful because:
- If a layer isn't needed, it can learn to output ≈0, leaving x unchanged
- The network can gradually learn transformations rather than having to learn everything from scratch

## Implementation Detail

From §3.1:

> "To facilitate these residual connections, all sub-layers in the model, as well as the embedding layers, produce outputs of dimension d_model = 512."

**Why this matters**: For `x + Sublayer(x)` to work, both must have the same dimension. This constrains the architecture but simplifies the design.

## Layer Normalization

The paper uses **LayerNorm** (Ba et al., 2016) rather than BatchNorm. Layer normalization:
- Normalizes across features (not across batch)
- Works better for sequence models with variable lengths
- Applied **after** the residual connection

The full formula is:
```
LayerNorm(x + Sublayer(x))
```

Not:
```
x + LayerNorm(Sublayer(x))
```

This "post-LN" approach was standard at the time, though later work found "pre-LN" works better.

## Residual Dropout

From §5.4:

The paper applies dropout to the output of each sub-layer **before** adding it to the input:

```
LayerNorm(x + Dropout(Sublayer(x)))
```

With dropout rate P_drop = 0.1 for the base model.

## Impact on Training

Table 3, row (D) shows dropout ablation:

| Residual Dropout | Attention Dropout | BLEU |
|------------------|-------------------|------|
| 0.0 | 0.1 | 24.6 |
| 0.1 | 0.1 | 25.8 |
| 0.2 | 0.1 | 25.5 |

**Finding**: Dropout on residual connections is very helpful (0.0 → 0.1 gives +1.2 BLEU). But too much (0.2) starts to hurt.

## Related Concepts

- [[layer-normalization.md]] - Normalization applied after residual connections
- [[../methods/transformer-architecture.md]] - Full architecture showing all residual connections
- [[feed-forward-network.md]] - One of the sub-layers with residual connections

## Section References

- Residual connections in encoder/decoder: §3.1
- Residual dropout: §5.4
- Dropout ablation: §6.2, Table 3 row (D)

## Original Paper

He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. CVPR.
