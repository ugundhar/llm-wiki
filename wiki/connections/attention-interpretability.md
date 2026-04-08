# Attention Mechanism Interpretability

---

## Overview

One side benefit of self-attention: it yields more **interpretable models** than RNNs or CNNs (§4).

From §4:

> "As side benefit, self-attention could yield more interpretable models. We inspect attention distributions from our models and present and discuss examples in the appendix. Not only do individual attention heads clearly learn to perform different tasks, many appear to exhibit behavior related to the syntactic and semantic structure of the sentences."

## Attention Visualizations

The paper includes three figures (Figures 3-5) showing attention patterns from a trained model.

### Figure 3: Long-Distance Dependencies

**Page 13, Encoder Layer 5**

Shows an attention head tracking the long-distance dependency between:
- Verb: "making"
- Complement: "difficult"

In the sentence:
> "It is in this spirit that a majority of American governments have passed new laws since 2009 making the registration or voting process more difficult."

**Observation**: The word "making" strongly attends to "difficult" (completing the phrase "making...more difficult"), despite them being separated by several tokens.

**Insight**: Some heads learn to capture **long-range syntactic dependencies**.

### Figure 4: Anaphora Resolution

**Page 14, Encoder Layer 5**

Shows attention heads that appear to perform **anaphora resolution** (pronouns referring to antecedents).

In the sentence:
> "The Law will never be perfect, but **its** application should be just - this is what we are missing, in my opinion."

**Observation**: The word "its" strongly attends to "Law" (its antecedent).

**Two heads shown**:
- Head 5: Broad attention pattern
- Head 6: Very sharp attention (focused almost entirely on "Law")

**Insight**: Some heads specialize in **coreference resolution**.

### Figure 5: Syntactic Structure

**Page 15, Encoder Layer 5**

Shows two different heads from the same layer exhibiting different syntactic behaviors.

**Top (green)**: One head appears to attend to syntactic structure at one level
**Bottom (red)**: Another head attends to a different aspect of structure

**Observation**: Heads clearly learn to perform **different tasks** related to sentence structure.

## What This Means

### 1. Diverse Learned Behaviors

Different attention heads in the same layer learn complementary patterns:
- Some track long-distance dependencies
- Some resolve coreference
- Some capture syntactic relationships
- Some focus on semantic relatedness

This supports the **multi-head attention** design: having multiple heads allows the model to focus on different types of relationships simultaneously.

### 2. Interpretability

Unlike LSTM hidden states (which are opaque), attention weights are:
- **Directly observable**: Can visualize as heatmaps
- **Meaningful**: Show which words the model focuses on
- **Diagnostic**: Can debug model behavior by examining attention

This makes Transformers more **transparent** than recurrent models.

### 3. No Explicit Supervision

The model learns these patterns **without explicit supervision**:
- No labeled data for anaphora resolution
- No syntactic annotations provided
- Emerges naturally from the translation objective

This suggests self-attention provides an **inductive bias** toward learning meaningful linguistic structure.

## Limitations of Interpretation

While suggestive, these visualizations should be interpreted carefully:

1. **Cherry-picked examples**: The paper shows selected interesting cases
2. **Correlation ≠ causation**: Attention patterns correlate with behavior but don't prove causality
3. **Complex interactions**: Attention across 6 layers × 8 heads = 48 attention matrices; hard to fully interpret

Later work (Jain & Wallace, 2019; Wiegreffe & Pinter, 2019) questioned whether attention truly explains model predictions.

## Comparison to RNNs/CNNs

**RNNs**: Hidden states are high-dimensional vectors
- Hard to interpret what each dimension represents
- No clear "focus" visualization

**CNNs**: Filter activations show local patterns
- Can visualize what filters detect
- But less clear than attention for sequence relationships

**Transformers**: Attention weights explicitly show relationships
- Natural visualization (heatmaps)
- Shows which inputs influence which outputs
- More interpretable than RNNs, though not fully transparent

## Historical Impact

These visualizations helped drive adoption of Transformers:

1. **Trust**: Researchers could see the model was learning sensible patterns
2. **Debugging**: Attention visualization became a standard debugging tool
3. **Analysis**: Spawned research into analyzing and understanding Transformers (BERTology)

Modern tools (BertViz, exBERT, etc.) build on this by providing interactive attention visualizations.

## Related Concepts

- [[multi-head-attention.md]] - Why multiple heads learn diverse patterns
- [[self-attention.md]] - The mechanism being visualized
- [[../methods/transformer-architecture.md]] - Full model architecture

## Section References

- Discussion of interpretability: §4
- Visualizations: Appendix, Figures 3-5 (pages 13-15)

## Further Reading

**Probing attention**:
- Jain, S., & Wallace, B. C. (2019). Attention is not Explanation.
- Wiegreffe, S., & Pinter, Y. (2019). Attention is not not Explanation.
- Clark, K., et al. (2019). What Does BERT Look At? (BertViz)
