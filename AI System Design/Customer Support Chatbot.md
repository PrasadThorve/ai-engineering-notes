---
tags: [system-design, ai, rag, high]
---
# Customer Support Chatbot (Worked Example)

> [!NOTE]
> A RAG chatbot that answers customer questions from the company's help center, and hands over to a human when it isn't confident.
> Key choices: hybrid search + reranker, a small fast model with routing to a bigger one, evals before every change, and a canary rollout.

**Problem statement:** design an AI system for the customer support chatbot of a SaaS company.

This example follows the 8 steps from [How to Solve Any AI System Design Problem](README.md).

---

## Step 1: Requirements

Clarifying questions to ask, with the interviewer's answers:

| Question | Answer |
|---|---|
| What will users ask? | Mostly product usage, billing and account questions |
| Multiple languages? | No, English only for now |
| Scale? | 100,000 users, 50,000 chats per day, about 5 messages per chat |
| Latency? | First token in under 1 second |
| Budget? | $5,000 per month |
| Do we have company documentation? | Yes, a help center with about 500 articles |
| Only answer, or also take actions (like cancelling a subscription)? | Only answer questions for now. No actions |
| What if the bot doesn't know? | Escalate to a human support agent |
| Do we have past chats between users and human agents? | Yes, 1 year of them |

**Quick numbers (worth saying out loud):**
- 50,000 chats × 5 messages = **250,000 messages a day**, about **3 messages per second** on average. Peaks will be several times higher.
- About 7.5 million messages a month on a $5,000 budget = **less than $0.001 per message**. That is very tight, so we need a small, cheap model plus caching.
- 500 articles ≈ 200,000 words ≈ roughly 270,000 tokens. Split into 500-token chunks, that's only **about 550 chunks**: a small index.

---

## Step 2: AI Objective

**Objective:** give a grounded answer to the user's question using the company's help center, or escalate to a human agent when the bot isn't confident.

- **Input:** the user's question + the conversation history.
- **Output:** a grounded answer based on the help center, **or** an "escalate to human" signal.
- **Pattern:** this is question answering over private data, so the right pattern is **RAG**. No agent is needed, because the bot doesn't take actions.

---

## Step 3: Data Preparation

**Data we use:**
- **Help center articles** (500 articles, about 200,000 words): the main source of truth. Chunked and indexed in the vector database.
- **Past chat conversations** (1 year of human support chats): used to find the most common questions and to build test cases.
- **User and account data** (from the main database): used to personalise answers, like "Your current plan is Pro".
- **Evaluation set:** **200 hand-picked questions with expected answers**, used to test the system after every change.

**Data cleaning:**
- Remove old and outdated articles.
- Strip HTML, ads and navigation menus from articles.
- Make formatting and headings consistent.
- Remove personal information (PII) from past conversations before using them.

---

## Step 4: Architecture Design

```mermaid
flowchart TD
    U[User] --> B[Backend API]
    B --> S["Hybrid search: pgvector + BM25"]
    S -->|top 50 chunks| R[Reranker]
    R -->|top 5 chunks| L["LLM: system prompt + chunks + question"]
    L -->|answer streamed over SSE| U
    L -.->|not confident| H[Human support agent]
```

**How one request flows:** the user asks a question → the backend embeds the question → hybrid search returns the **top 50** chunks → the reranker keeps the **best 5** → the LLM gets the system prompt + those 5 chunks + the question → the answer streams back to the user. If the bot can't answer, the chat is escalated to a human.

**Components and why each one is there:**
- **Chunker:** recursive chunking, **500 tokens per chunk with 50 tokens of overlap**, so ideas aren't cut in half at chunk edges.
- **Embedding model:** a small, fast one. The index is small, so we don't need the biggest model.
- **Vector database:** **PostgreSQL with pgvector**. With only about 550 chunks, a separate vector database would add cost and complexity for no benefit.
- **Hybrid search:** vector search + **BM25 keyword search**, so exact terms like feature names and plan names are found.
- **Reranker:** a cross-encoder (for example Cohere Rerank or a BGE reranker) picks the best 5 out of 50.
- **LLM with model routing:** a small, cheap model handles most questions. Hard questions go to a bigger model.
- **Caching:**
  - **Prompt cache** for the system prompt, which is the same in every request.
  - **Semantic cache** for questions that are asked again and again.
- **Streaming:** SSE, so the first words appear in under a second.
- **Storage:** PostgreSQL for users, conversations and feedback, and pgvector for the embeddings, all in one database.
- **Async jobs:** none needed. Everything is real-time.

---

## Step 5: Model Selection and Prompting

**Model choices:**
- **Main chat model:** a small, fast, cheap model (for example Claude Haiku). Good enough for about 90% of questions.
- **Fallback for hard questions:** a bigger model (for example Claude Sonnet). Used when the small model says it doesn't know. If the bigger model also can't answer, escalate to a human.
- **Embedding model:** a small, cheap one.
- **Reranker:** a hosted reranker like Cohere Rerank.

Model names and versions change often. In an interview, explain the choice as "small and fast vs large and capable" and name the current versions.

**System prompt (example):**

