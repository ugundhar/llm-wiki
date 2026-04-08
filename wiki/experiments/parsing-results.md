# English Constituency Parsing Results

---

## Overview

To evaluate if the Transformer can generalize beyond translation, the paper tested it on **English constituency parsing** (§6.3).

This task is challenging because:
- Output has strong structural constraints (parse trees)
- Output is significantly longer than input
- Small-data regime (only ~40K training sentences)

## Task Description

**Constituency parsing**: Given a sentence, produce a parse tree showing syntactic structure.

Example:
- Input: "The cat sat on the mat"
- Output: `(S (NP (DT The) (NN cat)) (VP (VBD sat) (PP (IN on) (NP (DT the) (NN mat)))))`

## Model Configuration

From §6.3:

- **Layers**: 4 (not 6)
- **d_model**: 1024 (not 512)
- **Dataset**: Penn Treebank (PTB), Wall Street Journal portion
- **Vocabulary**: 16K tokens (WSJ only), 32K tokens (semi-supervised)

**Minimal tuning**: Only selected dropout, learning rates, and beam size on dev set. All other hyperparameters unchanged from base translation model.

## Training Regimes

### WSJ Only (Discriminative)
- **Training data**: ~40K sentences from Penn Treebank
- **Task**: Direct sequence-to-sequence from sentence to linearized parse tree

### Semi-Supervised
- **Training data**: WSJ + ~17M sentences from high-confidence and BerkeleyParser corpora
- **Strategy**: Pre-train on large corpus, fine-tune on WSJ

## Results

From Table 4 (§6.3):

### WSJ Only Setting

| Model | F1 Score |
|-------|----------|
| Vinyals & Kaiser (2014) RNN seq2seq | 88.3 |
| Petrov et al. (2006) | 90.4 |
| Zhu et al. (2013) | 90.4 |
| Dyer et al. (2016) | 91.7 |
| **Transformer (4 layers)** | **91.3** |

**Finding**: Despite minimal task-specific tuning, Transformer achieves 91.3 F1, competitive with all prior work except Dyer et al.'s generative model.

### Semi-Supervised Setting

| Model | F1 Score |
|-------|----------|
| Zhu et al. (2013) | 91.3 |
| Huang & Harper (2009) | 91.3 |
| McClosky et al. (2006) | 92.1 |
| Vinyals & Kaiser (2014) | 92.1 |
| **Transformer (4 layers)** | **92.7** |
| Luong et al. (2015) multi-task | 93.0 |
| Dyer et al. (2016) generative | 93.3 |

**Finding**: Transformer achieves **92.7 F1**, outperforming most prior work. Only beaten by multi-task learning and generative models.

## Key Insights

From §6.3:

### 1. Beats BerkeleyParser on Small Data

> "In contrast to RNN sequence-to-sequence models, the Transformer outperforms the BerkeleyParser even when training only on the WSJ training set of 40K sentences."

This is significant because:
- RNN seq2seq models struggled on small data
- Transformer works well even with limited training data
- BerkeleyParser was a strong discriminative baseline (90.4 F1)

### 2. Minimal Tuning Required

The model uses almost identical hyperparameters to the translation model:
- Only changed: dropout rates, beam size, vocabulary size
- Everything else: same as base Transformer

This shows the architecture is **general-purpose**, not specific to translation.

### 3. Generalizes Well

From §6.3:

> "Our results show that despite the lack of task-specific tuning our model performs surprisingly well, yielding better results than all previously reported models with the exception of the Recurrent Neural Network Grammar."

## Inference Details

From §6.3:

- **Beam size**: 21 (much larger than translation's 4)
- **Length penalty**: α = 0.3
- **Max output length**: input_length + 300 (parse trees are long)

## Why This Matters

This experiment demonstrates:

1. **Generalization**: Transformer works beyond translation
2. **Small-data capability**: Effective even with 40K examples
3. **Structural output**: Can handle constrained outputs (parse trees)
4. **Architecture flexibility**: Same design works for different tasks

## Comparison to RNN Seq2Seq

From §6.3:

RNN sequence-to-sequence models (Vinyals & Kaiser, 2014):
- Struggled on small data (88.3 F1)
- Needed semi-supervision to reach 92.1 F1

Transformer:
- Strong on small data (91.3 F1)
- Even better with semi-supervision (92.7 F1)

## Limitations

The Transformer doesn't beat:
1. **Dyer et al. (2016)**: 91.7 F1 (WSJ only), 93.3 F1 (semi-supervised)
   - Uses Recurrent Neural Network Grammar (RNNG)
   - Explicitly models tree structure
   - Generative model (not discriminative seq2seq)

2. **Luong et al. (2015)**: 93.0 F1
   - Multi-task learning across several tasks
   - Shares representations across tasks

But these models are more complex and task-specific.

## Historical Impact

This result helped establish that:
- Transformers are not just for translation
- The architecture is general-purpose
- Attention-based models work for structured prediction

Later work applied Transformers to:
- Question answering (SQuAD)
- Sentence classification (GLUE)
- Named entity recognition
- Summarization
- And virtually all NLP tasks

## Related Pages

- [[../methods/transformer-architecture.md]] - Architecture used (4-layer variant)
- [[machine-translation-results.md]] - Primary task results
- [[../connections/generalization-across-tasks.md]] - How Transformer generalizes

## Section References

- Results and discussion: §6.3
- Results table: Table 4
- Test set: Section 23 of WSJ (standard evaluation)
