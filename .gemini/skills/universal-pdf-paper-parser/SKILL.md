---
name: universal-pdf-paper-parser
description: Parse and summarize academic, financial, and technical research papers. Use when you need to extract structured insights (abstract, innovation, methodology, findings) from PDF/text versions of papers and translate complex jargon into plain language for learning or investment analysis.
---

# Universal PDF Paper Parser

## Overview
This skill provides a standardized workflow for decomposing complex research papers (PDF, Text, or LaTeX) into structured, actionable insights. It is domain-agnostic and applies to AI/CS, Finance, Economics, and Biomedicine.

## Workflow

### 1. Initial Assessment
Scan the document to identify the structure (e.g., IMRaD: Introduction, Methods, Results, and Discussion). Use `read_file` with `start_line` and `end_line` for targeted extraction of these sections.

### 2. Structured Extraction
Extract the following specific components:
- **Abstract:** The concise summary provided by the authors.
- **Core Innovation:** What is the "new" idea or unique value proposition?
- **Key Methodology:** The specific techniques, models, or datasets used.
- **Main Findings:** The primary results or empirical evidence.
- **Conclusion:** The authors' final interpretation and future outlook.
- **Practical Application:** How can this be used in the real world (e.g., industry adoption, investment thesis)?

### 3. Translation & Plain Language
Rewrite the extracted content into a **"Learning & Investment"** summary:
- **Tone:** Professional yet accessible.
- **Goal:** Eliminate dense academic jargon without losing technical accuracy.
- **Analogy:** Use high-signal analogies for complex mechanisms.

## Output Format
Use the following Markdown structure for the report. You MUST save this report as a `.md` file to the `./outputs` folder with an appropriate file name based on the paper title (e.g., `./outputs/alphafold-3-summary.md`):

# [Paper Title]
**[Authors/Institution/Date]**

### Summary
[1-paragraph summary in plain language]

### Core Technical Insight
- **The Innovation:** [Description]
- **The Method:** [Description]

### Empirical Results
- [Key Finding 1]
- [Key Finding 2]

### Strategic Value
- **Learning:** [What a student or researcher should learn]
- **Investment/Practical:** [Market impact or industry use case]

---

## Technical Tips
- **Large PDFs:** If reading a raw PDF via `web_fetch` or `read_file`, focus on the first 2 pages for the abstract/introduction and the last 2 pages for conclusions.
- **References:** Always cite specific sections or page numbers if available.
