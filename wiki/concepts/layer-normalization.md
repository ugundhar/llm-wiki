# Layer Normalization

---

## Definition

Layer normalization (LayerNorm) is a normalization technique that normalizes across the feature dimension for each example independently.

From §3.1:

> "We employ a residual connection around each of the two sub-layers, followed by layer normalization."

The output of each sub-layer becomes:
```
LayerNorm(x + Sublayer(x))
```

## How It Works

Given an input vector x of dimension d:

1. Compute mean: μ = (1/d) Σxᵢ
2. Compute variance: σ² = (1/d) Σ(xᵢ - μ)²
3. Normalize: x̂ᵢ = (xᵢ - μ) / √(σ² + ε)
4. Scale and shift: yᵢ = γx̂ᵢ + β

Where γ and β are learned parameters.

## LayerNorm vs BatchNorm

| Aspect | BatchNorm | LayerNorm |
|--------|-----------|-----------|
| **Normalizes over** | Batch dimension | Feature dimension |
| **Depends on batch** | Yes (needs batch statistics) | No (per-example) |
| **Variable lengths** | Problematic | Works well |
| **Inference** | Needs running stats | Same as training |
| **Best for** | CNNs | RNNs, Transformers |

**Why LayerNorm for Transformers?**
- Sequences have variable lengths
- Batch statistics are unstable with varying lengths
- Per-example normalization is more stable

## Position in Architecture

From §3.1, applied in every encoder and decoder layer:

**Encoder layer**:
```
x = x + MultiHeadAttention(x)
x = LayerNorm(x)
x = x + FeedForward(x)
x = LayerNorm(x)
```

**Decoder layer**:
```
x = x + MaskedMultiHeadAttention(x)
x = LayerNorm(x)
x = x + EncoderDecoderAttention(x, encoder_output)
x = LayerNorm(x)
x = x + FeedForward(x)
x = LayerNorm(x)
```

## Post-LN vs Pre-LN

This paper uses **Post-LN** (LayerNorm after residual):
```
LayerNorm(x + Sublayer(x))
```

Later work found **Pre-LN** (LayerNorm before sub-layer) works better:
```
x + LayerNorm(Sublayer(x))
```

Pre-LN provides:
- More stable training
- Can train deeper networks
- Better gradient flow

But this paper used Post-LN, which was standard at the time.

## Why Normalization Helps

Normalization provides several benefits:

1. **Stable gradients**: Prevents activations from growing/shrinking too much
2. **Faster convergence**: Allows higher learning rates
3. **Regularization effect**: Adds noise during training (slight regularization)
4. **Independence from initialization**: Less sensitive to weight initialization

## All Sub-Layers Same Dimension

From §3.1:

> "To facilitate these residual connections, all sub-layers in the model, as well as the embedding layers, produce outputs of dimension d_model = 512."

This constraint exists so that:
- x + Sublayer(x) has matching dimensions
- LayerNorm can be applied consistently

## Learned Parameters

LayerNorm has two learned parameters per dimension:
- **γ** (scale): Learned scaling factor
- **β** (bias): Learned shift

For d_model = 512, each LayerNorm has 1024 parameters (512 scale + 512 bias).

## Not an Ablation Target

Interestingly, the paper doesn't ablate layer normalization - it's used in all models. This suggests it was considered essential.

## Related Concepts

- [[residual-connections.md]] - LayerNorm comes after residual connections
- [[../methods/transformer-architecture.md]] - Where LayerNorm appears in architecture
- [[../experiments/training-details.md]] - Training dynamics

## Original Paper

Ba, J. L., Kiros, J. R., & Hinton, G. E. (2016). Layer normalization. arXiv preprint arXiv:1607.06450.

## Section References

- Usage in architecture: §3.1
- References: [1] in bibliography
