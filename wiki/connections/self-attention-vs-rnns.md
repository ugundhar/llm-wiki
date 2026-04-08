# Self-Attention vs RNNs

**Topic**: Comparison of architectural choices for sequence modeling

---

## The Fundamental Difference

### RNNs (Recurrent Neural Networks)
Process sequences **sequentially**:
```
h₁ → h₂ → h₃ → h₄ → ... → hₙ
```
Each hidden state hₜ depends on the previous state hₜ₋₁.

### Self-Attention (Transformer)
Process all positions **in parallel**:
```
All positions attend to all other positions simultaneously
```
No sequential dependency between positions.

## Computational Complexity

From Table 1 (§4):

| Metric | Self-Attention | Recurrent | Winner |
|--------|----------------|-----------|---------|
| **Complexity per layer** | O(n²·d) | O(n·d²) | Depends: Self-attention wins when n < d |
| **Sequential operations** | O(1) | O(n) | **Self-attention** (constant vs linear) |
| **Maximum path length** | O(1) | O(n) | **Self-attention** (constant vs linear) |

Where:
- n = sequence length
- d = representation dimension (512 in this paper)

## Key Insight: When n < d

From §4:

> "Self-attention layers are faster than recurrent layers when the sequence length n is smaller than the representation dimensionality d, which is most often the case with sentence representations used by state-of-the-art models in machine translations."

For typical sentence lengths (n = 20-60 tokens) and representation dimensions (d = 512-1024), self-attention is **faster** per layer.

## Parallelization

### RNNs: Inherently Sequential

From §1:

> "Recurrent models typically factor computation along the symbol positions of the input and output sequences. Aligning the positions to steps in computation time, they generate a sequence of hidden states hₜ, as a function of the previous hidden state hₜ₋₁ and the input for position t. This inherently sequential nature precludes parallelization within training examples, which becomes critical at longer sequence lengths."

**Problem**: Can't compute hₜ until hₜ₋₁ is done. This:
- Prevents GPU parallelization within examples
- Limits batching across examples (memory constraints)
- Makes training slow on long sequences

### Self-Attention: Fully Parallel

All positions can be computed simultaneously using matrix operations:
```
Attention(Q, K, V) = softmax(QK^T / √d_k) V
```

**Benefits**:
- Full GPU utilization
- Larger batch sizes possible
- Training is **dramatically faster**

**Empirical evidence**: Base Transformer trained in **12 hours** vs weeks for LSTM models.

## Long-Range Dependencies

From §4:

> "Learning long-range dependencies is a key challenge in many sequence transduction tasks. One key factor affecting the ability to learn such dependencies is the length of the paths forward and backward signals have to traverse in the network."

### RNNs: Long Path Length

To connect position 1 to position 100:
- Forward pass: signal must pass through 99 intermediate states
- Backward pass: gradient must backpropagate through 99 states
- Path length: **O(n)**

**Problems**:
- Vanishing/exploding gradients
- Hard to learn dependencies between distant tokens
- Information gets diluted over long sequences

### Self-Attention: Constant Path Length

Any position can attend directly to any other position:
- Forward: Direct connection via attention
- Backward: Direct gradient path
- Path length: **O(1)** for any pair of positions

**Benefits**:
- Easier to learn long-range dependencies
- No vanishing gradient problem for long distances
- Model can directly see relationships between distant words

## Memory Constraints

From §1:

RNNs:
> "Recent work has achieved significant improvements in computational efficiency through factorization tricks and conditional computation, while also improving model performance in case of the latter. The fundamental constraint of sequential computation, however, remains."

Even with optimization techniques, RNNs are fundamentally limited by sequential processing.

## Attention Mechanisms in RNNs

From §1:

> "In all but a few cases, however, such attention mechanisms are used in conjunction with a recurrent network."

**Prior work**: RNNs + attention (e.g., Bahdanau attention in NMT)
- Attention helps with long-range dependencies
- But still has sequential bottleneck in RNN layers

**This paper's innovation**: Attention **without** RNNs
- Removes sequential bottleneck entirely
- Proves recurrence is not necessary

## Empirical Performance

From Table 2 (§6.1):

### vs GNMT (LSTM-based)
- GNMT: 24.6 BLEU (EN-DE)
- Transformer: **28.4 BLEU** (+3.8)
- Training: GNMT takes weeks; Transformer takes 3.5 days

### Training Cost
- GNMT: 2.3 × 10¹⁹ FLOPs
- Transformer (big): 2.3 × 10¹⁹ FLOPs (same cost)
- **But Transformer achieves much better results for same cost**

## Trade-offs

### Self-Attention Advantages
✅ Fully parallelizable (O(1) sequential operations)
✅ Constant path length for long-range dependencies
✅ Easier to train (no vanishing gradients across distance)
✅ Interpretable (can visualize attention weights)

### Self-Attention Disadvantages
❌ O(n²) complexity in sequence length
❌ Memory grows quadratically with sequence length
❌ For very long sequences (n > 1000), can be expensive

### RNN Advantages
✅ O(n·d²) complexity (linear in sequence length)
✅ Fixed memory per timestep
✅ Natural for streaming/online processing

### RNN Disadvantages
❌ Sequential bottleneck (O(n) operations)
❌ Long path length for distant dependencies
❌ Slow to train
❌ Vanishing/exploding gradients

## Restricted Self-Attention

From §4:

For very long sequences, self-attention could be restricted to a neighborhood of size r:
- Complexity: O(r·n·d) instead of O(n²·d)
- Maximum path length: O(n/r) instead of O(1)
- Trade-off between efficiency and connectivity

The paper mentions this as future work but doesn't implement it.

## Historical Impact

This comparison proved transformative for the field:

**Before**: RNNs/LSTMs were considered essential for sequence modeling
**After**: Most modern NLP uses Transformers exclusively (BERT, GPT, T5)

The paper conclusively demonstrated that:
1. Recurrence is **not necessary** for sequence transduction
2. Attention alone is **sufficient** and **superior**
3. Parallelization benefits **outweigh** the O(n²) cost for typical sequences

## Related Concepts

- [[../concepts/self-attention.md]] - Core self-attention mechanism
- [[../methods/transformer-architecture.md]] - How self-attention is stacked
- [[../concepts/positional-encoding.md]] - How position information is added without recurrence
- [[../experiments/machine-translation-results.md]] - Empirical comparison

## Section References

- Complexity comparison: §4, Table 1
- RNN limitations: §1
- Long-range dependencies: §4
- Results: §6.1, Table 2
