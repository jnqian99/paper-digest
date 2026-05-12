---
name: universal-literature-search
description: Search and filter high-level academic and research papers across technology, AI, economics, finance, and science. Use when asked to find latest research, high-impact papers, or structured literature reviews from top sources like arXiv, NBER, and SSRN.
---

# Universal Literature Search

## Overview
This skill provides a platform-agnostic, multi-domain workflow for identifying, filtering, and summarizing high-level academic and research literature. It covers AI, Computer Science, Biomedicine, Economics, Finance, and Investment research.

## Workflow

### 1. Define Search Parameters
Determine the specific topic, date range, and target domains. Refer to `references/academic_sources.md` for domain-specific sites.

### 2. Execute Targeted Search
Use `google_web_search` with site filters and advanced operators to find papers.
- **Example:** `site:arxiv.org "reinforcement learning from human feedback" after:2024-01-01`
- **Example:** `site:nber.org "market volatility" 2025`

### 3. Analyze and Filter
Evaluate results based on:
- **Publication Date:** Prioritize "latest" as requested.
- **Academic Influence:** Look for top conferences (NeurIPS, ICML), high-impact journals (Nature, Science), or highly cited authors.
- **Relevance:** Match core themes to the user's query.

### 4. Structure the Output
Provide results in the following format for each paper. You MUST save this search report as a `.md` file to the `./outputs` folder with an appropriate file name (e.g., `./outputs/llm-reasoning-literature-search.md`):
- **Title:** [Paper Title]
- **Source:** [Journal/Conference/Repository]
- **Date:** [Publication Date]
- **Core Theme:** [1-2 sentence summary of the paper's main contribution]
- **Official Link:** [Direct link to paper or abstract page]

## Examples

### AI Research Search
"Find the latest papers on LLM reasoning from late 2024 to 2025."
1. Search `site:arxiv.org "LLM reasoning" after:2024-10-01`.
2. Filter for major lab papers (DeepMind, OpenAI, Meta) or high citation counts.
3. Output the structured list.

### Finance/Investment Search
"What are the top research papers on AI-driven asset allocation in 2025?"
1. Search `site:ssrn.com "asset allocation" AI 2025`.
2. Check for papers from major financial institutions or top quantitative journals.
3. Output the structured list.

## Advanced Search Tips
See `references/academic_sources.md` for a comprehensive list of high-level sources and advanced search syntax.
