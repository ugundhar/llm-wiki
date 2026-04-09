# LLM Wiki

A pattern for building personal knowledge bases using LLMs.

**Inspired by [Andrej Karpathy's post](https://x.com/karpathy) on LLM knowledge bases.**

---

## The Problem

Every developer has the same experience:

- Read a paper → Take notes → Forget 80% in 2 weeks
- Read documentation → Highlight stuff → Can't find it later
- Watch tutorials → Feel productive → Google the same thing next month

**The problem isn't your memory. It's your system.**

---

## Why RAG Falls Short

Most people's experience with LLMs and documents looks like RAG:

1. Upload documents
2. Chunk them into pieces
3. Store in vector database
4. Retrieve relevant chunks when you ask
5. LLM generates answer from chunks

**But RAG is broken for personal knowledge:**

| Problem | Why It Happens |
|---------|----------------|
| ❌ Rediscovers knowledge every time | No persistent synthesis — starts from scratch on each query |
| ❌ Can't connect ideas across documents | Retrieves fragments, doesn't understand relationships |
| ❌ Doesn't know what it knows | No map, no structure — just chunks in vector space |
| ❌ Can't flag contradictions | Paper A says X, Paper B says Y — RAG doesn't notice |

**RAG is a search engine. Not a knowledge system.**

---

## The LLM Wiki Pattern

Instead of retrieving chunks, the LLM **builds and maintains** a structured knowledge base.

### How It Works

```
┌─────────────────┐
│   Raw Sources   │  ← Papers, articles, docs, images
│   (raw/)        │
└────────┬────────┘
         │
         ▼  LLM reads & synthesizes
┌─────────────────┐
│      Wiki       │  ← Structured markdown files
│   (wiki/)       │     Concepts, methods, connections
└────────┬────────┘
         │
         ▼  LLM answers & enhances
┌─────────────────┐
│    Queries &    │  ← Your questions add to the wiki
│    Outputs      │     Knowledge compounds over time
└─────────────────┘
```

### The Key Insight

> **You rarely ever write or edit the wiki manually. It's the domain of the LLM.**
>
> — Andrej Karpathy

When you add a new source:
1. LLM reads the whole thing
2. Discusses key takeaways with you
3. Creates wiki pages — concepts, methods, results
4. Links to existing knowledge
5. Flags contradictions with old information
6. Updates the synthesis

**Knowledge is compiled once, not re-derived every query.**

---

## RAG vs LLM Wiki

| Aspect | RAG | LLM Wiki |
|--------|-----|----------|
| **Storage** | Chunks in vectors | Structured wiki pages |
| **Query** | Search → Retrieve → Generate | Read wiki → Synthesize |
| **Knowledge** | Rediscovered every time | Compiled once, updated incrementally |
| **Connections** | None (just similarity) | Explicit cross-references |
| **Contradictions** | Ignored | Flagged automatically |
| **Maintenance** | None | LLM keeps it updated |
| **Output** | Chat responses (disappear) | Permanent wiki (grows) |

---

## Example: This Repo

I tested this pattern on the **"Attention Is All You Need"** paper (the foundation of modern AI).

**Result: 21 interlinked pages built automatically**

### Structure

```
wiki/
├── overview.md                     # Paper summary
├── index.md                        # Master catalog
├── log.md                          # Operation history
├── concepts/
│   ├── self-attention.md
│   ├── multi-head-attention.md
│   ├── positional-encoding.md
│   ├── masked-self-attention.md
│   ├── residual-connections.md
│   ├── layer-normalization.md
│   ├── a2a-protocol.md
│   ├── sap-ai-core.md
│   └── mcp-integration.md
├── methods/
│   ├── transformer-architecture.md
│   ├── scaled-dot-product-attention.md
│   ├── feed-forward-network.md
│   ├── app-fnd-toolkit.md
│   └── agent-debugging.md
├── experiments/
│   ├── training-details.md
│   ├── machine-translation-results.md
│   └── parsing-results.md
└── connections/
    ├── self-attention-vs-rnns.md
    ├── attention-interpretability.md
    └── why-attention-is-all-you-need.md
```

### What You Get

- **Every concept explained** with intuition and math
- **Cross-references** between related ideas
- **Section citations** back to the source paper
- **Connections** that aren't obvious from linear reading

---

## Getting Started

### Prerequisites

- Any LLM (Claude, GPT, etc.)
- [Obsidian](https://obsidian.md/) (free markdown viewer)
- 30 minutes to set up

### Setup

1. **Clone this repo**
   ```bash
   git clone https://github.com/ugundhar/llm-wiki.git
   cd llm-wiki
   ```

2. **Open `wiki/` in Obsidian**
   - File → Open Vault → Select the `wiki/` folder
   - Enable Graph View to see connections

3. **Add your own sources**
   - Drop PDFs, markdown files into `raw/`
   - Ask your LLM to ingest them

### Recommended Obsidian Plugins

- **Graph View** (built-in) — Visualize connections
- **Obsidian Web Clipper** — Save web articles as markdown
- **Marp** — Render slide decks from markdown
- **Dataview** — Query wiki metadata

---

## Workflows

### Ingest a New Source

```
You: "I added a new paper to raw/. Please ingest it."

LLM:
1. Reads the source
2. Discusses key takeaways with you
3. Creates/updates wiki pages
4. Updates index.md
5. Appends to log.md
```

### Ask Questions

```
You: "How does multi-head attention compare to single-head?"

LLM:
1. Reads index to find relevant pages
2. Reads those pages
3. Synthesizes answer with citations
4. Optionally saves answer as new wiki page
```

### Health Check

```
You: "Lint the wiki"

LLM:
1. Finds inconsistencies
2. Identifies missing cross-references
3. Suggests new pages to create
4. Flags outdated information
```

---

## Who Is This For?

✅ **Developers** learning new technologies
✅ **Researchers** reading papers
✅ **Students** studying complex topics
✅ **Engineers** onboarding to new domains
✅ Anyone tired of forgetting what they read

---

## Use Cases

| Use Case | Example |
|----------|---------|
| **Research** | Deep-dive on a topic over weeks, papers build on each other |
| **Reading a book** | Chapter summaries, character pages, theme connections |
| **Course notes** | Lecture summaries linked to assignments and readings |
| **Business** | Internal wiki from Slack threads, meeting notes, docs |
| **Competitive analysis** | Track competitors, products, market trends |
| **Personal** | Goals, health, self-improvement tracking |

---

## The Vision

As Karpathy noted:

> *"I think there is room here for an incredible new product instead of a hacky collection of scripts."*

This repo is a starting point. The pattern is simple:

1. **Raw data** from sources
2. **Compiled by LLM** into structured wiki
3. **Operated on** for Q&A and enhancement
4. **Viewable** in Obsidian (or any markdown tool)

The LLM does the tedious work — summarizing, cross-referencing, maintaining consistency. You do the thinking.

---

## Credits

- **Andrej Karpathy** — Original concept and inspiration
- **Anthropic Claude** — LLM used to build this wiki
- **Obsidian** — Markdown IDE for viewing

---

## License

MIT — Use freely, build on it, make it better.

---

**Stop searching. Start knowing.**
