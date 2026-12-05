# General Notes

Tap a topic to open it.

<details>
<summary><b>Evaluation Metrics: Accuracy, Precision, Recall, F1 and RAG Metrics (precision@k, recall@k)</b></summary>

> **In short:** Everything starts from the confusion matrix (TP, FP, FN, TN).
> - **Accuracy:** how many predictions were correct overall. Misleading when one class is rare.
> - **Precision:** when the model says "yes", how often is it right? (Avoid false alarms.)
> - **Recall:** of all the real "yes" cases, how many did it catch? (Avoid misses.)
> - **F1-score:** one number that balances precision and recall.
> - **In RAG:** **precision@k** = how much of the top k retrieved chunks is relevant. **recall@k** = how much of all the relevant chunks made it into the top k.

---

## Part 1: Classification metrics

### The confusion matrix (the base of everything)

**Running example:** a spam filter checks 100 emails. 10 are really spam and 90 are normal. The model flags 8 emails as spam, and 6 of those 8 really are spam.

| | Model says spam | Model says not spam |
|---|---|---|
| **Actually spam (10)** | **TP = 6** (spam caught) | **FN = 4** (spam missed) |
| **Actually not spam (90)** | **FP = 2** (good email wrongly flagged) | **TN = 88** (good email left alone) |

**Memory trick:** the second word is what the model **predicted** (Positive / Negative). The first word is whether that prediction was **right** (True / False). So a False Positive = the model said "positive" and was wrong.

- **FP** is also called a **Type I error** (false alarm).
- **FN** is also called a **Type II error** (a miss).

---

### Accuracy

**Formula:** `Accuracy = (TP + TN) / total`

**Example:** (6 + 88) / 100 = **94%**

**The trap: imbalanced data.** A lazy model that says "not spam" for every email gets 90 / 100 = **90% accuracy** while catching **zero** spam. In fraud detection, where only 1% of transactions are fraud, a model that always says "not fraud" gets **99% accuracy** and is useless.

**Use it when:** the classes are roughly balanced and both kinds of mistake cost about the same.

---

### Precision

**Formula:** `Precision = TP / (TP + FP)`

**Example:** 6 / (6 + 2) = **75%**. When the filter says "spam", it's right 75% of the time.

**Question it answers:** "When the model says yes, how often is it right?"

**Matters most when false alarms are costly:**
- Spam filter: a real email from your boss going to the spam folder is bad.
- Blocking a credit card: blocking a genuine customer annoys them.
- Recommendations: showing bad results loses user trust.

---

### Recall

Also called **sensitivity** or **true positive rate (TPR)**.

**Formula:** `Recall = TP / (TP + FN)`

**Example:** 6 / (6 + 4) = **60%**. The filter caught 60% of all the spam.

**Question it answers:** "Of all the real yes cases, how many did we catch?"

**Matters most when misses are costly:**
- Cancer screening: missing a sick patient is far worse than a false alarm that leads to a second test.
- Fraud detection: missed fraud costs real money.
- Search and retrieval: if the right document isn't found, nothing later can fix it.

---

### The precision vs recall trade-off

Most models output a **probability** (for example "0.73 chance of spam"), and a **threshold** (often 0.5) turns it into yes or no.

- **Raise the threshold:** the model says yes only when very sure → fewer false alarms → **precision up, recall down**.
- **Lower the threshold:** the model says yes more easily → catches more → **recall up, precision down**.

**Extreme example:** a test that flags everyone as sick has 100% recall but terrible precision. A test that flags only the single most obvious case has high precision but very low recall. You pick the threshold based on which mistake costs more.

---

### F1-score

**Formula:** `F1 = 2 × Precision × Recall / (Precision + Recall)` (the **harmonic mean** of the two)

**Example:** 2 × 0.75 × 0.60 / (0.75 + 0.60) = 0.90 / 1.35 = **66.7%**

**Why the harmonic mean and not a simple average?** It punishes imbalance. If precision = 100% and recall = 2%, the simple average is 51% (looks okay), but F1 is about **3.9%** (shows the model is bad). F1 is high only when **both** are high.

**F-beta score:** a version that weights one side more.
- **F2** (β = 2): recall counts more. Use when misses are worse.
- **F0.5** (β = 0.5): precision counts more. Use when false alarms are worse.

**Use F1 when:** classes are imbalanced and you care about both kinds of mistake.