```text
You are the customer support assistant for [Company].
Answer the user's question using only the context below.
If the context does not contain the answer, say "I don't know"
and suggest contacting human support.
Never make up facts.

Context:
{chunks}

Question:
{user_question}
```

**Why the prompt is written this way:**
- **"Use only the context"** keeps answers grounded and reduces hallucinations.
- **"Say I don't know"** stops the model from inventing answers, and that reply is the signal to escalate.
- **The fixed part never changes**, so prompt caching can reuse it in every request, which cuts cost and latency.

---

## Step 6: Evaluation

Before going live, test the system on the **200-question evaluation set**.

**Techniques:**
- **LLM-as-a-judge:** a stronger model compares the bot's answer with the expected answer.
- **Faithfulness:** use RAGAS to check that each answer is supported by the retrieved chunks.
- **Refusal accuracy:** two checks.
  - Does the bot say "I don't know" when it actually should know? (Too many refusals.)
  - Does it answer when it should have refused? (Made-up answers.)
- **Retrieval quality:** are the top 5 chunks really the right ones for the question?
- **Human review:** a support agent reviews **50 random conversations every week**.

**When to run evals:** every time we change the prompt, the model, the chunking or the retrieval pipeline. Otherwise we can't tell whether a change is an improvement or a regression.

---

## Step 7: Deployment and Serving

- **Inference:** use the model provider's API. At this scale there's no need to run our own GPUs, and the provider handles scaling.
- **API gateway:** one endpoint for the chat, with rate limits per user: **50 messages per day** and **10,000 tokens per minute**.
- **Streaming:** SSE. The load balancer timeout is raised to **5 minutes** (the default is often 30 seconds), otherwise long streams get cut off.
- **Fallback:** if the main model is down, switch to a backup model automatically.
- **Guardrails:**
  - **Input:** block prompt injection and remove personal data.
  - **Output:** catch off-topic answers and personal data leaking out.
- **Privacy:** never write full prompts and answers to production logs. Remove personal data first.
- **Rollout:** release to **10% of users first** (canary), watch the metrics, and go to 100% only if quality holds.

---

## Step 8: Monitoring

**What we track:**
- **Latency:** time to first token (TTFT), total response time, tokens per second.
- **Cost:** tokens per user, cost per day, cost per feature.
- **Quality:** thumbs up/down from users, escalation rate, faithfulness scores on sampled conversations.
- **Errors:** API timeouts, empty answers, broken streams, retries.
- **Cache hit rate:** for both the prompt cache and the semantic cache.
- **Drift:** are users asking new kinds of questions? Are the help articles going out of date compared with the real product?
- **Retrieval health:** is hybrid search still returning relevant chunks? Is the reranker still improving results?

**Alerts:**

| Alert when | Why it matters |
|---|---|
| Daily cost goes above **$200** | $5,000 a month is about $167 a day, so this catches overspending early |
| Average latency goes above **3 seconds** | Users notice slow answers |
| Thumbs-up rate drops below **80%** | Users are unhappy with answers |
| Faithfulness drops below **90%** | The bot may be making things up |
| Escalation rate rises above a set level | The bot is suddenly refusing much more, so something broke (maybe retrieval) |

**When an alert fires:** investigate → fix → re-run the evals → deploy the fix.

---

## Key lesson

Don't over-engineer. Start with the simplest design that works and add complexity only when needed. Here, a separate vector database, agents and self-hosted GPUs were all unnecessary at this scale.

---

## Interview Q

**Q:** Design a customer support chatbot for a SaaS company.

**A (2 min):** "First I'd clarify the use cases, scale, latency, budget and what data we have. Say it's 50,000 chats a day, first token under a second, $5,000 a month, a 500-article help center, and answer-only with escalation to humans. That's question answering on private data, so I'd use RAG. I'd clean the articles, remove personal data from past chats, and build a 200-question eval set. Articles are chunked into 500-token pieces with overlap and stored in Postgres with pgvector, since the index is small. A question goes through hybrid search for the top 50 chunks, a reranker keeps the best 5, and a small, fast model answers only from those chunks, streaming over SSE. If it isn't sure, it says so and we escalate, or route hard questions to a bigger model. I'd use prompt caching and a semantic cache to stay within budget. Before launch I'd run evals for correctness, faithfulness and refusal accuracy. I'd deploy behind a gateway with rate limits, guardrails and a fallback model, roll out to 10% first, and monitor latency, cost, satisfaction, faithfulness and escalation rate with alerts."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>Why use pgvector instead of a dedicated vector database here?</b></summary>

The index is small (about 550 chunks), so a separate vector database adds cost and complexity for no benefit.
</details>

<details>
<summary><b>Why retrieve 50 chunks and then rerank to 5?</b></summary>

Retrieve wide so the right chunks are included, then the reranker picks the most relevant few. Answers improve without sending more tokens to the LLM.
</details>

<details>
<summary><b>Why raise the load balancer timeout for SSE?</b></summary>

Default timeouts (often 30 seconds) can cut off long streamed answers.
</details>

<details>
<summary><b>What does a rising escalation rate usually signal?</b></summary>

The bot is refusing more than usual, so something may be broken, like retrieval.
</details>
