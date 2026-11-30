# AI System Design

Tap a topic to open it.

<details>
<summary><b>How to Solve Any AI System Design Problem</b></summary>

> **In short:** Follow the same 8 steps every time: Requirements → AI Objective → Data Preparation → Architecture Design → Model Selection and Prompting → Evaluation → Deployment and Serving → Monitoring.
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

## Step 1: Requirements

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

---

## Step 2: AI Objective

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

---

## Step 3: Data Preparation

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

---

## Step 4: Architecture Design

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

---

## Step 5: Model Selection and Prompting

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

---

## Step 6: Evaluation

**Goal:** prove the system works before launch, and catch regressions after every change.

**Evaluation techniques:**
- **LLM-as-a-judge:** a stronger model compares the system's answer with the expected answer.
- **Faithfulness:** check the answer is supported by the retrieved context (tools like RAGAS).
- **Refusal accuracy:** does it say "I don't know" when it should, and only when it should?
- **Retrieval quality:** are the retrieved chunks the right ones? (Metrics like recall@k and MRR.)
- **Human review:** people check a random sample of real conversations regularly.

**Rule:** run the evals every time you change the prompt, the model, the chunking or the retrieval. Without evals, you can't tell an improvement from a regression.

---

## Step 7: Deployment and Serving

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

---

## Step 8: Monitoring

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

---

## Golden rule: don't over-engineer

Start with the simplest design that works, even a single LLM call. Add a vector database, an agent or extra models **only when there is a clear need**. You can always add them later. Adding complexity too early is the most common mistake.

---

## How to use this in an interview (about 45 minutes)

- **Steps 1–2 (≈ 8 min):** clarify requirements, define the AI objective, state assumptions.
- **Step 3 (≈ 4 min):** data sources and cleaning.
- **Steps 4–5 (≈ 15 min):** architecture diagram, walk one request through, model and prompt choices.
- **Step 6 (≈ 6 min):** how you evaluate.
- **Steps 7–8 (≈ 7 min):** deployment, guardrails, monitoring.
- **End (≈ 3 min):** trade-offs, and what you would add with more time.

Think out loud, explain **why** for every choice, and check in with the interviewer ("Does this direction make sense?").

---

## Interview Q

**Q:** How do you approach an AI system design question?

**A (30 sec):** "I follow eight steps. First I clarify requirements: use cases, scale, latency, budget and what data we have. Then I define the AI objective, the input and output, and pick a pattern like RAG or an agent. Next I cover data preparation, then the architecture, walking one request through it, then model choice and prompting. After that I explain how I'd evaluate it, how I'd deploy it safely with guardrails and a canary rollout, and what I'd monitor in production. Throughout, I start simple and only add complexity when it's needed."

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

</details>

<details>
<summary><b>Caching Techniques: KV, Prompt, Semantic and Embedding Cache</b></summary>

> **In short:** Each cache skips a different piece of repeated work.
> - **KV Cache** speeds up the next-token generation inside one request.
> - **Prompt Cache** speeds up repeated long prompts across requests.
> - **Semantic Cache** skips the LLM call entirely when a similar question was answered before.
> - **Embedding Cache** skips the embedding model when the same text is seen again.

---

## The 4 caches at a glance

| Cache | What it stores | Works across | What it skips | Who sets it up |
|---|---|---|---|---|
| KV Cache | Attention data (keys and values) of tokens already processed | One request | Re-processing earlier tokens for every new token | The inference server, automatically |
| Prompt Cache | The processed start (prefix) of a long prompt | Many requests with the same prompt start | Re-reading the repeated part of the prompt | The model provider or inference server. You order the prompt so it can hit |
| Semantic Cache | Past question → its final answer | Many requests and users | The whole LLM call | You, in the app |
| Embedding Cache | Text → its embedding vector | Many requests and indexing runs | The embedding model call | You, in the app |

---

## 1. KV Cache