---

### Other terms worth knowing

- **Specificity (true negative rate):** `TN / (TN + FP)` = 88 / 90 = **97.8%**. Of all the real "no" cases, how many were correctly left alone.
- **False positive rate (FPR):** `FP / (FP + TN)` = 1 − specificity = **2.2%**.
- **ROC-AUC:** the ROC curve plots recall (TPR) against FPR at every possible threshold. AUC is the area under it: **0.5 = random guessing, 1.0 = perfect**. Useful because it doesn't depend on one threshold.
- **PR-AUC:** area under the precision vs recall curve. Better than ROC-AUC when the positive class is **very rare** (like fraud), because ROC-AUC can look good just from the many easy negatives.

**More than two classes (multi-class):**
- **Macro average:** compute the metric for each class, then take the simple average. Every class counts equally, so small classes matter.
- **Micro average:** add up TP, FP and FN across all classes first, then compute. Every example counts equally, so big classes dominate.
- **Weighted average:** like macro, but each class is weighted by how many examples it has.

---

## Part 2: Retrieval metrics in RAG (precision@k, recall@k)

**The setup:** for a question, the retriever returns a **ranked list** of chunks, and we look at the **top k** (for example the top 5). To measure it, we need a test set where, for each question, we know **which chunks are relevant** (labeled by people, or by an LLM and then checked).

**Running example:** the question is "What is the refund policy?". The knowledge base has **4 relevant chunks** in total. The retriever's top 5 results are:

| Rank | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Relevant? | ✅ | ❌ | ✅ | ❌ | ❌ |

So **2 relevant chunks** are in the top 5.

---

### Precision@k

**Formula:** `Precision@k = (relevant chunks in the top k) / k`

**Example:**
- Precision@5 = 2 / 5 = **40%**
- Precision@3 = 2 / 3 = **67%**
- Precision@1 = 1 / 1 = **100%**

**Question it answers:** "How much of what I retrieved is actually useful?"

**Why it matters in RAG:** low precision@k means the LLM's context is full of **noise**. That costs more tokens (money and latency), can distract the model (useful facts get buried, the "lost in the middle" problem), and raises the risk of a wrong or mixed-up answer.

---

### Recall@k

**Formula:** `Recall@k = (relevant chunks in the top k) / (total relevant chunks)`

**Example:**
- Recall@5 = 2 / 4 = **50%**
- Recall@3 = 2 / 4 = **50%**
- Recall@1 = 1 / 4 = **25%**

**Question it answers:** "Did I find all the information needed to answer?"

**Why it matters in RAG:** if a relevant chunk isn't retrieved, the LLM **never sees it**, so it can't use it, no matter how good the model is. For the retrieval step, recall is usually the more important of the two, because a reranker or the LLM can ignore some noise but can't use what's missing.

**Note:** recall@k needs to know **all** the relevant chunks for each question, which is harder to label than precision@k.

---

### How k changes things

- **Bigger k → recall goes up** (or stays the same, it never drops), but **precision usually goes down** because more noise gets in.
- This is why many RAG systems **retrieve wide, then rerank**:
  - **Stage 1 (search):** fetch the top 50 → aim for high **recall@50**, so the right chunks are in there somewhere.
  - **Stage 2 (reranker):** keep the best 5 → aim for high **precision@5**, so the LLM gets a short, clean context.

---

### Metrics that care about order

Precision@k and recall@k ignore **where** in the top k the relevant chunks appear. These metrics reward putting the right chunk near the top:

- **Hit rate@k:** did **at least one** relevant chunk appear in the top k? (1 = yes, 0 = no, averaged over all test questions.) Handy when each question has just one correct chunk.
- **MRR (Mean Reciprocal Rank):** for each question, take `1 / rank of the first relevant chunk`, then average over all questions. First relevant chunk at rank 1 → 1.0, at rank 2 → 0.5, at rank 3 → 0.33. In our example it's at rank 1, so the score is 1.0.
- **nDCG@k:** gives more credit to relevant chunks near the top and supports graded relevance (very relevant, somewhat relevant, not relevant). Common in search ranking.

---

### Beyond retrieval: LLM-judged RAG metrics

Tools like **RAGAS** use an LLM as the judge, so you don't need hand-labeled chunks for every question:

