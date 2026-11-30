# RAG

Tap a topic to open it.

<details>
<summary><b>Types of RAG: Vector, Advanced, Graph, Agentic, Vectorless and more</b></summary>

> **In short:** RAG = **retrieve** relevant information → **add** it to the prompt → let the LLM **generate** an answer from it. The types differ mainly in **how they find the information**:
> - **Vector RAG:** embed chunks, find the most similar ones. The standard starting point.
> - **Advanced RAG:** Vector RAG plus improvements (query rewriting, hybrid search, reranking).
> - **Graph RAG:** builds a knowledge graph of entities and relationships, for connected and big-picture questions.
> - **Agentic RAG:** an agent decides what to search, where, and whether to search again.
> - **Vectorless RAG:** no embeddings. Finds information by reasoning over a document's structure, keyword search or SQL.
> - **Others:** Corrective RAG, Self-RAG, Adaptive RAG, Multimodal RAG, and CAG (an alternative to RAG).

---

## What is RAG (the general idea)?

LLMs only know what they were trained on. They don't know your company documents, and their knowledge stops at a cutoff date. RAG fixes this **without retraining** the model:

1. **Retrieve:** find the pieces of information relevant to the question.
2. **Augment:** put them into the prompt as context.
3. **Generate:** the LLM answers using that context.

**Simple example:** "What is our leave policy for new joiners?" → find the HR policy section → add it to the prompt → the LLM answers from it, and can cite it.

**Why RAG instead of fine-tuning?** Knowledge stays up to date (just re-index the documents), answers can cite sources, and it's much cheaper. Fine-tuning is better for teaching a **style or format**, not facts.

"RAG" is the general pattern. Every type below is a different way of doing the **retrieve** step (and sometimes deciding *when* to retrieve).

---

## 1. Vector RAG (Naive / Basic RAG)

The most common version, and what most people mean by "RAG".

**How it works:**
- **Indexing (offline):** split documents into chunks → turn each chunk into an embedding → store them in a vector database.
- **Query (online):** embed the question → find the top-k most similar chunks (cosine similarity) → put them in the prompt → generate.

**Simple example:** a help-center bot. "How do I reset my password?" matches the chunk "To reset your password, go to Settings → Security…", even though the words aren't identical.

**Pros:** simple, fast, understands meaning (synonyms and rewording), lots of tools (FAISS, pgvector, Pinecone, Qdrant, Chroma).

**Cons:**
- **Similar ≠ relevant:** it finds text that *sounds* like the question, which isn't always the text that *answers* it.
- **Misses exact terms:** product codes, IDs and names ("E-404") are often missed by embeddings.
- **Chunking breaks context:** an answer split across chunks, or a table cut in half, gets lost.
- **Can't answer big-picture questions:** "What are the main themes across all 500 reports?" needs everything, not the top 5 chunks.
- **Can't connect facts across documents** (multi-hop questions).

**Use it when:** questions are answered by one or a few passages. Start here.

---

## 2. Advanced RAG

Vector RAG plus fixes at each stage. Not a different architecture, just the same pipeline done better.

**Before retrieval (improve the query):**
- **Query rewriting:** turn "and for premium?" into a full question using the chat history.
- **Multi-query:** generate 3–5 versions of the question, search with all of them, and merge the results.
- **HyDE (Hypothetical Document Embeddings):** the LLM writes a fake answer first, and you search with *its* embedding. Answers look more like documents than questions do.

**During retrieval:**
- **Hybrid search:** vector search + BM25 keyword search, merged with Reciprocal Rank Fusion. Catches both meaning and exact terms.
- **Metadata filtering:** for example only search documents from 2026, or only the "billing" category.

**After retrieval:**
- **Reranking:** retrieve the top 50, then a cross-encoder reranker keeps the best 5.
- **Context compression:** trim retrieved chunks down to only the useful sentences.

**Better chunking:** split by headings or meaning (semantic chunking), add overlap, and keep the parent section or document title with each chunk.

**Use it when:** basic Vector RAG gives wrong or incomplete answers. This is what most production RAG systems actually are.

