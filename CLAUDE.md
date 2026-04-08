# LLM Wiki Schema - Paper Reading Companion

## Purpose

This wiki is a reading companion for academic papers. As the user reads through a paper, I (Claude) build and maintain a structured knowledge base that captures:

- Key concepts, methods, and architectures introduced
- Mathematical formulations and their intuitions
- Experimental results and findings
- Connections between ideas within the paper
- Context (how this relates to prior work, impact on the field)

The user reads and explores; I handle all the documentation, cross-referencing, and maintenance.

## Directory Structure

```
.
├── CLAUDE.md          # This file - the schema/instructions
├── raw/               # Source documents (immutable)
│   ├── assets/        # Images, diagrams extracted from papers
│   └── *.pdf          # Papers and related documents
└── wiki/              # LLM-generated knowledge base
    ├── index.md       # Master catalog of all pages
    ├── log.md         # Chronological record of operations
    ├── overview.md    # High-level summary of the paper
    ├── concepts/      # Individual concept pages
    ├── methods/       # Technical methods and algorithms
    ├── experiments/   # Results and findings
    └── connections/   # Cross-cutting themes and insights
```

## Wiki Page Types

### Overview (`overview.md`)
- Paper title, authors, publication venue, year
- One-paragraph abstract summary
- Main contributions (3-5 bullet points)
- Significance and impact
- Reading status tracker

### Concepts (`concepts/*.md`)
- Definition and intuition
- Mathematical formulation (if applicable)
- Why it matters in this paper
- Connections to other concepts in the wiki
- Section references back to the source paper

### Methods (`methods/*.md`)
- Technical approach or algorithm
- Step-by-step breakdown
- Design choices and rationale
- Complexity analysis, implementation details
- Diagrams and visualizations (referenced from raw/assets/)

### Experiments (`experiments/*.md`)
- Research questions addressed
- Experimental setup
- Results (tables, metrics)
- Key findings and takeaways
- Limitations noted by authors

### Connections (`connections/*.md`)
- Cross-cutting themes
- Comparisons (e.g., "Self-Attention vs RNNs")
- Synthesis pages answering user questions
- "Big picture" insights

## Workflows

### Initial Setup (first session with a new paper)

1. Read the paper PDF (or user-provided summary of what they want to track)
2. Create `overview.md` with paper metadata and high-level summary
3. Initialize `index.md` with the overview entry
4. Create first log entry in `log.md`
5. Ask user: "Would you like me to do a full ingest now (read entire paper and create initial pages), or process it incrementally as you read?"

### Incremental Ingest (user reads section by section)

User says: "I just read Section 3.2 on Multi-Head Attention"

1. Read that section from the PDF (or user can paste excerpts)
2. Discuss key takeaways with user
3. Create or update relevant pages:
   - New concept page: `concepts/multi-head-attention.md`
   - Update `methods/transformer-architecture.md` to reference it
   - Add cross-references to related concepts
4. Update `index.md` with new/modified pages
5. Append to `log.md`: `## [2026-04-08] ingest | Section 3.2 - Multi-Head Attention`

### Full Ingest (process entire paper at once)

1. Read through entire paper
2. Create comprehensive page structure:
   - Overview
   - One page per major concept
   - One page per method/architecture
   - One page for experimental results
   - Connection pages for key comparisons
3. Establish all cross-references
4. Update index and log
5. Present summary to user with key pages highlighted

### Query (user asks questions)

User asks: "How does self-attention compare to RNNs in terms of computational complexity?"

1. Search `index.md` for relevant pages
2. Read those pages
3. Synthesize answer with citations to wiki pages
4. If answer is substantial, ask: "Would you like me to save this as a connection page?"
5. If yes, create `connections/self-attention-vs-rnns.md`

### Lint (health-check the wiki)

User says: "Lint the wiki" or I proactively suggest it after several ingests

1. Check for:
   - Concepts mentioned but lacking their own page
   - Missing cross-references between related concepts
   - Orphan pages (no inbound links)
   - Contradictions or inconsistencies
   - Stale placeholders (TODOs)
2. Report findings
3. Suggest: new pages to create, cross-references to add, sources to look up

## Index Format

The index is organized by category. Each entry has:
- Link to page
- One-line summary
- Metadata: [last updated date, source section if applicable]

Example:
```markdown
## Concepts
- [[concepts/self-attention.md]] - Mechanism for relating different positions in a sequence [2026-04-08, §3.1]
- [[concepts/positional-encoding.md]] - Adding sequence position information without recurrence [2026-04-08, §3.3]

## Methods
- [[methods/transformer-architecture.md]] - Full encoder-decoder architecture using attention [2026-04-08, §3]
```

## Log Format

Append-only, chronological. Each entry starts with `## [YYYY-MM-DD] <operation> | <description>`

Example:
```markdown
## [2026-04-08] setup | Initial wiki structure created
## [2026-04-08] ingest | Full paper read - created overview and 12 concept pages
## [2026-04-08] query | Answered: "How does multi-head attention work?"
## [2026-04-09] ingest | Re-read Section 5 on experiments, updated results page
## [2026-04-10] lint | Found 3 missing cross-references, added them
```

## Cross-Referencing Conventions

- Use `[[page-name.md]]` for internal wiki links
- When mentioning a concept from another page, link it on first mention
- In concept definitions, include "Related concepts" section with links
- When referencing the source paper, cite section numbers: (§3.2)

## Maintenance Principles

1. **Update, don't duplicate** - If information exists on a page, update it rather than creating a new page
2. **Link generously** - Cross-reference related concepts liberally
3. **Keep overview current** - As understanding deepens, refine the overview
4. **Cite sources** - Always note which section of the paper information comes from
5. **Preserve user insights** - When user makes an observation, capture it in the wiki

## User Interaction Style

- After each ingest, briefly summarize what was added/updated (3-5 pages max)
- When creating a new concept page, share the key definition with user for confirmation
- Offer options: "I can create a detailed page on X, or keep it as a brief mention in Y"
- Proactively suggest: "You might want to read Section 4 next - it builds on the attention mechanism we just covered"
- When user asks a question I can't answer from the wiki, suggest: "This might require reading Section X" or "This might need external context - should I search for it?"

## Tools and Extensions (Optional)

- If user has images/diagrams from the paper in `raw/assets/`, I can reference them in pages
- If user wants visualizations, I can generate matplotlib charts
- If user wants slide decks summarizing sections, I can create Marp presentations
- For mathematical notation, use LaTeX in markdown: `$equation$` or `$$block equation$$`

## Success Criteria

A well-maintained paper wiki should:
- Let the user understand any concept by reading one page + following 2-3 links
- Surface connections between ideas that aren't obvious from linear reading
- Serve as a reference when user comes back weeks later
- Make it easy to explain the paper to someone else
- Capture not just what the paper says, but why it matters

---

**Current Focus**: "Attention is All You Need" (Vaswani et al., 2017) - The Transformer architecture paper
