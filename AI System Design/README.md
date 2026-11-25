# AI System Design

Designs for AI and LLM systems: agents, RAG, LLM gateways, serving models at scale, and evaluation pipelines. One design per file.

## What goes here

- One Markdown file per design, for example `LLM Gateway.md`, `RAG over 1M documents.md`, `Leasing AI agent.md`.
- Diagrams as Mermaid code blocks inside the note, so they render on GitHub and in Obsidian.
- Hand-drawn or exported diagrams (`.png` or `.svg`) in an `images/` subfolder, linked from the note.

## Note template

```markdown
---
tags: [system-design, ai, high]
---
# <Design name>

> [!NOTE]
> 2-line summary: what the system does and the one key design choice.

## 1. Clarify requirements
- What it must do
- Scale, latency, cost assumptions

## 2. Quick numbers
- Requests per second, tokens, storage, GPUs

## 3. High-level design
(Mermaid diagram + walk one request through it)

## 4. APIs and data model

## 5. Deep dive
- The 1–2 hardest parts

## 6. Scale, reliability, evaluation

## Trade-offs

## Interview Q
**Q:** Design <system>.
**A (2 min):** ...

## Links
Related notes · Sources
```

## Diagram example

```mermaid
flowchart LR
    App[Client app] --> GW[LLM gateway]
    GW --> Cache[(Cache)]
    GW --> LLM[LLM provider]
```