- **Context precision:** are the relevant chunks ranked near the top of what was retrieved?
- **Context recall:** does the retrieved context contain everything needed to produce the reference (expected) answer?
- **Faithfulness:** is every claim in the final answer supported by the retrieved context? (Catches hallucinations.)
- **Answer relevancy:** does the answer actually address the question?

The first two measure **retrieval**. The last two measure **generation**.

---

## Formula cheat sheet

| Metric | Formula | One-line meaning |
|---|---|---|
| Accuracy | (TP + TN) / total | Share of all predictions that were right |
| Precision | TP / (TP + FP) | When it says yes, how often it's right |
| Recall | TP / (TP + FN) | How many real yes cases it caught |
| F1 | 2PR / (P + R) | Balance of precision and recall |
| Specificity | TN / (TN + FP) | How many real no cases it got right |
| Precision@k | relevant in top k / k | How clean the retrieved results are |
| Recall@k | relevant in top k / all relevant | How complete the retrieved results are |
| MRR | average of 1 / rank of first relevant | How high the first right result appears |

---

## Interview Q

**Q:** Explain precision and recall. Which one matters more for retrieval in a RAG system?

**A (45 sec):** "Precision is, of everything the model flagged as positive, how much was actually positive: TP over TP plus FP. It matters when false alarms are costly, like a spam filter hiding real emails. Recall is, of all the actual positives, how many we caught: TP over TP plus FN. It matters when misses are costly, like cancer screening. They trade off through the threshold, and F1, their harmonic mean, balances the two. Accuracy alone can mislead on imbalanced data. In RAG, precision@k is the share of the top k chunks that are relevant, and recall@k is the share of all relevant chunks that made it into the top k. For the first retrieval stage I care most about recall, because if a chunk isn't retrieved the LLM can never use it. So I retrieve wide, say the top 50, for high recall, then use a reranker to keep the best 5 for high precision. I'd also track MRR or nDCG to see whether the right chunk is near the top."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>Why can accuracy be misleading?</b></summary>

On imbalanced data, a model that always predicts the majority class gets high accuracy while catching none of the rare class. Example: 99% accuracy on fraud data with 1% fraud, by always saying "not fraud".
</details>

<details>
<summary><b>Precision vs recall in one line each?</b></summary>

Precision: when the model says yes, how often it's right (avoid false alarms). Recall: of all real yes cases, how many it caught (avoid misses).
</details>

<details>
<summary><b>What happens to precision and recall when you raise the threshold?</b></summary>

Precision usually goes up and recall goes down, because the model says yes only when it's very sure.
</details>

<details>
<summary><b>Why does F1 use the harmonic mean?</b></summary>

It punishes imbalance. F1 is high only when both precision and recall are high. With precision 100% and recall 2%, F1 is about 3.9%, while a simple average would be 51%.
</details>

<details>
<summary><b>Top 5 chunks, 2 relevant, 4 relevant chunks exist in total. What are precision@5 and recall@5?</b></summary>

Precision@5 = 2 / 5 = 40%. Recall@5 = 2 / 4 = 50%.
</details>

<details>
<summary><b>Why is recall usually more important at the retrieval stage of RAG?</b></summary>

If a relevant chunk isn't retrieved, the LLM never sees it and can't use it. Noise can be filtered later by a reranker, but missing information can't be recovered.
</details>

<details>
<summary><b>What does MRR measure?</b></summary>

How high the first relevant result appears: the average of 1 / rank of the first relevant chunk across all test questions.
</details>

</details>

<details>
<summary><b>LLM Hallucination: Why It Happens and How to Prevent It</b></summary>

> **In short:** A hallucination is when an LLM gives an answer that **sounds confident and correct but is false**, or isn't supported by the context it was given.
> - **Why it happens:** LLMs are trained to predict **plausible** next words, not **true** ones. On top of that: unclear prompts, missing or poor context in RAG, too much context, high temperature, and training that rewards guessing over saying "I don't know".
> - **How to prevent it:** you can't remove it completely, only **reduce** it, using several layers: clear prompts that allow "I don't know", good retrieval, grounding with quotes and citations, low temperature for factual tasks, verification steps, guardrails and evals.

---

## What is a hallucination?

An answer that is **fluent and believable, but wrong or made up**.

