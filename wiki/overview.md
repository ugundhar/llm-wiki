# Attention Is All You Need

**Authors**: Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin
**Affiliation**: Google Brain, Google Research, University of Toronto
**Published**: NIPS 2017
**arXiv**: 1706.03762v7

---

## Abstract Summary

The dominant sequence transduction models (like machine translation) were based on complex recurrent or convolutional neural networks with encoder-decoder architectures. This paper proposes the **Transformer** — a new, simpler architecture based **solely on attention mechanisms**, completely removing recurrence and convolutions.

## Main Contributions

1. **First attention-only architecture**: The Transformer is the first sequence transduction model that relies entirely on self-attention, without RNNs or CNNs
2. **Superior performance**: Achieved 28.4 BLEU on English-to-German translation (new state-of-the-art, 2+ BLEU improvement)
3. **Massive parallelization**: Significantly more parallelizable than recurrent models, dramatically reducing training time
4. **Fast training**: Trained in just 12 hours on 8 GPUs (base model) vs. days/weeks for previous SOTA
5. **Generalizable**: Successfully applied to English constituency parsing, showing it works beyond translation

## Key Results

- **English-to-German**: 28.4 BLEU (previous best: 26.36)
- **English-to-French**: 41.8 BLEU after 3.5 days on 8 GPUs
- **Training cost**: 3.3×10¹⁸ FLOPs (base model) — a **fraction** of previous models
- **Parsing**: 91.3 F1 on WSJ (competitive with specialized parsers)

## Why This Matters

**Before Transformers**: Sequence models relied on RNNs/LSTMs, which process tokens sequentially (word 1 → word 2 → word 3...). This:
- Prevents parallelization (can't compute word 5 until word 4 is done)
- Makes learning long-range dependencies hard (gradient paths are long)
- Is slow to train on long sequences

**The Transformer Breakthrough**: By using only attention mechanisms, all tokens are processed in parallel, and any two positions connect with a constant number of operations. This is fundamentally faster and better at capturing dependencies.

## Impact

This paper is the foundation of modern NLP. It introduced the architecture that powers:
- BERT (encoder-only Transformer)
- GPT series (decoder-only Transformer)
- T5, BART (encoder-decoder Transformers)
- Virtually all large language models today

The title "Attention Is All You Need" proved prophetic — self-attention became the dominant paradigm in deep learning, extending beyond NLP to vision (ViT), speech, and multimodal models.

---

## Reading Status

- [x] Abstract and Introduction (§1)
- [x] Background (§2)
- [x] Model Architecture (§3)
  - [x] Encoder and Decoder Stacks (§3.1)
  - [x] Attention Mechanisms (§3.2)
  - [x] Position-wise Feed-Forward Networks (§3.3)
  - [x] Embeddings and Positional Encoding (§3.4-3.5)
- [x] Why Self-Attention (§4)
- [x] Training (§5)
- [x] Results (§6)
- [x] Conclusion (§7)

**Status**: Complete! Full paper read and wiki built.

---

## Related Wiki Pages

**Core Concepts**: [[concepts/self-attention.md]], [[concepts/multi-head-attention.md]], [[concepts/positional-encoding.md]], [[concepts/masked-self-attention.md]]

**Architecture**: [[methods/transformer-architecture.md]], [[methods/scaled-dot-product-attention.md]], [[methods/feed-forward-network.md]]

**Results**: [[experiments/machine-translation-results.md]], [[experiments/parsing-results.md]], [[experiments/training-details.md]]

**Key Insights**: [[connections/why-attention-is-all-you-need.md]], [[connections/self-attention-vs-rnns.md]], [[connections/attention-interpretability.md]]

See [[index.md]] for full catalog of 16 pages.
