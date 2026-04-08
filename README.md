# LLM Wiki

A pattern for building personal knowledge bases using LLMs.

## What is this?

Instead of traditional RAG (retrieve chunks → generate answer), this approach uses an LLM to **incrementally build and maintain** a structured, interlinked wiki as you read documents.

- **You** curate sources and ask questions
- **LLM** does all the bookkeeping — summarizing, cross-referencing, filing, maintaining consistency

Knowledge compounds instead of getting lost in chat history.

## Example: "Attention Is All You Need" Paper

This wiki contains a complete breakdown of the foundational Transformer paper:

### 📚 16 Interlinked Pages

**Concepts**
- Self-Attention
- Multi-Head Attention
- Positional Encoding
- Residual Connections
- Masked Self-Attention
- Layer Normalization

**Methods**
- Scaled Dot-Product Attention
- Transformer Architecture
- Feed-Forward Network

**Experiments**
- Training Details
- Machine Translation Results (28.4 BLEU)
- Parsing Results (91.3 F1)

**Connections**
- Self-Attention vs RNNs
- Attention Interpretability
- Why Attention Is All You Need

## Structure

```
.
├── CLAUDE.md          # Schema/instructions for the LLM
├── raw/               # Source documents (immutable)
│   └── *.pdf          # Papers, articles, etc.
└── wiki/              # LLM-generated knowledge base
    ├── index.md       # Master catalog
    ├── log.md         # Chronological record
    ├── overview.md    # Paper summary
    ├── concepts/      # Concept pages
    ├── methods/       # Technical methods
    ├── experiments/   # Results and findings
    └── connections/   # Cross-cutting insights
```

## How to Use

1. **Clone this repo**
2. **Open `wiki/` folder in Obsidian** (or any markdown viewer)
3. **Explore** using graph view to see connections
4. **Add your own sources** to `raw/` and ask your LLM to ingest them

## Tools Used

- **Claude Code** - AI agent for building/maintaining the wiki
- **Obsidian** - Markdown viewer with graph visualization

## The Pattern

This is a general pattern — you can apply it to:
- Research papers
- Technical documentation
- Books
- Meeting notes
- Course materials
- Any domain where knowledge compounds

See `CLAUDE.md` for the full schema and workflows.

## License

MIT - Feel free to use and adapt for your own knowledge bases.

---

Built with Claude Code 🤖
