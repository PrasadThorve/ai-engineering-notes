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