**Simple examples:**
- **Made-up facts:** ask for a person's birthday or the title of their PhD thesis, and the model confidently gives a wrong one.
- **Fake sources:** it cites a research paper, URL or court case that doesn't exist.
- **Ignoring the context:** the document says "Refunds take 7 days", but the model answers "Refunds take 30 days".

### Two ways to classify hallucinations

**1. Factuality vs faithfulness** (the common split for LLMs):
- **Factuality hallucination:** the answer is wrong about **the real world**. Example: "The Eiffel Tower is in Rome."
- **Faithfulness hallucination:** the answer doesn't follow **the given context or instructions**. Example: you ask for a summary of a document, and it adds a point the document never mentions.

**2. Intrinsic vs extrinsic** (relative to the source or context):
- **Intrinsic:** the answer **contradicts** the source. The document says "7 days", the answer says "30 days".
- **Extrinsic:** the answer **adds something the source doesn't contain**, which can be neither confirmed nor disproved from it. The document says nothing about weekends, but the answer adds "refunds are not processed on weekends".

**Why it matters:** in RAG systems, **faithfulness** is the main thing to measure: is every claim in the answer supported by the retrieved context?

---

## Part 1: Why do LLMs hallucinate? (causes)

To prevent hallucinations, first understand **where they come from**. There are three levels: the **model itself**, the **input** we give it (prompt and context), and **how we generate** the output.

### A. Causes inside the model (we can't change these directly)

**1. LLMs predict plausible words, not true facts.**
An LLM is trained to predict the next most likely token. It learns **patterns**, not a database of facts. When it doesn't know something, it still produces text that **looks** like a correct answer, because that's what it was trained to do.

**2. Rare facts can't be learned reliably.**
Common patterns (grammar, well-known facts) are learned well. **Rare, one-off facts** (a person's birthday, a small company's revenue, an exact figure in an obscure report) appear too rarely in the training data to be learned. These are where hallucinations happen most.

**3. Training and evaluation reward guessing.**
OpenAI's 2025 research ("Why Language Models Hallucinate") argues that most benchmarks score only **accuracy**. A guess is sometimes right, while "I don't know" always scores zero, so models learn to **guess confidently** instead of admitting uncertainty. It's like a student taking a multiple-choice exam with no negative marking: guessing always pays.

**4. Knowledge cutoff.**
The model only knows the world up to its training date. Ask about anything newer and it may answer with outdated or invented information.

**5. Errors and bias in the training data.**
If the training data contains mistakes, myths or outdated information, the model can repeat them.

**6. Sycophancy (agreeing with the user).**
Models are tuned to be helpful and agreeable, so they often go along with a **false premise** in the question instead of correcting it.

### B. Causes from the input (prompt and context): your points, corrected and expanded

**7. Poor, unclear or conflicting prompts** ✅ *(your point: correct)*
- **Vague prompt:** "Tell me about the policy" → the model guesses which policy, and fills gaps with invented details.
- **Conflicting instructions:** the system prompt says "only answer from the documents", but another line says "always give a complete answer". The model may break the first rule to satisfy the second.
- **No permission to say "I don't know":** if the prompt implies an answer is always expected, the model will invent one.
- **Leading questions with a false premise:** "Why did Einstein win two Nobel Prizes?" (he won one). The model may invent a reason for the second prize.
- **Forcing exact details:** "List 10 research papers with links" pushes the model to make up papers and URLs when it can't recall 10 real ones.

**8. Too much context** ✅ *(your point: correct, with one clarification)*
There are two different problems here:
- **More than the context window (overflow):** the input is cut off (truncated) or the request fails. If part of the instructions or documents is silently dropped, the model answers without that information.
- **Within the window, but too long (the more common problem):** even when everything fits, quality **drops as the context gets longer**. This is often called **context rot**.
  - **Lost in the middle:** models use information at the **start and end** of a long context better than information in the **middle**. A key fact buried in the middle of 30 chunks can be missed.
  - **Distraction:** many irrelevant or similar-looking chunks can pull the model towards the wrong one.
  - **Many models perform well below their advertised context length**, so "it fits in 1M tokens" doesn't mean it will be used well.

**9. Missing, wrong or outdated context in RAG** ✅ *(your point: correct)*
- **Retrieval failure:** the right chunk isn't retrieved (low recall@k), so the model fills the gap from its own memory or invents an answer.
- **Wrong chunk retrieved:** a similar-looking but irrelevant chunk is retrieved, and the model answers from it. Example: asking about the 2026 leave policy and getting the 2023 policy.
- **Conflicting chunks:** two documents disagree, and the model mixes them.
- **Bad chunking:** the answer is split across two chunks, or a table loses its headers.

