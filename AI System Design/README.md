# How to Solve Any AI System Design Problem

> [!NOTE]
> Follow the same 8 steps every time: Requirements → AI Objective → Data Preparation → Architecture Design → Model Selection and Prompting → Evaluation → Deployment and Serving → Monitoring.
> Start with the simplest design that works, and add complexity only when there is a clear reason.

**Worked example:** [Customer Support Chatbot](Customer%20Support%20Chatbot.md), the same 8 steps applied to one real problem.

---

## The 8 steps at a glance

| # | Step | The question it answers |
|---|---|---|
| 1 | Requirements | What exactly are we building, for whom, and with what limits? |
| 2 | AI Objective | What is the AI task (input → output), and which pattern fits (RAG, agent, workflow)? |
| 3 | Data Preparation | What data do we need, and how do we clean it? |
| 4 | Architecture Design | What are the main components, and how does one request flow through them? |
| 5 | Model Selection and Prompting | Which models do we use, and what does the prompt say? |
| 6 | Evaluation | How do we prove it works before (and after) launch? |
| 7 | Deployment and Serving | How do we ship it safely, cheaply and reliably? |
| 8 | Monitoring | How do we know it keeps working in production? |

---

## The 8 steps in detail

Tap a step to open it.

<details>
<summary><b>Step 1: Requirements</b></summary>

**Goal:** understand the problem completely before designing anything. Never jump straight to drawing boxes.

**What to do:** ask the interviewer clarifying questions, then say your assumptions out loud.

**Questions to ask:**
- **Use cases:** What will users ask or do? (Example: product usage, billing, account questions.)
- **Languages:** One language or many?
- **Scale:** How many users? How many requests or conversations per day? How many messages per conversation?
- **Latency:** How fast must it respond? (Example: first token in under 1 second.)
- **Budget:** How much can we spend per month?
- **Data:** What data do we have? Documents, past conversations, databases?
- **Answer or act:** Should the system only answer questions, or also take actions (like cancelling a subscription)?
- **When unsure:** What should happen if the AI doesn't know? (Example: hand over to a human.)
- **Privacy and compliance:** Is there personal data? Any rules to follow?

**Tip:** turn the answers into numbers you can use later. Scale, latency and budget decide most design choices.
</details>

<details>
<summary><b>Step 2: AI Objective</b></summary>

**Goal:** turn the business problem into a clear AI task.

