# Glossary

Keywords and their definitions. Tap a keyword to open it.

<details>
<summary><b>Inference server</b></summary>

**Definition:** A server that loads a trained model into memory (usually on a GPU) and answers requests through an API. It takes a prompt in and sends the model's output back. "Inference" means using a trained model to get answers, as opposed to training it.

**Simple example:** When you chat with an LLM app, your message goes to an inference server. It runs the model on the GPU and streams the reply back to you token by token.

**What it does besides running the model:**
- **Batching:** groups many users' requests together so the GPU is used fully.
- **KV cache management:** stores attention data so each new token is faster to generate.
- **Streaming:** sends tokens back as they are generated.
- **Scaling:** several copies (replicas) run behind a load balancer when traffic grows.

**Common tools:** vLLM, SGLang, TensorRT-LLM, Hugging Face TGI, and Ollama for running models locally.

**Why it matters:** it's usually the most expensive part of an AI system, because it needs GPUs. If you use a model API (like OpenAI or Anthropic), the provider runs the inference servers for you.

</details>

<details>
<summary><b>TTFT (Time to First Token)</b></summary>

**Definition:** The time from sending a request to receiving the **first** token of the reply. It's how long the user waits before the answer starts appearing.

**Simple example:** You ask a chatbot a question and the first word shows up after 0.6 seconds. TTFT = 0.6 seconds.

**What makes it higher:**
- **Long prompts:** the model must read the whole prompt first (the "prefill" step) before it can write anything.
- **Queueing:** the request waits when the server is busy.
- **Bigger models** and network delay.

**How to lower it:** shorter prompts, prompt caching (reuse the processed system prompt), smaller models, enough servers so requests don't wait in a queue.

**Why it matters:** it's the speed users feel most. Chat apps usually aim for under about 1 second.

</details>

<details>
<summary><b>TPS (Tokens per Second)</b></summary>

**Definition:** How fast the model writes the reply **after** the first token, measured in output tokens per second for one request. It decides how quickly the rest of the answer streams.

**Simple example:** If TPS is 50 and the answer is 500 tokens, the answer takes about 10 seconds to finish after the first token.

**Useful formula:** total response time ≈ TTFT + (number of output tokens ÷ TPS).

**How to raise it:** smaller or quantized models, faster GPUs, speculative decoding, less load on the server.

**Note:** some people also use "TPS" for the whole server's tokens per second. That is really **throughput**, so check which one is meant.

</details>

<details>
<summary><b>Throughput</b></summary>

**Definition:** The total amount of work a server or system handles per second, across **all** users, usually measured in tokens per second or requests per second.

**Simple example:** A server handles 64 users at the same time, and each gets 40 tokens per second. Throughput ≈ 64 × 40 = 2,560 tokens per second.

**TPS vs throughput:**
- **TPS** = speed for **one** user.
- **Throughput** = total speed for **all** users together.

**Trade-off:** batching more requests together raises throughput, which lowers the cost per token, but each user can get a slightly slower TPS and higher TTFT. Chat apps balance this against their latency targets.

**Why it matters:** throughput decides how many GPUs you need and what each token costs.

</details>