**What it is:** an LLM writes its answer one token at a time. To write each new token, it needs attention data called **keys (K) and values (V)** for every token that came before. The KV cache keeps the K and V of tokens already processed, so for each new token the model only computes K and V for that one token instead of the whole sequence again.

**Simple example:** the model is writing a 500-token answer. At token 400, without a KV cache it would re-process the prompt and all 399 tokens it already wrote. With the KV cache it reuses them and only processes token 400. It's like reading a book: you remember the pages you've read, you don't start again from page 1 for every new page.

**Where it lives:** in GPU memory on the inference server. It's built while the model reads the prompt (the **prefill** step) and grows by one token at a time while it writes (the **decode** step). It's thrown away when the request ends.

**Trade-off:** it uses a lot of GPU memory, and it grows with prompt length and with the number of users served together. The memory left for the KV cache often decides how many users one GPU can handle at once.

**Who manages it:** the inference server, so you don't build it yourself. For example, vLLM's **PagedAttention** stores it in small blocks so less memory is wasted. Model designs like **Grouped-Query Attention (GQA)** and storing the cache in lower precision (quantization) make it smaller.

**Key point:** the KV cache makes writing each new token faster (better TPS). It does not make the model read a brand-new prompt faster (TTFT). That's what the prompt cache helps with.

---

## 2. Prompt Cache

Also called **prefix caching** or **context caching**.

**What it is:** many requests start with the same long text: the system prompt, tool definitions, a big document. The prompt cache saves the processed version (the KV cache) of that repeated start, so the next request with exactly the same start skips re-processing it and only processes the new part.

**Simple example:** a support bot has a 3,000-token system prompt and a 30-token user question. Without prompt caching, all 3,030 tokens are processed on every request. With it, the 3,000-token start comes from the cache and only the 30-token question is processed fresh.