**10. Tool failures in agents.**
A tool call fails or returns nothing, and the model **writes a plausible result anyway** instead of reporting the error.

### C. Causes during generation

**11. High temperature** ⚠️ *(your point: partly correct)*
- **What's right:** higher temperature makes the model pick **less likely tokens** more often. Research shows hallucination rates generally **go up as temperature goes up**.
- **Example:** for "What is the capital of Australia?", the model might give "Canberra" 85% probability and "Sydney" 12%. At a high temperature it will sometimes say Sydney. At temperature 0 it always picks Canberra.
- **The important correction:** **temperature 0 does not stop hallucination.** If the model's most likely answer is already wrong (because it never learned the fact), temperature 0 just gives that wrong answer **every time, confidently**. Temperature is a **contributor**, not the root cause. The root causes are missing knowledge, missing context and the habit of guessing.

**12. Long answers and multi-step reasoning (errors snowball).**
Each token is generated from the previous ones. One early mistake gets **built on** by everything after it, so long answers and long reasoning chains have more chances to drift.

---

## Part 2: How to prevent or reduce hallucinations

**Key truth:** hallucinations can be **reduced a lot, but not removed completely**. So use **several layers**, and always verify high-stakes outputs.

### Layer 1: Better prompts (cheapest, do this first)

- **Write a clear, specific system prompt:** role, task, rules and output format, with no conflicting instructions.
- **Allow "I don't know":** this is one of the simplest and most effective fixes.
- **Restrict to the given context:** "Answer only from the documents below. Don't use outside knowledge."
- **Quotes first, then answer:** for long documents, ask the model to first extract the exact quotes relevant to the question, then answer **only** from those quotes.
- **Ask for citations:** every claim must point to a source chunk. Claims without a source get removed.
- **Avoid leading questions** and don't force a fixed number of items ("give me exactly 10 sources").
- **Give examples (few-shot)**, including one where the right answer is "I don't know".

**Example system prompt:**

```text
You are a support assistant. Answer ONLY using the documents in <docs>.
- First, find the exact quotes from <docs> that answer the question.
- Then answer using only those quotes, and cite the document ID for each claim.
- If the documents don't contain the answer, reply exactly:
  "I don't have that information. Please contact support."
- Never guess numbers, dates, names or links.
```

### Layer 2: Better context (fixes "too much" and "missing" context)

- **Fewer, better chunks:** retrieve wide (top 50), then **rerank** and send only the best 3–5. Quality beats quantity.
- **Put key information at the start or end** of the context, not buried in the middle.
- **Manage long conversations:** summarise or trim old chat history instead of sending everything again.
- **Stay well below the context limit.** Test how your model performs at your actual context length.

### Layer 3: Better retrieval in RAG (fixes "model doesn't have the right context")

- **Improve recall:** hybrid search (vector + BM25), query rewriting, good chunking that keeps headers and tables whole.
- **Measure it:** track **recall@k** and **precision@k** on an evaluation set (see Evaluation Metrics above).
- **Relevance threshold:** if no chunk is relevant enough, **don't call the LLM with weak context**. Reply "I don't know", or fall back to another source (the Corrective RAG idea).
- **Keep the knowledge base fresh:** remove outdated documents, and add dates and versions as metadata so filters can pick the latest one.

### Layer 4: Generation settings

- **Low temperature (about 0–0.3)** for factual tasks like Q&A, extraction and classification.
- **Higher temperature** only for creative tasks (stories, brainstorming), where variety is the goal.
- **Structured output (JSON schema)** for extraction tasks, so the model can't add free-form extra claims.

### Layer 5: Verify the answer

- **Use tools for facts and maths:** let the model call a calculator, run code, query a database or search the web instead of "remembering".
- **Self-consistency (Best-of-N):** ask the same question several times. If the answers **disagree**, it's a sign of hallucination, so flag it or say "I'm not sure". (SelfCheckGPT is based on this idea.)
- **Chain-of-Verification (CoVe):**
  1. The model writes a draft answer.
  2. It writes verification questions about the facts in the draft.
  3. It answers each question **separately**, without seeing the draft, so it isn't biased by it.
  4. It fixes the draft based on those answers.
