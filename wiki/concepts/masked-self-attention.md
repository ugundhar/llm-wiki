# Masked Self-Attention

**Used in**: Decoder self-attention layers

---

## The Problem

In the decoder, each position should only depend on **previous positions**, not future ones. This maintains the **auto-regressive property** required for generation.

Without masking:
- Position 5 could "see" position 6, 7, 8...
- During training, model would cheat by looking at future tokens
- During inference, this wouldn't work (future tokens don't exist yet)

## The Solution

From §3.1:

> "We also modify the self-attention sub-layer in the decoder stack to prevent positions from attending to subsequent positions. This masking, combined with fact that the output embeddings are offset by one position, ensures that the predictions for position i can depend only on the known outputs at positions less than i."

## Implementation

From §3.2.3:

> "We need to prevent leftward information flow in the decoder to preserve the auto-regressive property. We implement this inside of scaled dot-product attention by masking out (setting to −∞) all values in the input of the softmax which correspond to illegal connections."

### Mathematical Details

Normal attention:
```
Attention(Q, K, V) = softmax(QK^T / √d_k) V
```

Masked attention:
```
Attention(Q, K, V) = softmax(Mask(QK^T / √d_k)) V
```

Where `Mask` sets future positions to -∞:

```
Score matrix (before masking):
     k1   k2   k3   k4
q1 [ s11  s12  s13  s14 ]
q2 [ s21  s22  s23  s24 ]
q3 [ s31  s32  s33  s34 ]
q4 [ s41  s42  s43  s44 ]

After masking (future positions → -∞):
     k1   k2   k3   k4
q1 [ s11  -∞   -∞   -∞  ]
q2 [ s21  s22  -∞   -∞  ]
q3 [ s31  s32  s33  -∞  ]
q4 [ s41  s42  s43  s44 ]
```

After softmax, -∞ becomes 0, so position i cannot attend to j where j > i.

## Why -∞?

Setting scores to -∞ ensures softmax outputs 0:
```
softmax(-∞) = exp(-∞) / Σexp(...) = 0 / Σ = 0
```

This completely prevents information flow from future positions.

## Offset Embeddings

From §3.1:

> "The output embeddings are offset by one position."

During training:
- Input: [START, word1, word2, word3]
- Target: [word1, word2, word3, END]

This ensures:
- Position 1 predicts word1 (given START)
- Position 2 predicts word2 (given START, word1)
- Position 3 predicts word3 (given START, word1, word2)

## Visualization

Figure 2 (left) shows masking as an optional step in scaled dot-product attention.

The mask is a triangular matrix:
```
1 0 0 0
1 1 0 0
1 1 1 0
1 1 1 1
```

Where 1 = allowed, 0 = masked (set to -∞).

## Decoder Architecture

From §3.1:

Each decoder layer has:
1. **Masked multi-head self-attention** (prevents looking ahead)
2. **Encoder-decoder attention** (not masked - can see all encoder outputs)
3. **Feed-forward network**

Only the self-attention is masked; encoder-decoder attention sees the full input sequence.

## During Inference

During generation:
1. Start with [START] token
2. Generate one token at a time
3. Append to sequence, feed back as input
4. Masking ensures consistency with training

**Key insight**: The mask during inference is automatic (future tokens don't exist), so training with masking ensures the model learns to work this way.

## Causal Attention

Masked self-attention is also called **causal attention** because:
- Each position can only depend on past/present (causes)
- Cannot depend on future (effects)
- Maintains temporal causality

This term is common in later literature (GPT, etc.).

## Encoder vs Decoder Self-Attention

| Aspect | Encoder Self-Attention | Decoder Self-Attention |
|--------|------------------------|------------------------|
| **Masking** | No masking | Masked (triangular) |
| **Can attend to** | All positions | Only past positions |
| **Bi-directional** | Yes | No (causal) |
| **Use case** | Understanding input | Generating output |

## Related Concepts

- [[self-attention.md]] - Base mechanism being masked
- [[multi-head-attention.md]] - Masking applied within each head
- [[../methods/scaled-dot-product-attention.md]] - Where masking is implemented
- [[../methods/transformer-architecture.md]] - Decoder architecture

## Section References

- Masking description: §3.1
- Implementation: §3.2.3, under "Applications of Attention in our Model"
- Diagram: Figure 2
