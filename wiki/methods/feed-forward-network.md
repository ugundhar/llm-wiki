# Position-wise Feed-Forward Network

**Also called**: FFN, Point-wise feed-forward

---

## Definition

A simple fully connected feed-forward network applied to each position **separately and identically**. This is the second sub-layer in both encoder and decoder blocks.

## Formula

From §3.3, Equation 2:

```
FFN(x) = max(0, xW₁ + b₁)W₂ + b₂
```

**Structure**:
1. Linear transformation (expand dimension)
2. ReLU activation
3. Linear transformation (project back)

**Dimensions**:
- Input: d_model = 512
- Inner layer: d_ff = 2048
- Output: d_model = 512

## "Position-wise" Explained

The FFN is applied to each position independently:
- If input sequence has length n, the same FFN runs n times
- No interaction between positions (unlike attention)
- Different from a 1D convolution with kernel size 1

**Why separate for each position?**
- Allows the model to process each position's representation independently
- Provides non-linearity after the linear attention operation
- Can be fully parallelized

## Alternative View

From §3.3:

The paper notes this can be described as **two convolutions with kernel size 1**:
```
Conv1D(512 → 2048) + ReLU + Conv1D(2048 → 512)
```

This view emphasizes that it's applied position-wise with no cross-position interactions.

## Parameters

**Different across layers**: The linear transformations use different parameters from layer to layer, even though the architecture is the same.

**Within a layer**: The same parameters are used across all positions in the sequence.

## Computational Role

The feed-forward network serves several purposes:

1. **Non-linearity**: ReLU provides non-linear transformation
2. **Capacity**: The expansion to 2048 dimensions (4x wider) provides representational capacity
3. **Position-specific processing**: Each position can be transformed independently
4. **Simplicity**: No learned interactions between positions (attention handles that)

## Ablation Study

From Table 3, row (C) - varying d_ff:

| d_model | d_ff | BLEU | Params (M) |
|---------|------|------|------------|
| 512 | 2048 | 25.8 | 65 (base) |
| 256 | 1024 | 24.5 | 28 |
| 1024 | 4096 | 26.2 | 90 |

**Finding**: Bigger feed-forward networks improve performance, but with diminishing returns.

## Why After Attention?

The architecture alternates:
```
Attention → FFN → Attention → FFN → ...
```

**Design logic**:
1. **Attention**: Gathers information from different positions (linear operation)
2. **FFN**: Processes each position independently with non-linearity
3. This alternation allows the model to mix information (attention) and transform it (FFN)

## Residual Connection

Like all sub-layers, the FFN has a residual connection:
```
LayerNorm(x + FFN(x))
```

This allows gradients to flow and makes training deep networks possible.

## Related Concepts

- [[../concepts/residual-connections.md]] - FFN is wrapped in residual connection
- [[transformer-architecture.md]] - FFN is the second sub-layer in each block
- [[../concepts/multi-head-attention.md]] - FFN comes after attention in each layer

## Section References

- Definition and formula: §3.3, Equation 2
- Dimensions: §3.3
- Ablation: §6.2, Table 3 row (C)