- **Grounding check (LLM-as-a-judge):** a second model checks whether every claim in the answer is supported by the retrieved context, and removes or flags unsupported claims.

### Layer 6: System-level safety and monitoring

- **Guardrails:** validate the output format, block answers with no citations, and check that numbers or IDs exist in the source.
- **Human in the loop:** for high-stakes areas (medical, legal, finance), a person reviews before the answer is used.
- **Evals:** measure **faithfulness** and **answer relevancy** (RAGAS or LLM-as-a-judge) on a test set before every release.
- **Monitoring and feedback:** track thumbs-down answers and sample real conversations to find new hallucination patterns.
- **Model choice:** newer and reasoning models usually hallucinate less, and fine-tuning on your domain, with examples of saying "I don't know", can also help.

---

## Cause → fix cheat sheet

| Cause | Main fix |
|---|---|
| Unclear or conflicting prompt | Clear system prompt, no conflicting rules, few-shot examples |
| No permission to say "I don't know" | Explicitly allow "I don't know" |
| False premise or leading question | Tell the model to check the premise and correct it |
| Too much context (context rot, lost in the middle) | Fewer, reranked chunks; key info at start or end; summarise history |
| Missing or wrong context in RAG | Better retrieval (hybrid search, rerank), relevance threshold, fresh documents |
| High temperature | Low temperature for factual tasks |
| Rare facts or knowledge cutoff | RAG or tools (search, database) instead of model memory |
| Long answers, errors snowball | Break into steps, verify each step (CoVe) |
| Tool failures | Pass tool errors to the model and tell it to report them, not invent results |
| Any remaining hallucination | Citations, grounding checks, guardrails, human review, evals |

---

## Interview Q

**Q:** Why do LLMs hallucinate, and how would you reduce it in a production system?

**A (60 sec):** "A hallucination is a confident answer that's false or not supported by the given context. The root cause is that LLMs are trained to predict plausible text, not verified facts, so for rare facts or anything after the training cutoff they still produce a fluent guess. Training and benchmarks also reward guessing over saying 'I don't know'. In applications it gets worse with vague or conflicting prompts, false-premise questions, missing or wrong context in RAG, overly long contexts where key information gets lost in the middle, and high temperature. Temperature isn't the root cause, though: at temperature 0 a model that doesn't know the fact is still confidently wrong. I'd reduce it in layers. First, a clear prompt that restricts answers to the context and allows 'I don't know'. Then good retrieval with reranking, plus a relevance threshold so we don't answer from weak context. Then low temperature, quotes and citations for every claim, verification like self-consistency or a grounding check, guardrails, and faithfulness evals plus monitoring in production. It can't be removed completely, so high-stakes outputs still need human review."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>What is the root cause of LLM hallucination?</b></summary>

LLMs are trained to predict plausible next tokens, not verified facts. When they don't know something, they still produce a fluent, confident guess.
</details>

<details>
<summary><b>Factuality vs faithfulness hallucination?</b></summary>

Factuality: wrong about the real world. Faithfulness: doesn't follow the given context or instructions (for example, adds facts that aren't in the document).
</details>

<details>
<summary><b>Does temperature 0 stop hallucinations?</b></summary>

No. It removes randomness, but if the model's most likely answer is wrong, it gives that wrong answer every time. Low temperature reduces hallucinations but doesn't fix missing knowledge.
</details>

<details>
<summary><b>Why can too much context cause hallucination?</b></summary>

Quality drops as context grows (context rot). Information in the middle gets missed (lost in the middle), and irrelevant chunks distract the model. If the window overflows, content is cut off.
</details>

<details>
<summary><b>What should a RAG system do when no relevant chunk is found?</b></summary>

Not answer from weak context: reply "I don't know" or fall back to another source, using a relevance threshold.
</details>

<details>
<summary><b>What is Chain-of-Verification (CoVe)?</b></summary>

Draft an answer → write verification questions → answer each one independently → fix the draft based on the answers.
</details>

<details>
<summary><b>What is the simplest prompt fix for hallucination?</b></summary>

Explicitly allow the model to say "I don't know", and tell it to answer only from the provided context.
</details>

<details>
<summary><b>How does self-consistency detect hallucination?</b></summary>

Ask the same question several times. If the answers disagree with each other, the model is probably unsure or making things up.
</details>

</details>
