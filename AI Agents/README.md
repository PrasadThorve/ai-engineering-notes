# AI Agents

Tap a topic to open it.

<details>
<summary><b>How Two Agents Communicate (with code)</b></summary>

> **In short:** Agents don't share a brain. **One agent sends a message (text or JSON), and the other reads it as input.** The four common ways to wire this up:
> - **Orchestrator:** plain code passes one agent's output into the next agent.
> - **Shared state (blackboard):** agents read and write one shared state object (the LangGraph way).
> - **Agent-as-a-tool:** one agent is offered to another as a tool. The tool call is the request and the tool result is the reply.
> - **Over the network:** agents on different servers talk over HTTP using a protocol like **A2A**, or through a message queue.

---

## What "agent" means here

An agent = **an LLM + a system prompt (its role) + tools + a loop.**
So "Agent A talks to Agent B" really means: A's output is put into B's prompt, B runs, and B's output comes back.

**Running example (used in all patterns):**
- **Researcher agent:** finds facts on a topic.
- **Writer agent:** turns the facts into a short article.

**Shared helper:**

```python
from anthropic import Anthropic

client = Anthropic()
MODEL = "claude-haiku-5-5"   # any small model works

def run_agent(system_prompt: str, user_message: str) -> str:
    """One agent = an LLM with a role. Message in, message out."""
    resp = client.messages.create(
        model=MODEL, max_tokens=1024, system=system_prompt,
        messages=[{"role": "user", "content": user_message}],
    )
    return resp.content[0].text

RESEARCHER = "You are a researcher. Return 5 key facts as a JSON list of strings. Output JSON only."
WRITER = "You are a writer. Turn the given facts into a clear 150-word article."
```

---

## Pattern 1: Orchestrator passes messages (most common)

Plain code sits in the middle and passes one agent's output to the next. The agents never call each other directly.

```python
import json

def pipeline(topic: str) -> str:
    # Message 1: orchestrator → Researcher
    facts = json.loads(run_agent(RESEARCHER, f"Topic: {topic}"))   # validate the format

    # Message 2: orchestrator → Writer (Researcher's output = Writer's input)
    return run_agent(WRITER, "Facts:\n" + "\n".join(f"- {f}" for f in facts))
```

- **Key idea:** the "communication" is just `facts` moving from one function into another.
- **Why JSON between agents:** you can validate the message, and the next agent gets clean input instead of chatty text.
- **Use it when:** the order of steps is fixed. Simple, cheap and easy to debug.

---

## Pattern 2: Shared state (blackboard), the LangGraph way

Agents don't message each other. They **read from and write to one shared state**, like coworkers updating the same whiteboard.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, END

class State(TypedDict):
    topic: str
    facts: list[str]
    article: str

def researcher_node(state: State) -> dict:
    out = run_agent(RESEARCHER, f"Topic: {state['topic']}")
    return {"facts": json.loads(out)}                 # writes to shared state

def writer_node(state: State) -> dict:
    facts = "\n".join(state["facts"])                 # reads what the Researcher wrote
    return {"article": run_agent(WRITER, f"Facts:\n{facts}")}

graph = StateGraph(State)
graph.add_node("researcher", researcher_node)
graph.add_node("writer", writer_node)
graph.set_entry_point("researcher")
graph.add_edge("researcher", "writer")
graph.add_edge("writer", END)
app = graph.compile()

result = app.invoke({"topic": "How solar panels work"})
```

- **Key idea:** the state is the communication channel.
- **Conditional edges** add loops and review steps, for example "if the facts are weak, go back to the Researcher".

---

## Pattern 3: Agent-as-a-tool (the LLM decides when to talk)

The Researcher is offered to the Writer as a **tool**. The Writer's LLM decides on its own whether and when to call it. This is how **supervisor / sub-agent** setups usually work.

```python
tools = [{
    "name": "ask_researcher",
    "description": "Ask the research agent for facts on a topic. Use when you need information.",
    "input_schema": {"type": "object",
                     "properties": {"topic": {"type": "string"}},
                     "required": ["topic"]},
}]

def writer_with_researcher(task: str) -> str:
    messages = [{"role": "user", "content": task}]
    while True:
        resp = client.messages.create(model=MODEL, max_tokens=1024, system=WRITER,
                                      tools=tools, messages=messages)
        if resp.stop_reason != "tool_use":
            return resp.content[0].text               # Writer is done

        messages.append({"role": "assistant", "content": resp.content})
        results = []
        for block in resp.content:
            if block.type == "tool_use" and block.name == "ask_researcher":
                # Writer → Researcher: the tool call IS the message
                answer = run_agent(RESEARCHER, f"Topic: {block.input['topic']}")
                results.append({"type": "tool_result",
                                "tool_use_id": block.id, "content": answer})
        # Researcher → Writer: the tool result goes back into the Writer's conversation
        messages.append({"role": "user", "content": results})
