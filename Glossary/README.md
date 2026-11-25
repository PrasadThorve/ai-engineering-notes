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
