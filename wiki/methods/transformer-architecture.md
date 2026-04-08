# Transformer Architecture

---

## High-Level Overview

The Transformer is an **encoder-decoder architecture** that uses:
- **Stacked self-attention** layers
- **Point-wise feed-forward networks**
- **No recurrence or convolution**

This is the first sequence transduction model that relies entirely on attention mechanisms (§2).

## Architecture Diagram

See Figure 1 (page 3) for the complete architecture visualization.

## Encoder Stack

From §3.1:

**Structure**: N = 6 identical layers

Each encoder layer contains **two sub-layers**:

1. **Multi-head self-attention mechanism**
   - Each position attends to all positions in the previous layer
   - Fully parallelizable

2. **Position-wise feed-forward network**
   - Simple fully connected network
   - Applied independently to each position

**Residual connections**: Around each sub-layer, followed by layer normalization:
```
LayerNorm(x + Sublayer(x))
```

**Dimension**: All sub-layers produce output of dimension d_model = 512

### Encoder Flow

```
Input Embedding
    + Positional Encoding
    ↓
[Repeat N=6 times:
    Multi-Head Self-Attention
      + Residual + LayerNorm
      ↓
    Feed-Forward Network
      + Residual + LayerNorm
]
    ↓
Encoder Output (z)
```

## Decoder Stack

From §3.1:

**Structure**: N = 6 identical layers

Each decoder layer contains **three sub-layers**:

1. **Masked multi-head self-attention**
   - Each position attends only to earlier positions (prevents looking ahead)
   - Maintains auto-regressive property

2. **Multi-head encoder-decoder attention**
   - Queries from previous decoder layer
   - Keys and values from encoder output
   - Allows decoder to attend over full input sequence

3. **Position-wise feed-forward network**
   - Same as encoder

**Residual connections**: Around each sub-layer, followed by layer normalization

**Masking**: Self-attention is modified to prevent positions from attending to subsequent positions (sets them to -∞ before softmax)

**Output offset**: Output embeddings are shifted right by one position (teacher forcing during training)

### Decoder Flow

```
Output Embedding (shifted right)
    + Positional Encoding
    ↓
[Repeat N=6 times:
    Masked Multi-Head Self-Attention
      + Residual + LayerNorm
      ↓
    Multi-Head Encoder-Decoder Attention
      + Residual + LayerNorm
      ↓
    Feed-Forward Network
      + Residual + LayerNorm
]
    ↓
Linear
    ↓
Softmax
    ↓
Output Probabilities
```

## Embeddings and Positional Encoding

From §3.4-3.5:

1. **Token embeddings**: Convert input/output tokens to vectors of dimension d_model = 512
2. **Weight sharing**: Same weight matrix used for:
   - Input embedding
   - Output embedding
   - Pre-softmax linear transformation
3. **Embedding scaling**: Multiply embedding weights by √d_model
4. **Positional encoding**: Sinusoidal functions added to embeddings

## Hyperparameters (Base Model)

From §3 and Table 3:

| Parameter | Value | Description |
|-----------|-------|-------------|
| N | 6 | Number of encoder/decoder layers |
| d_model | 512 | Model dimension |
| d_ff | 2048 | Feed-forward inner dimension |
| h | 8 | Number of attention heads |
| d_k | 64 | Dimension of queries/keys (d_model/h) |
| d_v | 64 | Dimension of values (d_model/h) |
| P_drop | 0.1 | Dropout rate |
| ε_ls | 0.1 | Label smoothing |

## Big Model

For the best results (28.4 BLEU on EN-DE):

| Parameter | Value |
|-----------|-------|
| N | 6 |
| d_model | 1024 |
| d_ff | 4096 |
| h | 16 |
| P_drop | 0.3 |

Training: 300K steps, 3.5 days on 8 P100 GPUs

## Why This Architecture Works

From §4 (Why Self-Attention):

Compared to recurrent and convolutional layers:

| Metric | Self-Attention | Recurrent | Convolutional |
|--------|----------------|-----------|---------------|
| Complexity per layer | O(n²·d) | O(n·d²) | O(k·n·d²) |
| Sequential operations | **O(1)** | O(n) | **O(1)** |
| Maximum path length | **O(1)** | O(n) | O(log_k(n)) |

**Key advantages**:
1. **Constant path length** between any two positions → easier to learn long-range dependencies
2. **Parallelizable** → much faster training
3. **When n < d** (typical for sentences): self-attention is faster than recurrent layers

## Auto-Regressive Generation

During inference:
1. Start with a start token
2. Decoder generates one token at a time
3. Each new token is fed back as input for the next step
4. Continue until end token or max length

During training:
- Teacher forcing: feed ground truth tokens, not model predictions
- Masking ensures each position only depends on earlier positions

## Related Concepts

- [[../concepts/self-attention.md]] - Core mechanism in encoder
- [[../concepts/multi-head-attention.md]] - Attention implementation
- [[../concepts/positional-encoding.md]] - Adding position information
- [[../concepts/residual-connections.md]] - Connecting layers
- [[feed-forward-network.md]] - Second sub-layer in each block
- [[../concepts/masked-self-attention.md]] - Decoder self-attention

## Section References

- Overall architecture: §3
- Encoder: §3.1
- Decoder: §3.1
- Attention mechanism: §3.2
- Feed-forward: §3.3
- Embeddings: §3.4
- Positional encoding: §3.5
- Why self-attention: §4
- Hyperparameters: Table 3
- Diagram: Figure 1
