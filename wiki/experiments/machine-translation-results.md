# Machine Translation Results

---

## Overview

The Transformer achieved state-of-the-art results on both WMT 2014 English-German and English-French translation tasks (§6.1).

## English-to-German (EN-DE)

From Table 2:

| Model | BLEU | Training Cost (FLOPs) |
|-------|------|----------------------|
| ByteNet | 23.75 | - |
| GNMT + RL | 24.6 | 2.3 × 10¹⁹ |
| ConvS2S | 25.16 | 9.6 × 10¹⁸ |
| MoE | 26.03 | 2.0 × 10¹⁹ |
| GNMT + RL Ensemble | 26.30 | 1.8 × 10²⁰ |
| ConvS2S Ensemble | 26.36 | 7.7 × 10¹⁹ |
| **Transformer (base)** | **27.3** | **3.3 × 10¹⁸** |
| **Transformer (big)** | **28.4** | **2.3 × 10¹⁹** |

### Key Findings

1. **Base model beats all ensembles**: 27.3 BLEU vs previous best ensemble 26.36
2. **Big model is new SOTA**: 28.4 BLEU, improving by **+2.0 BLEU** over previous best
3. **Training efficiency**: Base model uses **~1/3 the FLOPs** of previous single models
4. **Training time**: 3.5 days on 8 P100 GPUs (big model)

## English-to-French (EN-FR)

From Table 2:

| Model | BLEU | Training Cost (FLOPs) |
|-------|------|----------------------|
| Deep-Att + PosUnk | 39.2 | 1.0 × 10²⁰ |
| GNMT + RL | 39.92 | 1.4 × 10²⁰ |
| ConvS2S | 40.46 | 1.5 × 10²⁰ |
| MoE | 40.56 | 1.2 × 10²⁰ |
| Deep-Att + PosUnk Ensemble | 40.4 | 8.0 × 10²⁰ |
| GNMT + RL Ensemble | 41.16 | 1.1 × 10²¹ |
| ConvS2S Ensemble | 41.29 | 1.2 × 10²¹ |
| **Transformer (base)** | **38.1** | - |
| **Transformer (big)** | **41.8** | - |

### Key Findings

1. **Big model is new single-model SOTA**: 41.8 BLEU (previously 40.56)
2. **Beats ensembles**: Outperforms best ensemble (41.29) with single model
3. **Training cost**: Less than **1/4** the cost of previous SOTA
4. **Dropout difference**: Big model used P_drop = 0.1 (vs 0.3 for EN-DE)

## Model Configurations

### Base Model
- N = 6 layers
- d_model = 512
- d_ff = 2048
- h = 8 heads
- d_k = d_v = 64
- P_drop = 0.1
- Training: 100K steps, 12 hours

### Big Model
- N = 6 layers
- d_model = 1024
- d_ff = 4096
- h = 16 heads
- d_k = d_v = 64
- P_drop = 0.3 (0.1 for EN-FR)
- Training: 300K steps, 3.5 days

## Inference Details

From §6.1:

- **Model averaging**: Last 5 checkpoints (base), last 20 (big)
- **Beam search**: Beam size 4, length penalty α = 0.6
- **Max length**: input_length + 50 with early termination

## Significance

From §6.1:

> "On the WMT 2014 English-to-German translation task, the big transformer model outperforms the best previously reported models (including ensembles) by more than 2.0 BLEU, establishing a new state-of-the-art BLEU score of 28.4."

**Why this matters**:
1. **First attention-only model** to achieve SOTA on translation
2. **Proves recurrence is unnecessary** for sequence transduction
3. **Dramatically faster training** than prior models
4. **Scales well**: Bigger model (1024 vs 512 dim) gives substantial gains

## Comparison to Prior Work

### vs GNMT (Wu et al., 2016)
- GNMT: Complex 8-layer LSTM with residual connections, attention
- Training: Weeks on many GPUs
- Result: 24.6 BLEU (single), 26.30 (ensemble)
- **Transformer wins**: +3.8 BLEU single, +2.1 over ensemble

### vs ConvS2S (Gehring et al., 2017)
- ConvS2S: Convolutional encoder-decoder with attention
- Training: High computational cost
- Result: 25.16 BLEU (single), 26.36 (ensemble)
- **Transformer wins**: +2.2 BLEU single, +2.0 over ensemble

### vs MoE (Shazeer et al., 2017)
- MoE: Mixture of experts with conditional computation
- Result: 26.03 BLEU
- **Transformer wins**: +2.4 BLEU

## Test Set

All results reported on **newstest2014** test set for both language pairs.

## Related Pages

- [[training-details.md]] - How the models were trained
- [[../methods/transformer-architecture.md]] - Architecture details
- [[model-variations.md]] - Ablation studies on hyperparameters
- [[parsing-results.md]] - Generalization to other tasks

## Section References

- Main results: §6.1, Table 2
- Model configurations: Table 3
- Inference details: §6.1