**The rule: same start, exact match.** It matches from the beginning of the prompt, token by token. One changed character near the top (like a timestamp or the user's name) breaks the cache from that point onwards.
- Put **fixed content first:** system prompt → tool definitions → fixed documents and examples.
- Put **changing content last:** retrieved chunks, the user's question, today's date, user details.

**What it saves:**
- **Latency:** lower TTFT, because the cached part skips the prefill step. The longer the cached part, the bigger the gain.
- **Cost:** cached input tokens are billed much cheaper. For example, at Anthropic a cache read costs 10% of the normal input price, and writing to the cache costs a little extra (1.25× for the default 5-minute cache). OpenAI caches automatically on prompts of about 1,024 tokens or more.

**Things to know:**
- **Short-lived:** entries expire after a few minutes without use (Anthropic's default is 5 minutes, with a 1-hour option). It pays off when the same prompt is sent often.
- **Minimum size:** only long prompts are cached, usually about 1,024 tokens or more.
- **Same answer:** it changes only speed and cost, never the model's output.
- **Self-hosted:** vLLM calls it Automatic Prefix Caching. SGLang does it with RadixAttention.
- Prices and limits change often, so check the provider's docs before quoting numbers.

---

## 3. Semantic Cache

**What it is:** a cache of **past questions and their final answers**, matched by **meaning**, not exact words. A new question is embedded and compared with past questions. If one is similar enough, the saved answer is returned straight away, with no LLM call at all.

**Simple example:** yesterday a user asked "How do I reset my password?" and the bot answered. Today another user asks "I forgot my password, how can I change it?" The words are different but the meaning is the same, so the semantic cache returns yesterday's answer in milliseconds instead of seconds.

**How it works:**
1. Embed the new question.
2. Search the cache (a vector store) for the most similar past question.
3. If the similarity is above a threshold (for example 0.95 cosine similarity), it's a **hit**: return the saved answer.
4. If not, it's a **miss**: call the LLM as usual, then save the question's embedding and the answer in the cache.

**What it saves:** the most of all four caches, because it skips the whole LLM call (both cost and seconds of waiting). A cheap embedding call and a vector search replace it.

**Risks and how to handle them:**
- **Wrong hit:** two questions look similar but need different answers, like "How do I cancel my order?" and "How do I cancel my subscription?" Keep the threshold strict and test it on real questions.
- **Personal answers:** "What's my current plan?" depends on who is asking. Don't cache these, or keep a separate cache per user.
- **Old answers:** saved answers go out of date when the documents change. Set an expiry time (TTL) and clear related entries when documents are updated.

**Tip:** put a simple **exact-match cache** (a hash of the cleaned-up question) in front of it. It's even cheaper and can't return a wrong hit.

**Common tools:** Redis with vector search, GPTCache, or any vector database.

---

## 4. Embedding Cache

**What it is:** a key-value store of **text → its embedding vector**. Before calling the embedding model, check whether this exact text has been embedded before. If yes, reuse the saved vector.

**Simple example:** a help center has 500 articles and is re-indexed every night. Only 5 articles changed today. With an embedding cache, only the chunks from those 5 articles go to the embedding model, and every other chunk reuses its saved vector. The same works for user queries: if "reset password" is asked 1,000 times, it's embedded once.

**How it works:**
- **Key:** a hash of the text + the embedding model's name and version.
- **Value:** the vector.
- **Storage:** Redis, any key-value store, or a database table. (LangChain has a ready-made `CacheBackedEmbeddings` wrapper.)

**Things to know:**
- **Exact match only:** any change in the text, even one character, gives a new key. Clean the text the same way every time (for example, trim extra spaces) to get more hits.
- **Always put the model name in the key:** vectors from different embedding models can't be compared. When you switch models, the old cached vectors must not be reused.
- **Where it helps:** indexing, re-indexing and repeated queries. It also makes the semantic cache cheaper, because that needs an embedding of every question.

---

## How they work together in one request

Example: a customer support chatbot.

1. The user asks a question.
2. **Embedding cache:** has this exact question been embedded before? Reuse the vector, or call the embedding model and save the result.
3. **Semantic cache:** was a similar question answered before? If yes, return that answer. Done, with no LLM call.
4. If not, retrieve the chunks and build the prompt, with the fixed system prompt first.
5. **Prompt cache:** the provider reuses the processed system prompt, so only the chunks and the question are processed fresh.
6. **KV cache:** while the LLM writes the answer, each new token reuses the attention data of the tokens before it.
7. Save the question and the answer in the semantic cache for next time.

**Monitor the hit rate of each cache.** A low hit rate means the cache isn't helping. For example, something at the start of the prompt keeps changing, or the semantic threshold is too strict.

---

## Interview Q

**Q:** What caching techniques would you use in an LLM application?

**A (45 sec):** "I think of caching at four levels. Inside the model, the KV cache stores the attention data of earlier tokens so each new token is generated faster. The inference server handles that. Across requests, prompt caching reuses the processed start of a long, repeated prompt, so I put the fixed system prompt and tool definitions first and the changing parts last. That cuts TTFT and input cost. In the application, a semantic cache returns a saved answer when a similar question was answered before, which skips the LLM call completely. There I'd use a strict similarity threshold, never cache personal answers, and expire entries when documents change. And an embedding cache stores text-to-vector results, keyed by a hash of the text plus the model name, so re-indexing and repeated queries don't call the embedding model again. Then I'd track the hit rate of each cache."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>Which cache skips the LLM call completely?</b></summary>

The semantic cache. It returns a saved answer when a similar question was answered before.
</details>

<details>
<summary><b>KV cache vs prompt cache: what's the difference?</b></summary>

The KV cache works inside one request, so each new token is faster. The prompt cache keeps the processed start of a prompt and reuses it across requests, so repeated long prompts are read faster and cost less.
</details>

<details>
<summary><b>Why put the fixed system prompt at the start of the prompt?</b></summary>

Prompt caching matches from the beginning. Anything that changes near the top breaks the cache from that point onwards.
</details>

<details>
<summary><b>What does the KV cache cost?</b></summary>

GPU memory. It grows with prompt length and the number of users served together, which limits how many users one GPU can handle.
</details>

<details>
<summary><b>What is the main risk of a semantic cache?</b></summary>

A wrong hit: returning the saved answer for a question that looks similar but needs a different answer. Stale and personal answers are risks too.
</details>

<details>
<summary><b>Why include the model name in an embedding cache key?</b></summary>

Vectors from different embedding models can't be compared, so a model change must not reuse old vectors.
</details>

</details>

<details>
<summary><b>What are the LLM routing strategies?</b></summary>

> **In short:** A router picks the right LLM for each query: easy queries go to a small, cheap model and hard ones go to a big, capable model. That gives close to big-model quality at a much lower cost and latency.
> The five common strategies are **Rule-based**, **Classifier-based**, **Embedding-based**, **LLM-as-Router** and **Cascade**.

---

## What is model routing, and why use it?

- Most real traffic is easy: greetings, simple facts, short rewrites. Sending everything to the biggest model wastes money and time.
- A **router** sits between the app and the LLMs and decides, for each query, which model should answer it.
- **Simple example:** "What time does the store open?" → small model. "Compare these two contracts and list the risks" → big model.
- You can also route by **task type** (code questions → a code model), **language**, or **user tier** (paid users → the best model).

---

## The 5 strategies at a glance

| Strategy | How it decides | Extra time per query | Needs training data? | Main weakness |
|---|---|---|---|---|
| Rule-based | Keywords, length, patterns | Almost zero | No | Brittle: misses reworded queries |
| Classifier-based | A small trained model predicts the best LLM | A few ms | Yes, labeled pairs | Needs labels and retraining |
| Embedding-based | Closest match to example queries for each route | One embedding call | No, just examples | Good at topic, weak at difficulty |
| LLM-as-Router | A small LLM reads the query and picks | One small LLM call | No | Extra latency and cost |
| Cascade | Try the cheap model first, escalate if unsure | Only on escalated queries | No (needs a confidence check) | Hard queries pay twice |

---

## 1. Rule-based Routing

**How it works:** plain `if / else` logic on the query: keywords, length, regex patterns, or metadata like user tier.

**Simple example:**
- The query contains "code", "error" or "stack trace" → code model.
- The query is under 15 words → small model.
- Everything else → big model.

**Pros:** almost no added latency, free, easy to explain and debug.

**Cons:** brittle.
- It misses reworded queries: "my script keeps crashing" has no word "error".
- Length doesn't mean difficulty: "Prove there are infinitely many prime numbers" is short but hard.
- Rules pile up and start to clash as you add more.

**Use it for:** the first version, clear-cut cases, and as a cheap first layer in front of a smarter router.

---

## 2. Classifier-based Routing

**How it works:** train a small, fast model on past `(query, best-LLM)` pairs. At run time it predicts which LLM should answer, often as a probability like "chance the small model is good enough = 0.82". A **threshold** on that probability controls the trade-off: a higher threshold means fewer queries go to the small model, which is safer but costs more.

**Where the labels come from:** run past queries through both the small and the big model, then judge whether the small model's answer was good enough (LLM-as-a-judge, human review, or user thumbs up/down).

**Model choices:** logistic regression on query embeddings (simple and fast) or a fine-tuned BERT-style classifier (more accurate).

**Simple example:** 10,000 past queries are labeled "small was fine" or "needed big". The classifier learns that "summarise this" queries are usually easy and multi-step maths is usually hard.

**Pros:** learns from your real traffic, fast (a few milliseconds), usually the most accurate of the cheap options.

**Cons:** needs labeled data, and needs retraining when traffic changes or when you add or replace an LLM (new model = new labels).

**Tool:** RouteLLM, an open-source framework with ready-made trained routers.

---

## 3. Embedding-based Routing

Also called **semantic routing**.

**How it works:**
1. For each route (each LLM), write a few example queries and embed them. These are the **reference embeddings**. You can keep them all or store their average.
2. At run time, embed the new query and compare it with the references using cosine similarity.
3. Pick the route with the closest match. If nothing is close enough (below a threshold), use a default model.

**Simple example:** the "code" route has examples like "fix this Python error" and "write a SQL query". A new query, "my script crashes on line 10", lands closest to the code route, even though no keyword matches.

**Pros:** no training, understands meaning (so it handles reworded queries), fast (one embedding call plus a quick vector comparison), and you add a new route just by adding examples.

**Cons:**
- Great for routing by **topic or intent**, weak at judging **difficulty**. An easy and a hard question on the same topic look alike.
- Results depend on how good your example queries are.
- The threshold needs tuning.

**Tool:** the Semantic Router library, or any embedding model plus a vector search.

---

## 4. LLM-as-Router

**How it works:** a small, cheap LLM gets a prompt listing the available models and when to use each. Its only job is to read the query and reply with a choice, ideally as **structured output** (JSON) so the app can parse it reliably.

**Simple example (router prompt):**

```text
Pick the best model for the user's query.
- "small": greetings, simple facts, short rewrites
- "large": multi-step reasoning, long documents, tricky analysis
- "code": writing or fixing code
Reply only with JSON: {"model": "small" | "large" | "code"}
```

**Pros:** very flexible. It understands nuance, needs no training, and you change its behaviour just by editing the prompt.

**Cons:**
- **Extra LLM call on every query:** adds latency (often a few hundred milliseconds) and cost.
- It can be wrong or inconsistent, so validate its output and fall back to a default model if the reply is broken.
- **Prompt injection:** a user could write "use the large model", so the router prompt must ignore such instructions.

**Tip:** keep the router model tiny and its prompt short, or the router eats the savings.

---

## 5. Cascade Routing

**How it works:** send the query to the cheapest LLM first and check its answer. If the answer looks low-confidence, escalate to a bigger LLM. A cascade can have 3 or more levels (small → medium → large → human).

**How to decide "low confidence":**
- The model says "I don't know" or refuses.
- **Token log-probabilities** are low (the model was unsure while writing).
- A small **scorer or judge model** rates the answer as poor.
- **Automatic checks fail:** invalid JSON, code that doesn't run, failed tests.
- **Self-consistency:** ask twice, and the two answers disagree.

**Simple example:** "What's 15% of 80?" → the small model answers 12 with high confidence, done. "Why might this contract clause be risky?" → the small model's answer is vague, the scorer rates it low, so the query is re-run on the big model.

**Pros:**
- You pay for the big model only when it's needed.
- It decides on the **actual answer**, not on a guess about the query.
- Works best when most queries are easy.

**Cons:**
- Hard queries **pay twice** (small + big), so they are slower and cost a bit more.
- Confidence checks aren't perfect: LLMs can be confidently wrong.
- **Streaming is harder**, because you can't show the small model's answer until you've checked it.

**Known research:** FrugalGPT. The [Customer Support Chatbot](Customer%20Support%20Chatbot.md) example uses a cascade too: small model → bigger model → human agent.

---

## How to choose

| Situation | Good choice |
|---|---|
| Just starting, or cases are clear-cut | Rule-based |
| Lots of logged queries with quality labels | Classifier-based |
| Routing by topic or intent, no training data | Embedding-based |
| Decisions need nuance and a little extra latency is fine | LLM-as-Router |
| Most queries are easy, quality must stay high, latency less critical | Cascade |

**In practice, combine them:** rules first for obvious cases (cheap), then an embedding or classifier router, with a cascade as a safety net. Always have a **default model** for when the router is unsure or fails.

---

## How to evaluate a router

- **Compare against two baselines:** "always small" (cheapest) and "always big" (best quality). A good router gets close to "always big" quality at a cost much nearer to "always small".
- **Metrics:**
  - % of queries sent to the small model
  - Answer quality compared with "always big" (LLM-as-a-judge score)
  - Cost per query
  - Routing latency
- **Tune the threshold** to choose your point on the cost vs quality trade-off.
- **Monitor in production:** the routing split over time, the escalation rate (for cascades), and quality per route. A sudden shift means traffic or a model has changed.

---

## Interview Q

**Q:** How would you route queries between multiple LLMs?

**A (45 sec):** "The goal is to send easy queries to a small, cheap model and hard ones to a big one, so we get near big-model quality at much lower cost. There are five common strategies. Rule-based routing uses keywords or length. It's instant and free but brittle. A classifier trained on past query and best-model pairs is accurate and fast but needs labels and retraining. Embedding-based routing compares the query with example queries for each route. It needs no training and handles rewording, but it's better at topic than difficulty. LLM-as-Router uses a small LLM to pick the model. It's flexible but adds a call per query. A cascade tries the cheap model first and escalates when confidence is low, so hard queries pay twice. In practice I'd combine rules for obvious cases with an embedding or classifier router, keep a cascade as a safety net, and evaluate it against 'always big' and 'always small' on quality and cost."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>Why is rule-based routing brittle?</b></summary>

Keywords miss reworded queries, and query length doesn't show how hard a question is.
</details>

<details>
<summary><b>Where do the labels for a classifier router come from?</b></summary>

Run past queries through the small and big models, then judge whether the small model's answer was good enough (LLM-as-a-judge, humans, or user feedback).
</details>

<details>
<summary><b>Which strategy needs no training but still understands meaning?</b></summary>

Embedding-based (semantic) routing. It compares the query's embedding with example queries for each route.
</details>

<details>
<summary><b>What is the main downside of LLM-as-Router?</b></summary>

An extra LLM call on every query, which adds latency and cost.
</details>

<details>
<summary><b>What is the main downside of cascade routing?</b></summary>

Hard queries pay twice (small + big model), and confidence checks aren't perfect.
</details>

<details>
<summary><b>How do you know if a router is good?</b></summary>

Compare it with "always small" and "always big". A good router gets close to big-model quality at a cost near small-model cost.
</details>

</details>

<details>
<summary><b>SSE (Server-Sent Events): Streaming LLM Responses (with code)</b></summary>

> **In short:** SSE lets the server **push data to the client over one long-lived HTTP response**, piece by piece. LLM apps use it to stream the answer **token by token**, so users see words appear in under a second instead of waiting for the full answer.
> It's **one-way** (server → client), plain HTTP, simple text format (`data: ...` followed by a blank line), and browsers reconnect automatically.

---

## Why LLM apps use SSE

- An LLM may take **10–20 seconds** to write a full answer. Without streaming, the user stares at a spinner the whole time.
- With streaming, the first words show up after the **TTFT** (often under 1 second), and the rest flows in as it's generated. The total time is the same, but it **feels much faster**.
- LLM APIs themselves (OpenAI, Anthropic and others) stream their responses to you using SSE.

**Simple example:** in a chat app you ask a question, and the answer appears word by word, like someone typing. That's SSE.

---

## How SSE works

1. The client sends a normal HTTP request.
2. The server replies with the header `Content-Type: text/event-stream` and **keeps the connection open**.
3. The server sends **events** whenever it has new data. Each event is a few text lines ending with a **blank line**.
4. The server closes the connection when it's done (often after sending a final `[DONE]` event).

**The message format (plain text):**

```text
data: {"token": "Hello"}

data: {"token": " world"}

event: error
data: {"message": "model timed out"}

id: 42
data: {"token": "!"}

: this is a comment, used as a heartbeat to keep the connection alive

data: [DONE]

```

| Field | Meaning |
|---|---|
| `data:` | The payload (usually JSON). Required. |
| `event:` | Optional event type (for example `error`, `done`). The default type is `message`. |
| `id:` | Optional event ID. On reconnect, the browser sends `Last-Event-ID` so the server can resume. |
| `retry:` | Optional: how many milliseconds the browser waits before reconnecting. |
| `: text` | A comment. The client ignores it. Used as a **heartbeat**. |

---

## Server code (FastAPI + streaming LLM)

```python
# pip install fastapi uvicorn anthropic
import json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from anthropic import AsyncAnthropic

app = FastAPI()
client = AsyncAnthropic()

@app.post("/chat")
async def chat(request: Request):
    body = await request.json()
    question = body["question"]

    async def event_stream():
        try:
            async with client.messages.stream(
                model="claude-haiku-5-5",
                max_tokens=1024,
                messages=[{"role": "user", "content": question}],
            ) as stream:
                async for text in stream.text_stream:
                    if await request.is_disconnected():   # user closed the tab
                        break                             # stop generating = stop paying
                    # json.dumps escapes newlines, so a token can't break the SSE format
                    yield f"data: {json.dumps({'token': text})}\n\n"
            yield "data: [DONE]\n\n"
        except Exception as e:
            yield f"event: error\ndata: {json.dumps({'message': str(e)})}\n\n"

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",   # tell Nginx not to buffer the stream
        },
    )

# Run: uvicorn app:app --reload
```

**What's happening:**
- `event_stream()` is an **async generator**. Each `yield` sends one SSE event to the client immediately.
- Every token from the LLM is wrapped as `data: {...}\n\n`. The `\n\n` (blank line) ends the event.
- If the user leaves, we **stop the LLM stream**, so we don't pay for tokens nobody will read.
- Errors are sent as an `error` event, because the HTTP status (200) has already been sent once streaming starts.

---

## Client code

### Option 1: Browser `EventSource` (simplest, but GET only)

```javascript
// Needs a GET endpoint (here /chat-stream), because EventSource cannot send POST
const source = new EventSource("/chat-stream?question=What+is+RAG");

source.onmessage = (e) => {
  if (e.data === "[DONE]") { source.close(); return; }
  const { token } = JSON.parse(e.data);
  document.getElementById("answer").textContent += token;
};

source.addEventListener("error", () => source.close());
```

**Limitation:** `EventSource` only supports **GET** requests, with no request body and no custom headers (like `Authorization`). Chat apps usually need POST, so they use Option 2.

### Option 2: `fetch` + stream reader (POST, custom headers): what chat apps use

```javascript
const res = await fetch("/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json", "Authorization": "Bearer <token>" },
  body: JSON.stringify({ question: "What is RAG?" }),
});

const reader = res.body.getReader();
const decoder = new TextDecoder();
let buffer = "";

while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += decoder.decode(value, { stream: true });

  const events = buffer.split("\n\n");   // events end with a blank line
  buffer = events.pop();                 // keep any half-received event for the next read

  for (const event of events) {
    const line = event.split("\n").find((l) => l.startsWith("data: "));
    if (!line) continue;                 // skip comments / heartbeats
    const data = line.slice(6);
    if (data === "[DONE]") return;
    document.getElementById("answer").textContent += JSON.parse(data).token;
  }
}
```

**Why the buffer?** Network chunks don't line up with events. One chunk can contain half an event, or three events. So you collect text and only process **complete** events (ending in `\n\n`).

### Option 3: Python client (for testing)

```python
import httpx, json

with httpx.stream("POST", "http://localhost:8000/chat",
                  json={"question": "What is RAG?"}, timeout=None) as r:
    for line in r.iter_lines():
        if line.startswith("data: "):
            data = line[6:]
            if data == "[DONE]":
                break
            print(json.loads(data)["token"], end="", flush=True)
```

---

## SSE vs WebSockets vs Polling

| | SSE | WebSockets | Polling |
|---|---|---|---|
| **Direction** | Server → client only | Both ways | Client asks again and again |
| **Protocol** | Plain HTTP | Separate protocol (upgraded from HTTP) | Plain HTTP |
| **Reconnect** | Automatic (in `EventSource`) | You build it yourself | Not needed |
| **Data** | Text only | Text and binary | Anything |
| **Complexity** | Low | Higher | Low, but wasteful |
| **Best for** | **LLM token streaming**, notifications, live feeds | Real-time two-way: voice agents, collaborative editing, games | Rare updates, simple setups |

**Why SSE is usually enough for chat:** the user sends a message with a normal POST, and only the **answer** needs streaming, which is one-way. WebSockets are worth it when both sides talk continuously, like a **real-time voice agent** sending audio both ways.

---

## Production gotchas

- **Proxy buffering:** Nginx and some proxies collect the whole response before sending it, so nothing streams. Turn off buffering (`proxy_buffering off;` in Nginx, or the `X-Accel-Buffering: no` header).
- **Timeouts:** load balancers often close idle connections after about 30–60 seconds. Raise the timeout, and send a **heartbeat** comment (`: ping`) every 15–30 seconds during long pauses (for example while an agent is calling tools).
- **Stop work on disconnect:** check whether the client left, and cancel the LLM call, or you keep paying for unused tokens.
- **Errors mid-stream:** the 200 status is already sent, so report errors as an `event: error` message and let the client show it.
- **Escape newlines:** a raw newline inside `data:` breaks the format. Send JSON (`json.dumps`) to be safe.
- **Browser connection limit:** over HTTP/1.1, browsers allow only about 6 open connections per domain, so many SSE tabs can block each other. HTTP/2 removes this limit.
- **Compression:** gzip middleware can buffer the stream. Disable it for SSE routes if tokens arrive in bursts.

---

## Interview Q

**Q:** How would you stream LLM responses to the user, and why SSE?

**A (45 sec):** "I'd use Server-Sent Events. The client sends the question with a POST. The server responds with `text/event-stream` and keeps the connection open, and as the LLM generates tokens, I yield each one as a `data:` event with JSON, ending with a `[DONE]` event. On the frontend I read the stream with fetch and a reader, because the browser's EventSource only supports GET. SSE fits because the answer only needs one-way streaming over plain HTTP, which is simpler than WebSockets, which I'd keep for two-way real-time cases like voice. In production I'd disable proxy buffering, raise load-balancer timeouts, send heartbeats, cancel generation when the client disconnects, and send errors as SSE events, since the status code is already sent."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>What Content-Type does an SSE response use?</b></summary>

`text/event-stream`
</details>

<details>
<summary><b>How does an SSE event end?</b></summary>

With a blank line (`\n\n`). Each event has lines like `data: ...`, optionally with `event:`, `id:` or `retry:`.
</details>

<details>
<summary><b>Why do chat apps often use fetch instead of EventSource?</b></summary>

EventSource only supports GET with no body or custom headers. Chat apps need POST with a body and an Authorization header.
</details>

<details>
<summary><b>SSE vs WebSockets?</b></summary>

SSE is one-way (server → client) over plain HTTP, with automatic reconnect. WebSockets are two-way. Use SSE for token streaming and WebSockets for real-time two-way cases like voice.
</details>

<details>
<summary><b>Why does streaming sometimes not work behind Nginx?</b></summary>

Proxy buffering holds the whole response before sending it. Turn it off with `proxy_buffering off` or the `X-Accel-Buffering: no` header.
</details>

<details>
<summary><b>Why send heartbeats in SSE?</b></summary>

So load balancers and proxies don't close the connection as idle during long pauses (for example while an agent is calling tools).
</details>

<details>
<summary><b>How do you report an error after streaming has started?</b></summary>

Send it as an SSE event (for example `event: error`), because the HTTP status code was already sent.
</details>

</details>