---

## 3. Graph RAG

**How it works:**
- **Indexing:** an LLM reads the documents and extracts **entities** (people, companies, products) and their **relationships**, and builds a **knowledge graph**:
  `Company A → acquired → Company B`, `Company B → makes → Product X`
- **Communities:** related entities are grouped into clusters (communities), and the LLM writes a **summary for each cluster**. (This is the approach in Microsoft's GraphRAG.)
- **Querying:**
  - **Local search (specific questions):** start from the entities in the question and follow their connections.
  - **Global search (big-picture questions):** use the community summaries to answer questions about the whole dataset.

**Simple example:**
- **Multi-hop question:** "Which products are affected if Supplier X stops shipping?" → follow `Supplier X → supplies → Part Y → used in → Products A, B`. Vector RAG would struggle, because no single chunk says this.
- **Global question:** "What are the main risks mentioned across all 1,000 audit reports?" → answered from the community summaries.

**Pros:** handles **multi-hop** reasoning and **whole-dataset** questions. Relationships are explicit and explainable.

**Cons:**
- **Expensive and slow to build:** many LLM calls to extract entities and write summaries.
- **Hard to keep updated** when documents change often.
- **Extraction mistakes** (wrong or missing entities) carry into the answers.
- Overkill for simple lookup questions.

**Tools:** Microsoft GraphRAG, LightRAG (a lighter, cheaper variant), Neo4j for storing the graph.

**Use it when:** the data is full of connected entities (finance, legal, supply chain, research, investigations) or users ask questions about the whole collection.

---

## 4. Agentic RAG

**How it works:** retrieval is done by an **agent** (an LLM with tools and a loop) instead of a fixed pipeline. The agent decides:
- **whether** to retrieve at all (no need for "hi" or "what's 2 + 2"),
- **where** to look (vector DB, SQL database, web search, an API),
- **what** to search for (it can break a question into sub-questions),
- **whether the results are good enough**, or it should search again with a better query.

**Simple example:** "Compare our Q3 sales with our main competitor's Q3 sales."
1. The agent splits it into two parts.
2. Our Q3 sales → **SQL tool** on the sales database.
3. Competitor's Q3 sales → **web search tool**.
4. It checks that both numbers were found, then writes the comparison.

**Pros:** handles complex, multi-step and multi-source questions. It can fix its own bad searches.

**Cons:**
- **Slower and more expensive:** several LLM calls per question.
- **Less predictable:** harder to test and debug.
- **Can loop:** needs a limit on steps or tool calls.

**Use it when:** questions need multiple sources, multiple steps, or deciding which tool to use. For simple Q&A, a fixed pipeline is cheaper and more reliable.

---

## 5. Vectorless RAG

RAG **without embeddings or a vector database**. Information is found in other ways. There are three main kinds.

### a) Reasoning-based (tree index), e.g. PageIndex

- **Indexing:** turn each long document into a **tree**, like a detailed table of contents: sections → subsections, each with a short summary and page references. **No chunking, no embeddings.**
- **Retrieval:** the LLM reads the tree and **reasons its way** to the right section, the way a person uses a table of contents. It then reads that full section and answers.
- **Simple example:** "What was the impairment charge in the annual report?" → the LLM goes to the tree's *Financial Statements → Notes → Impairment* section instead of searching for similar-sounding chunks.
- **Pros:** retrieves by **relevance, not similarity**. Keeps whole sections intact. Easy to trace (page and section references). Uses conversation context while searching.
- **Cons:** an LLM call at every step of the search, so **slower and more expensive**. Best for a few long, well-structured documents. Doesn't scale well to millions of small documents.

### b) Keyword-only

- Plain **BM25 / full-text search** (Elasticsearch, OpenSearch, Postgres full-text) with no embeddings.
- Works well when users search with exact terms: codes, error messages, legal clause numbers, product names.

### c) Structured data (SQL / text-to-SQL)

- The LLM writes an **SQL query** over a database instead of searching text.
- Best for numbers and aggregation: "Total sales in the South region last quarter?"

**Use Vectorless RAG when:** documents are long and well structured (reports, contracts, manuals) and accuracy matters more than speed, or the data is structured, or users search with exact terms.

---

## 6. Corrective RAG (CRAG)

**How it works:** add a **checker** after retrieval.
1. Retrieve chunks as usual.
2. A grader (a small model or an LLM) rates whether the chunks are actually relevant.
3. **Relevant** → use them. **Not relevant or unsure** → rewrite the query, search again, or fall back to **web search**.

**Simple example:** the internal docs don't cover a brand-new regulation, so the grader marks the results as irrelevant and the system searches the web instead of letting the LLM make something up.

**Use it when:** the knowledge base may be incomplete and wrong answers are costly.

---

## 7. Self-RAG

**How it works:** the model **critiques itself**. It decides whether it needs to retrieve, checks whether the retrieved passages are relevant, and checks whether its own answer is supported by them, then picks the best answer. In the original research the model is **trained** to output special "reflection" tokens for these decisions. Today the same idea is often done with prompts and agent loops.

**Simple example:** "Who won the 2026 election?" → it decides it needs to retrieve. "What is 2 + 2?" → no retrieval. After answering, it checks "Is every claim supported by the sources?"

**Use it when:** you want fewer hallucinations and fewer unnecessary retrievals.

---

## 8. Adaptive RAG

**How it works:** a **router** (see [LLM routing strategies](../AI%20System%20Design/README.md) in AI System Design) first judges how hard the question is, then picks the right path:
- **Simple or general knowledge** → answer directly, no retrieval.
- **Normal** → single-step RAG.
- **Complex** → multi-step or agentic RAG.

**Simple example:** "Hi" → direct reply. "What's the refund window?" → one retrieval. "Compare refund policies across all 5 regions and flag differences" → multi-step retrieval.

**Use it when:** questions vary a lot in difficulty and you want to keep cost and latency low for easy ones.

---

## 9. Multimodal RAG

**How it works:** retrieves **images, tables, charts, diagrams, audio or video** as well as text.
- **Option 1:** convert everything to text first (OCR, image captions, table → Markdown), then do normal RAG.
- **Option 2:** use **multimodal embeddings** (for example CLIP for images, or ColPali, which embeds whole page images) so pages are searched directly as images, without OCR.
- A **vision LLM** then reads the retrieved images and answers.

**Simple example:** "What does the wiring diagram show for the main circuit?" → retrieves the diagram image from the manual, and the vision model explains it.

**Use it when:** important information lives in charts, scanned pages, diagrams or slides.

---

## 10. CAG (Cache-Augmented Generation): the "no retrieval" alternative

**How it works:** if all the knowledge fits in the model's **context window**, skip retrieval completely. Load all the documents into the prompt once, use **prompt caching** so that big prefix is processed only once, and ask questions against it.

**Simple example:** a 50-page product manual (about 30,000 tokens) is loaded once and cached, and every question is answered with the whole manual in context.

**Pros:** no chunking, no vector DB, no retrieval mistakes. The model sees everything.

**Cons:** only works for **small, fairly static** knowledge. Every request still pays for the long context (lower with caching). Very long contexts can make models miss details in the middle.

**Use it when:** the knowledge base is small and doesn't change often.

---

## All types at a glance

| Type | How it finds information | Best for | Main downside |
|---|---|---|---|
| Vector RAG | Embedding similarity | Simple Q&A over documents | Similar ≠ relevant, misses exact terms |
| Advanced RAG | Rewriting + hybrid search + reranking | Most production systems | More parts to tune |
| Graph RAG | Knowledge graph + community summaries | Multi-hop and whole-dataset questions | Expensive to build and update |
| Agentic RAG | An agent picks tools and searches repeatedly | Multi-step, multi-source questions | Slower, costlier, less predictable |
| Vectorless (tree) | LLM reasons over a table-of-contents tree | Long, structured documents | Slow, many LLM calls |
| Vectorless (keyword / SQL) | BM25 or SQL queries | Exact terms, numbers | No understanding of meaning (keyword) |
| Corrective RAG | Grades results, falls back to web search | Incomplete knowledge bases | Extra grading step |
| Self-RAG | Model decides and critiques its own retrieval | Fewer hallucinations | More complex to build |
| Adaptive RAG | Router picks a path by difficulty | Mixed easy and hard questions | Router can misjudge |
| Multimodal RAG | Text + image / page embeddings | Charts, scans, diagrams | Heavier models, harder evaluation |
| CAG | No retrieval: everything in context | Small, static knowledge | Doesn't scale |

---

## How to choose (simple path)

1. **Knowledge is small and static?** → try **CAG** first.
2. **Otherwise start with Vector RAG**, then move to **Advanced RAG** (hybrid search + reranker) when quality isn't good enough.
3. **Questions about connections or the whole dataset?** → add **Graph RAG**.
4. **Long, structured documents where accuracy matters most?** → consider **Vectorless (tree-based)** RAG.
5. **Numbers and aggregations?** → **text-to-SQL**.
6. **Multi-step, multi-source questions?** → **Agentic RAG**, with Corrective, Self or Adaptive ideas added as needed.

**Golden rule:** start simple, measure with an evaluation set (precision@k, recall@k, faithfulness: see [Evaluation Metrics](../General%20Notes/README.md)), and add complexity only when the numbers show you need it.

---

## Interview Q

**Q:** What types of RAG do you know, and when would you use each?

**A (60 sec):** "RAG means retrieving relevant information, adding it to the prompt, and letting the LLM answer from it. The basic version is Vector RAG: chunk documents, embed them, and retrieve the most similar chunks. It's simple, but similarity isn't always relevance and it misses exact terms. So most production systems use Advanced RAG: query rewriting, hybrid search with BM25, and a reranker. Graph RAG builds a knowledge graph of entities and relationships, which helps with multi-hop questions and questions about the whole dataset, but it's expensive to build. Agentic RAG lets an agent decide whether, where and what to search, and retry if results are poor. It's good for multi-source questions but slower. Vectorless RAG skips embeddings: for example, an LLM reasoning over a document's table-of-contents tree, or plain keyword search or SQL. There are also self-checking variants like Corrective RAG and Self-RAG, Adaptive RAG that routes by difficulty, Multimodal RAG for images and tables, and CAG, which skips retrieval when everything fits in context. I'd start simple and add complexity only when evals show the need."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>What are the three steps of RAG?</b></summary>

Retrieve relevant information → augment the prompt with it → generate the answer.
</details>

<details>
<summary><b>What are the main weaknesses of basic Vector RAG?</b></summary>

Similar isn't always relevant, it misses exact terms like codes and IDs, chunking can break context, and it can't answer multi-hop or whole-dataset questions well.
</details>

<details>
<summary><b>What does Advanced RAG add?</b></summary>

Query rewriting (multi-query, HyDE), hybrid search (vector + BM25), metadata filters, reranking and context compression.
</details>

<details>
<summary><b>When is Graph RAG worth it?</b></summary>

For multi-hop questions about connected entities, or big-picture questions across the whole dataset. It's expensive to build and update.
</details>

<details>
<summary><b>What makes RAG "agentic"?</b></summary>

An agent decides whether to retrieve, which source or tool to use, what to search for, and whether to search again, instead of following a fixed pipeline.
</details>

<details>
<summary><b>How does tree-based Vectorless RAG (like PageIndex) find information?</b></summary>

It builds a table-of-contents style tree of each document, and an LLM reasons through the tree to the relevant section. No chunking, no embeddings.
</details>

<details>
<summary><b>Corrective RAG vs Self-RAG?</b></summary>

Corrective RAG grades the retrieved documents and falls back (for example to web search) when they're poor. Self-RAG has the model decide whether to retrieve and critique its own answer.
</details>

<details>
<summary><b>When can you skip retrieval entirely (CAG)?</b></summary>

When the whole knowledge base is small and static enough to fit in the context window. Load it once and use prompt caching.
</details>

</details>
