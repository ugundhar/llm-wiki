# Scaled Dot-Product Attention

---

## Overview

This is the specific attention function used in the Transformer. The paper calls it "Scaled Dot-Product Attention" to distinguish it from other attention mechanisms like additive attention.

## Formula

```
Attention(Q, K, V) = softmax(QK^T / √d_k) V
```

**Inputs**:
- **Q** (queries): matrix of shape (n, d_k)
- **K** (keys): matrix of shape (m, d_k)
- **V** (values): matrix of shape (m, d_v)

**Output**: matrix of shape (n, d_v)

**Parameters**:
- d_k = dimension of queries and keys (64 in this paper)
- d_v = dimension of values (64 in this paper)

## Step-by-Step Breakdown

From §3.2.1:

1. **Compute similarities**: QK^T gives a (n × m) matrix of dot products
   - Each entry (i,j) measures how well query i matches key j

2. **Scale**: Divide each dot product by √d_k
   - Without scaling, dot products grow large in magnitude for large d_k
   - Large values push softmax into regions with tiny gradients

3. **Normalize**: Apply softmax row-wise
   - Converts similarities into probability distributions
   - Each row sums to 1

4. **Weighted sum**: Multiply by V
   - Each output is a weighted combination of values
   - Weights come from the attention scores

## Why Scaling Matters

From §3.2.1:

Two common attention functions:
1. **Additive attention** (Bahdanau et al., 2014): Uses a feed-forward network with one hidden layer
2. **Dot-product attention**: Identical to this paper's approach, except no scaling

**Performance**:
- For small d_k: both perform similarly
- For large d_k: additive attention outperforms unscaled dot-product

**Why?** The paper hypothesizes:

If query and key components are independent random variables with mean 0 and variance 1, their dot product has:
- Mean: 0
- Variance: d_k

For large d_k, dot products grow large, pushing softmax into regions with extremely small gradients.

**Solution**: Scale by 1/√d_k to counteract this effect.

## Computational Efficiency

Dot-product attention is:
- **Much faster** than additive attention in practice
- **More space-efficient**
- Can be implemented using highly optimized matrix multiplication code

This is why it's preferred despite similar theoretical complexity.

## Masking (Optional)

In decoder self-attention, masking is applied **before** the softmax:

```
Attention(Q, K, V) = softmax(Mask(QK^T / √d_k)) V
```

Where `Mask` sets illegal connections (future positions) to -∞, so softmax outputs 0 for them.

See [[../concepts/masked-self-attention.md]] for details.

## Visualization

Figure 2 (left) shows the computation graph:

```
Q, K, V
  ↓
MatMul (QK^T)
  ↓
Scale (÷√d_k)
  ↓
Mask (optional)
  ↓
SoftMax
  ↓
MatMul (×V)
  ↓
Output
```

## Multi-Head Usage

Multi-head attention runs this function **h times in parallel** with different learned projections:

```
head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)
```

Then concatenates and projects:

```
MultiHead(Q,K,V) = Concat(head_1, ..., head_h)W^O
```

See [[../concepts/multi-head-attention.md]] for details.

## Related Concepts

- [[../concepts/self-attention.md]] - When Q, K, V all come from the same sequence
- [[../concepts/multi-head-attention.md]] - Running this function multiple times in parallel
- [[../concepts/masked-self-attention.md]] - Using masking in decoder
- [[attention-mechanisms.md]] - Comparison with other attention types

## Section References

- Main definition: §3.2.1, Equation 1
- Scaling justification: §3.2.1, footnote 4
- Diagram: Figure 2 (left)
- Comparison with additive attention: §3.2.1