**Define three things:**
- **Input:** what goes into the system (example: the user's question + conversation history).
- **Output:** what comes out (example: a grounded answer, or an "escalate to human" signal).
- **Success:** what a good result looks like (example: correct, grounded, fast).

**Then pick the right pattern:**
- Questions about private documents → **RAG** (Retrieval Augmented Generation)
- Must take actions in other systems (book, cancel, update) → **Agent with tools**
- Steps are fixed and repeatable → **Fixed workflow**
- Classify or extract information → **A single LLM call** with structured output
- The model can't learn the needed style or format through prompting → **Fine-tuning** (last option, not first)
</details>

<details>
<summary><b>Step 3: Data Preparation</b></summary>

**Goal:** decide which data we need and clean it before using it.

**Typical data sources:**
- **Knowledge source:** the main source of truth, like help articles or documentation. This gets chunked and indexed in a vector database.
- **Historical data:** past conversations or tickets. Useful for finding common questions and for building tests.
- **Live user data:** from the main database, to personalise answers (example: "Your current plan is Pro").
- **Evaluation set:** a hand-picked list of questions with the correct expected answers. Used to test the system after every change.

**Data cleaning:**
- Remove old or outdated content.
- Strip HTML, ads, menus and other page clutter.
- Make formatting and headings consistent.
- Remove personal information (PII) such as names, emails and phone numbers before using past conversations.
- Remove duplicates.

**Tip:** build the evaluation set early. Without it you can't tell whether any later change helped.
</details>

<details>
<summary><b>Step 4: Architecture Design</b></summary>

**Goal:** draw the main components and walk one request through them from start to finish. This is the most important part of the interview.

**Common building blocks (pick only what you need):**
- **Chunker:** splits documents into small pieces.
- **Embedding model:** turns text into vectors.
- **Vector database:** stores vectors and finds similar chunks.
- **Hybrid search:** vector search + keyword search (BM25) together, so exact words like product names are not missed.
- **Reranker:** re-scores the retrieved chunks and keeps only the best few.
- **LLM:** writes the answer. Can use **model routing**: a small model for easy questions, a bigger model for hard ones.
- **Cache:** prompt cache (reuse the fixed system prompt) and semantic cache (reuse answers to repeated questions).
- **Streaming:** sends the answer word by word (usually with SSE) so users see it quickly.
- **Storage:** a database for users, conversations and feedback.
- **Queue / async workers:** only if there are long-running jobs.

**Tip:** for every component, say **why** you need it. If you can't explain why, leave it out.
</details>

<details>
<summary><b>Step 5: Model Selection and Prompting</b></summary>

**Goal:** choose the models and write the system prompt.

**Choose three models:**
- **Main LLM:** balance quality, speed and cost. A small, fast model is often good enough for most questions.
- **Embedding model:** a small, cheap one is usually enough unless the data is huge or very specialised.
- **Reranker:** a cross-encoder reranker (hosted or open-source).

**Write the system prompt:**
- Tell the model its role.
- Tell it to answer **only from the given context** (this reduces hallucinations).
- Tell it to say **"I don't know"** when the context doesn't have the answer (this reduces made-up answers and can trigger escalation).
- Keep the fixed part of the prompt at the start and unchanged, so **prompt caching** can reuse it.

**Tip:** explain the trade-off: bigger models are better at hard questions but slower and more expensive. Routing gives you both.
</details>

<details>
<summary><b>Step 6: Evaluation</b></summary>

**Goal:** prove the system works before launch, and catch regressions after every change.

**Evaluation techniques:**
- **LLM-as-a-judge:** a stronger model compares the system's answer with the expected answer.
- **Faithfulness:** check the answer is supported by the retrieved context (tools like RAGAS).
- **Refusal accuracy:** does it say "I don't know" when it should, and only when it should?
- **Retrieval quality:** are the retrieved chunks the right ones? (Metrics like recall@k and MRR.)
- **Human review:** people check a random sample of real conversations regularly.

**Rule:** run the evals every time you change the prompt, the model, the chunking or the retrieval. Without evals, you can't tell an improvement from a regression.
</details>

<details>
<summary><b>Step 7: Deployment and Serving</b></summary>

**Goal:** ship the system safely, reliably and within budget.

**Things to decide:**
- **Inference:** use a model API, or self-host on GPUs? At small or medium scale, an API is usually simpler and cheaper.
- **API gateway and rate limits:** one entry point, with limits per user (messages per day, tokens per minute).
- **Streaming:** SSE needs longer load-balancer timeouts than the usual default.
- **Fallback:** if the main model or provider is down, switch to a backup model automatically.
- **Guardrails:**
  - **Input:** block prompt injection and remove personal data.
  - **Output:** catch off-topic answers and personal data leaking out.
- **Privacy:** never log full prompts and answers without removing personal data first.
- **Rollout:** release to a small share of users first (canary), watch the metrics, then release to everyone.
</details>

<details>
<summary><b>Step 8: Monitoring</b></summary>

**Goal:** make sure the system keeps working well after launch.

**What to track:**
- **Latency:** time to first token (TTFT), total response time, tokens per second.
- **Cost:** tokens per user, cost per day, cost per feature.
- **Quality:** thumbs up/down from users, escalation rate, faithfulness scores on sampled conversations.
- **Errors:** timeouts, empty answers, broken streams, retries.
- **Cache hit rate:** how often the prompt cache and semantic cache are used.
- **Drift:** are users asking new kinds of questions? Are the documents going out of date?
- **Retrieval health:** is search still finding relevant chunks? Is the reranker still helping?

**Alerts:** set limits on cost, latency, user satisfaction, faithfulness and escalation rate. When an alert fires: investigate, fix, re-run the evals, then deploy the fix.
</details>

---

## Tips for the interview

<details>
<summary><b>Golden rule: don't over-engineer</b></summary>

Start with the simplest design that works, even a single LLM call. Add a vector database, an agent or extra models **only when there is a clear need**. You can always add them later. Adding complexity too early is the most common mistake.
</details>

<details>
<summary><b>How to use this in an interview (about 45 minutes)</b></summary>

- **Steps 1–2 (≈ 8 min):** clarify requirements, define the AI objective, state assumptions.
- **Step 3 (≈ 4 min):** data sources and cleaning.
- **Steps 4–5 (≈ 15 min):** architecture diagram, walk one request through, model and prompt choices.
- **Step 6 (≈ 6 min):** how you evaluate.
- **Steps 7–8 (≈ 7 min):** deployment, guardrails, monitoring.
- **End (≈ 3 min):** trade-offs, and what you would add with more time.

Think out loud, explain **why** for every choice, and check in with the interviewer ("Does this direction make sense?").
</details>

<details>
<summary><b>Interview Q</b></summary>

**Q:** How do you approach an AI system design question?

**A (30 sec):** "I follow eight steps. First I clarify requirements: use cases, scale, latency, budget and what data we have. Then I define the AI objective, the input and output, and pick a pattern like RAG or an agent. Next I cover data preparation, then the architecture, walking one request through it, then model choice and prompting. After that I explain how I'd evaluate it, how I'd deploy it safely with guardrails and a canary rollout, and what I'd monitor in production. Throughout, I start simple and only add complexity when it's needed."
</details>

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>What are the 8 steps of AI system design?</b></summary>

Requirements, AI Objective, Data Preparation, Architecture Design, Model Selection and Prompting, Evaluation, Deployment and Serving, Monitoring.
</details>

<details>
<summary><b>When is RAG the right pattern?</b></summary>

When users ask questions about private documents or data the model wasn't trained on.
</details>

<details>
<summary><b>Why build an evaluation set early?</b></summary>

So you can tell whether every later change is an improvement or a regression.
</details>

<details>
<summary><b>What is the most common AI system design mistake?</b></summary>

Over-engineering: adding complexity before it is needed.
</details>
