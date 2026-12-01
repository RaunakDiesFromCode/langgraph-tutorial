# LangGraph Tutorial

A step-by-step, hands-on tutorial series for building stateful LLM applications and AI agents with **LangGraph**, **LangChain**, **Groq** (`qwen/qwen3.8-27b`), and **Tavily Search**.

Each notebook in [`tutorial/`](./tutorial) focuses on a single core concept with explanations, inline code comments, and runnable examples.

## Tutorial Notebooks

| # | Notebook | Topics Covered |
| --- | --- | --- |
| 1 | [1-langgraph-intro.ipynb](./tutorial/1-langgraph-intro.ipynb) | `StateGraph`, `TypedDict` state & `add_messages` reducer, nodes, `START`/`END` edges, Mermaid visualization, `invoke()` vs. `stream()` |
| 2 | [2-chatbot-with-tools.ipynb](./tutorial/2-chatbot-with-tools.ipynb) | `TavilySearch`, custom `@tool`/Python functions, `llm.bind_tools()`, `ToolNode`, `tools_condition`, and one-shot tool execution |
| 3 | [3-react-agent.ipynb](./tutorial/3-react-agent.ipynb) | ReAct (Reason + Act) agent loop (`tools -> tool_calling_llm`), multi-step sequential tool calls, and parallel tool execution |
| 4 | [4-memory-in-agents.ipynb](./tutorial/4-memory-in-agents.ipynb) | Persistent multi-turn conversations with `MemorySaver` checkpointer and `thread_id` session isolation |
| 5 | [5-streaming.ipynb](./tutorial/5-streaming.ipynb) | `stream_mode="updates"` vs. `stream_mode="values"`, multi-thread streaming, and async token/event streaming with `astream_events(..., version="v2")` |
| 6 | [6-human-in-the-loop.ipynb](./tutorial/6-human-in-the-loop.ipynb) | Human-in-the-Loop (HITL) workflows using `interrupt()`, `MemorySaver`, and resuming execution with `Command(resume=...)` |

## Project Structure

```text
langgraph-tutorial/
├── tutorial/
│   ├── 1-langgraph-intro.ipynb
│   ├── 2-chatbot-with-tools.ipynb
│   ├── 3-react-agent.ipynb
│   ├── 4-memory-in-agents.ipynb
│   ├── 5-streaming.ipynb
│   └── 6-human-in-the-loop.ipynb
├── main.py
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Setup

### Prerequisites
- Python **3.14+**
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`
- API keys for **Groq** and **Tavily**

### 1. Install Dependencies

Using `uv`:
```bash
uv sync
```

Or using `pip`:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables

Create a `.env` file in the project root with your API keys:
```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 3. Run the Notebooks

Open any notebook under [`tutorial/`](./tutorial) in VS Code, Cursor, or Jupyter and select the project's `.venv` Python kernel. Each notebook includes its own setup cell so it can be run independently.
