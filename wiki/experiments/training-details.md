# Training Details

---

## Overview

This page summarizes the training regime used for the Transformer models (§5).

## Training Data

From §5.1:

### English-German (EN-DE)
- **Dataset**: WMT 2014 English-German
- **Size**: ~4.5 million sentence pairs
- **Encoding**: Byte-pair encoding (BPE)
- **Vocabulary**: ~37,000 tokens (shared source-target)
- **Batch size**: ~25,000 source tokens + ~25,000 target tokens per batch

### English-French (EN-FR)
- **Dataset**: WMT 2014 English-French
- **Size**: 36 million sentences (much larger)
- **Vocabulary**: 32,000 word-piece tokens
- **Batch size**: ~25,000 source tokens + ~25,000 target tokens per batch

**Batching strategy**: Sentence pairs batched together by approximate sequence length.

## Hardware and Schedule

From §5.2:

### Base Models
- **Hardware**: 1 machine with 8 NVIDIA P100 GPUs
- **Step time**: ~0.4 seconds per training step
- **Training steps**: 100,000 steps
- **Total time**: **12 hours**

### Big Models
- **Hardware**: Same (8 P100 GPUs)
- **Step time**: ~1.0 seconds per training step
- **Training steps**: 300,000 steps
- **Total time**: **3.5 days**

**This is dramatically faster** than prior state-of-the-art models, which took weeks to train.

## Optimizer

From §5.3:

**Adam optimizer** (Kingma & Ba, 2015) with:
- β₁ = 0.9
- β₂ = 0.98
- ε = 10⁻⁹

### Learning Rate Schedule

From §5.3, Equation 3:

```
lrate = d_model^(-0.5) · min(step_num^(-0.5), step_num · warmup_steps^(-1.5))
```

**Two phases**:
1. **Warmup** (first 4000 steps): Learning rate increases linearly
2. **Decay** (after warmup): Learning rate decreases proportionally to inverse square root of step number

**Warmup steps**: 4000

**Intuition**: Start with small learning rate to avoid instability, then gradually decrease as model converges.

## Regularization

From §5.4:

Three types of regularization during training:

### 1. Residual Dropout
Apply dropout to output of each sub-layer **before** residual connection:
```
LayerNorm(x + Dropout(Sublayer(x)))
```

**Rate**: P_drop = 0.1 for base model, 0.3 for big model (EN-FR only)

### 2. Attention Dropout
Apply dropout to attention weights **after** softmax:
```
Dropout(softmax(QK^T / √d_k))
```

**Rate**: Same as residual dropout

### 3. Label Smoothing
Smooth target distribution with value ε_ls = 0.1 (Szegedy et al., 2015)

**Effect**:
- Hurts perplexity (model becomes more uncertain)
- Improves accuracy and BLEU score
- Prevents overconfident predictions

## Inference

From §6.1:

### Model Averaging
- **Base models**: Average last 5 checkpoints (written at 10-minute intervals)
- **Big models**: Average last 20 checkpoints

### Beam Search
- **Beam size**: 4
- **Length penalty**: α = 0.6
- **Max output length**: input_length + 50
- **Early termination**: When possible

## Training Cost

From §6.1 and Table 2:

**Estimated FLOPs** (floating point operations):

| Model | EN-DE Training Cost |
|-------|---------------------|
| GNMT + RL (Wu et al.) | 2.3 × 10¹⁹ |
| ConvS2S (Gehring et al.) | 9.6 × 10¹⁸ |
| Transformer (base) | **3.3 × 10¹⁸** |
| Transformer (big) | **2.3 × 10¹⁹** |

**Key insight**: The base Transformer achieves better results than all prior models with **orders of magnitude less training cost**.

## Ablation Studies

From §6.2, Table 3:

The paper systematically varied hyperparameters to understand their importance:

| Variation | Impact |
|-----------|--------|
| Single attention head | -0.9 BLEU |
| No residual dropout | -1.2 BLEU |
| No attention dropout | -0.2 BLEU |
| Smaller d_k (16 vs 64) | -0.4 BLEU |
| Larger d_model (1024 vs 512) | +0.2 BLEU |
| Learned positional embeddings | No difference |

## Related Concepts

- [[../concepts/residual-connections.md]] - Residual dropout
- [[../methods/scaled-dot-product-attention.md]] - Attention dropout
- [[../methods/transformer-architecture.md]] - Full architecture being trained

## Section References

- Overview: §5
- Data and batching: §5.1
- Hardware: §5.2
- Optimizer: §5.3
- Regularization: §5.4
- Inference: §6.1
- Ablations: §6.2
- Results table: Table 2