```

**Step by step:**
1. The Writer reads the task, decides "I need facts", and returns a `tool_use` block with `{"topic": "solar panels"}`. **This is the message to the Researcher.**
2. Your code sees the tool call and runs the Researcher agent.
3. The Researcher's answer goes back as a `tool_result`. **This is the reply.**
4. The Writer continues with the facts in its context, and may call the Researcher again.

- **Use it when:** you don't know in advance which helper agents are needed.
- **Trade-off:** very flexible, but every round trip adds an LLM call (more latency and cost).

---

## Pattern 4: Over the network (A2A or a message queue)

When agents are **separate services** (different servers, teams or frameworks), they talk over **HTTP**. The open standard for this is **A2A (Agent2Agent)**:
- **Agent Card:** each agent publishes a JSON file at a well-known URL describing its name, skills and endpoint, so other agents can discover it.
- **Messages and tasks:** agents exchange them using **JSON-RPC over HTTP**.
- **Long-running work:** the receiving agent returns a **task ID** with a status (working, completed…), and the caller checks back later or gets updates streamed.

**Simplified A2A-style example** (the real protocol has more fields):

```python
# researcher_service.py: the Researcher runs as its own web service
from fastapi import FastAPI
app = FastAPI()

@app.get("/.well-known/agent-card.json")
def agent_card():
    return {"name": "Researcher", "url": "http://localhost:8001",
            "skills": [{"id": "research", "description": "Finds facts on a topic"}]}

@app.post("/")
def handle(req: dict):
    text = req["params"]["message"]["parts"][0]["text"]
    facts = run_agent(RESEARCHER, text)
    return {"jsonrpc": "2.0", "id": req["id"],
            "result": {"role": "agent", "parts": [{"kind": "text", "text": facts}]}}
```

```python
# Writer side: sends a message to the Researcher over HTTP
import httpx, uuid

msg = {"jsonrpc": "2.0", "id": 1, "method": "message/send",
       "params": {"message": {"role": "user", "messageId": str(uuid.uuid4()),
                              "parts": [{"kind": "text", "text": "Topic: solar panels"}]}}}
reply = httpx.post("http://localhost:8001/", json=msg).json()
facts = reply["result"]["parts"][0]["text"]
article = run_agent(WRITER, f"Facts:\n{facts}")
```

**Message queues** (Kafka, RabbitMQ, Redis) are the other common choice, when agents should work **asynchronously**: one agent publishes a message, and another picks it up when it's ready.

**MCP vs A2A (don't mix them up):**
- **MCP** connects an **agent to tools and data** (databases, APIs, files).
- **A2A** connects an **agent to another agent**.
- Many systems use both.

---

## The 4 patterns at a glance

| Pattern | How the message travels | Who decides the flow | Best for |
|---|---|---|---|
| Orchestrator | Function return → next function's input | Your code | Fixed pipelines |
| Shared state | Agents read and write one state object | Graph edges (can loop) | Workflows with branches and review loops |
| Agent-as-tool | Tool call → tool result | The LLM | Flexible, dynamic delegation |
| Network (A2A / queue) | HTTP + JSON-RPC, or queue messages | Each service | Agents on different servers, teams or frameworks |

---

## Practical tips

- **Keep messages structured** (JSON + schema validation). Free-form chat between agents drifts and is hard to debug.
- **Pass only what the next agent needs**, not the whole history. That saves tokens and keeps each agent focused.
- **Set limits:** a maximum number of turns or tool calls, so two agents can't loop forever.
- **Log every message** between agents. When something goes wrong, the conversation between them is where you'll find it.
- **Start simple:** use an orchestrator or a fixed graph first. Move to agent-as-tool or networked agents only when the flow really needs to be dynamic or distributed.

---

## Interview Q

**Q:** How do two AI agents communicate?

**A (45 sec):** "Agents communicate by passing messages, usually structured JSON, where one agent's output becomes another's input. Inside one application there are three common patterns. An orchestrator passes outputs from one agent to the next. A shared state graph, like LangGraph, has agents read and write the same state. Or one agent is exposed to another as a tool, where the tool call is the request and the tool result is the reply, so the LLM decides when to delegate. Across services, agents talk over HTTP using a protocol like A2A, with agent cards for discovery and tasks for long-running work, or through a message queue for async work. MCP is different: it connects agents to tools and data, not to each other. In practice I keep messages structured, pass only the needed context, cap the number of turns, and log every exchange."

---

## Flashcards

Tap a question to reveal the answer.

<details>
<summary><b>What is actually exchanged when two agents "talk"?</b></summary>

Messages: text or (better) structured JSON. One agent's output becomes part of the other agent's input prompt.
</details>

<details>
<summary><b>In agent-as-a-tool, what are the request and the reply?</b></summary>

The request is the tool call (`tool_use` with its input). The reply is the tool result sent back into the calling agent's conversation.
</details>

<details>
<summary><b>How do agents communicate in LangGraph?</b></summary>

Through a shared state object. Each node reads from the state and returns updates to it, and the edges decide which agent runs next.
</details>

<details>
<summary><b>MCP vs A2A?</b></summary>

MCP connects an agent to tools and data. A2A connects an agent to another agent over the network.
</details>

<details>
<summary><b>What is an A2A Agent Card?</b></summary>

A JSON file at a well-known URL that describes an agent's name, skills and endpoint, so other agents can discover and call it.
</details>

<details>
<summary><b>Why use structured JSON messages between agents?</b></summary>

They can be validated, they give the next agent clean input, and they make failures easier to debug than free-form text.
</details>

</details>
