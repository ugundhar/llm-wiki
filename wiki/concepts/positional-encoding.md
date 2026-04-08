# Positional Encoding

---

## The Problem

The Transformer contains **no recurrence and no convolution**. This is great for parallelization, but creates a problem: the model has no inherent notion of token order.

Without positional information:
- "The cat chased the dog"
- "The dog chased the cat"

...would be treated identically (just a bag of words)!

## The Solution

Add "positional encodings" to the input embeddings at the bottom of the encoder and decoder stacks. These encodings inject information about the relative or absolute position of tokens in the sequence.

## Sinusoidal Positional Encoding

The paper uses sine and cosine functions of different frequencies:

```
PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

Where:
- `pos` = position in the sequence (0, 1, 2, ...)
- `i` = dimension index (0 to d_model/2)
- Each dimension of the positional encoding corresponds to a sinusoid

**Key properties**:
- The wavelengths form a geometric progression from 2π to 10000·2π
- For any fixed offset k, PE(pos+k) can be represented as a **linear function** of PE(pos)
- This allows the model to easily learn to attend by relative positions

## How It's Used

From §3.5:

1. Token embeddings are computed: dimension d_model = 512
2. Positional encodings are computed: same dimension d_model = 512
3. The two are **summed** (element-wise addition)
4. This sum becomes the input to the encoder/decoder stack

## Learned vs Sinusoidal

The paper experimented with **learned positional embeddings** (trainable parameters) instead of fixed sinusoids.

**Result** (Table 3, row E): The two versions produced nearly identical results.

**Why use sinusoids then?**
- May allow the model to **extrapolate to sequence lengths longer** than those encountered during training
- Fixed functions require no learned parameters

## Comparison to Other Approaches

Many choices of positional encodings exist:
- **Learned absolute positions**: ConvS2S uses this
- **Relative positions**: Some models encode relative distances between tokens
- **Sinusoidal (this paper)**: Fixed function based on position

The Transformer uses sinusoidal because:
1. It's parameter-free
2. It worked just as well as learned embeddings empirically
3. It may generalize better to longer sequences

## Why Not Just Append Position as a Feature?

The positional encodings have the **same dimension as embeddings** (d_model = 512) so they can be summed. This allows:
- The model to blend positional and semantic information
- Each dimension to capture both meaning and position
- Easier for attention to weigh both signals together

## Historical Note

Positional encodings were not new to this paper - they'd been used before in models like ConvS2S. But the specific sinusoidal formulation is novel.

## Related Concepts

- [[../methods/transformer-architecture.md]] - Where positional encoding fits in the architecture
- [[self-attention.md]] - Why self-attention needs positional information
- [[embeddings.md]] - How token embeddings and positional encodings combine

## Section References

- Main discussion: §3.5
- Learned vs sinusoidal comparison: §6.2, Table 3 row (E)
