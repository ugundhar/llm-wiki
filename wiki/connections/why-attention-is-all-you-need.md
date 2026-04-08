# Why Attention Is All You Need

**Core thesis of the paper**

---

## The Central Claim

The paper's title makes a bold claim: you can build a state-of-the-art sequence transduction model using **only attention mechanisms**, without any recurrence or convolution.

From Abstract:

> "We propose a new simple network architecture, the Transformer, based solely on attention mechanisms, dispensing with recurrence and convolutions entirely."

## Historical Context

### Before This Paper

**Standard approach** for sequence tasks (2012-2017):
- RNNs/LSTMs for sequential processing
- Optionally + attention mechanism
- Examples: seq2seq, GNMT, attention mechanism (Bahdanau 2014)

From §1:

> "In all but a few cases, however, such attention mechanisms are used in conjunction with a recurrent network."

**Conventional wisdom**: Recurrence is necessary to process sequences because:
- You need to maintain state across positions
- Sequential dependencies require sequential processing
- Position information comes from the order of processing

### This Paper's Innovation

**New approach**: Attention-only architecture
- No recurrence at all
- No convolution either
- Pure self-attention + position-wise feed-forward

From §2:

> "To the best of our knowledge, however, the Transformer is the first transduction model relying entirely on self-attention to compute representations of its input and output without using sequence-aligned RNNs or convolution."

## The Three Desiderata (§4)

The paper evaluates architectures on three criteria:

### 1. Computational Complexity Per Layer

**Goal**: Minimize total computation

**Results** (Table 1):
- Self-Attention: O(n²·d)
- Recurrent: O(n·d²)
- Convolutional: O(k·n·d²)

**When n < d** (typical for sentences): Self-attention wins.

### 2. Parallelizable Computation

**Goal**: Minimize sequential operations (more parallel = faster training)

**Results**:
- Self-Attention: **O(1)** ✅
- Recurrent: O(n) ❌
- Convolutional: **O(1)** ✅

Self-attention can be fully parallelized.

### 3. Path Length for Long-Range Dependencies

**Goal**: Minimize path length between any two positions (shorter = easier to learn dependencies)

**Results**:
- Self-Attention: **O(1)** ✅
- Recurrent: O(n) ❌
- Convolutional: O(log_k(n))

**Quote** from §4:

> "Learning long-range dependencies is a key challenge in many sequence transduction tasks. One key factor affecting the ability to learn such dependencies is the length of the paths forward and backward signals have to traverse in the network. The shorter these paths between any combination of positions in the input and output sequences, the easier it is to learn long-range dependencies."

Self-attention connects any two positions with **constant path length**.

## What Makes Attention Sufficient?

The paper shows you can build a complete sequence model with just:

### 1. Self-Attention
Relates positions within a sequence
- Captures dependencies
- Provides context from other positions
- Fully parallelizable

### 2. Position-wise Feed-Forward
Processes each position independently
- Adds non-linearity
- Increases model capacity
- Simple and efficient

### 3. Positional Encoding
Injects position information
- Fixed sinusoidal functions
- No learned sequential processing needed
- Allows model to use position

### 4. Residual Connections + LayerNorm
Enables deep networks
- Stable training
- Gradient flow
- Standard technique

**That's it.** No recurrence, no convolution needed.

## Empirical Proof

The paper proves the claim empirically:

### Machine Translation (§6.1)

| Model | EN-DE BLEU | Training Cost |
|-------|------------|---------------|
| Best RNN (GNMT ensemble) | 26.30 | 1.8 × 10²⁰ |
| Best CNN (ConvS2S ensemble) | 26.36 | 7.7 × 10¹⁹ |
| **Transformer (big)** | **28.4** | **2.3 × 10¹⁹** |

Attention-only beats recurrent and convolutional models decisively.

### Parsing (§6.3)

Transformer achieves 91.3 F1 on WSJ parsing with only 40K examples, competitive with specialized parsers.

Shows the approach generalizes beyond translation.

### Training Speed

- Base model: **12 hours** (vs weeks for RNN models)
- Big model: **3.5 days** (vs weeks/months for ensemble models)

Parallelization advantage is real and dramatic.

## What Was Surprising

Several results challenged conventional wisdom:

### 1. No Recurrence Needed

**Expectation**: Sequential processing is essential for sequences
**Reality**: Direct connections via attention work better

### 2. Sinusoidal Positions Sufficient

**Expectation**: Need to learn positional representations
**Reality**: Fixed sinusoids work as well as learned embeddings (Table 3, row E)

### 3. Simple Architecture Works

**Expectation**: Need complex gating, memory cells, etc.
**Reality**: Self-attention + FFN is enough

### 4. Scales to Long Sequences

**Expectation**: O(n²) complexity would be prohibitive
**Reality**: For n < 100 (typical sentences), it's fine and worth the benefits

## Why the Title?

The title "Attention Is All You Need" is provocative and memorable:

1. **Bold claim**: Challenges entire field's assumptions
2. **Catchy**: Plays on Beatles song "All You Need Is Love"
3. **Memorable**: Easy to cite and remember
4. **Accurate**: Literally true - the model uses only attention (+ FFN, which is trivial)

The title helped drive adoption by making the key insight clear and memorable.

## Impact and Legacy

This paper sparked a paradigm shift:

**2017**: RNNs/LSTMs dominant for NLP
**2018+**: Transformers everywhere (BERT, GPT, T5, etc.)

The claim "Attention Is All You Need" proved to be understated - attention became the foundation of:
- All modern LLMs
- Vision Transformers (ViT)
- Multimodal models (CLIP, Flamingo)
- Protein folding (AlphaFold 2)
- Speech recognition
- Reinforcement learning

## Related Pages

- [[self-attention-vs-rnns.md]] - Detailed comparison with recurrent models
- [[../concepts/self-attention.md]] - The core mechanism
- [[../methods/transformer-architecture.md]] - How it's all put together
- [[../experiments/machine-translation-results.md]] - Empirical proof

## Section References

- Main thesis: Abstract, §1, §2
- Three desiderata: §4
- Comparison table: Table 1
- Results proving the claim: §6
