# LangGraph Projects – Hands-on Examples

This repository contains a curated set of **LangGraph notebooks** that progressively demonstrate how to build **graph-based, agentic AI workflows** using LangGraph and LangChain concepts. Each notebook focuses on a specific capability, starting from basic graphs to advanced agent patterns with tools, memory, and observability.

These examples are ideal for:

* Learning **LangGraph fundamentals** step by step
* Understanding **agent orchestration** and control flow
* Experimenting with **tool calling, memory, and tracing**
* Preparing for **GenAI / Agentic AI interviews and PoCs**

---

## 📂 Project Structure

```text
.
├── 1_simple_graph.ipynb
├── 2_graph_with_condition.ipynb
├── 3_chatbot.ipynb
├── 4_tool_call.ipynb
├── 5_tool_call_agent.ipynb
├── 6_memory.ipynb
├── 7_langsmith_tracing.ipynb
└── README.md
```

---

## 📘 Notebooks Overview

### 1️⃣ Simple Graph (`1_simple_graph.ipynb`)

**Objective:** Introduce the basics of LangGraph

* Define nodes and edges
* Build a minimal execution graph
* Understand state passing between nodes

**Key Concepts:**

* Graph structure
* Node execution
* State management (basic)

---

### 2️⃣ Graph with Condition (`2_graph_with_condition.ipynb`)

**Objective:** Add conditional logic to graph flows

* Route execution based on conditions
* Implement branching logic
* Control dynamic paths in a graph

**Key Concepts:**

* Conditional edges
* Decision-based routing
* Dynamic execution paths

---

### 3️⃣ Chatbot (`3_chatbot.ipynb`)

**Objective:** Build a basic chatbot using LangGraph

* Accept user input
* Generate LLM responses
* Maintain conversational flow

**Key Concepts:**

* LLM integration
* Conversational state
* Graph-based dialogue handling

---

### 4️⃣ Tool Call (`4_tool_call.ipynb`)

**Objective:** Enable LLMs to call external tools

* Define custom tools
* Invoke tools from LLM reasoning
* Return tool outputs to the graph

**Key Concepts:**

* Tool schemas
* LLM tool calling
* Function execution

---

### 5️⃣ Tool Call Agent (`5_tool_call_agent.ipynb`)

**Objective:** Build an agent that reasons and acts using tools

* Autonomous agent behavior
* Multi-step reasoning
* Decide when and which tool to call

**Key Concepts:**

* Agent loops
* ReAct-style patterns
* Tool-driven decision making

---

### 6️⃣ Memory (`6_memory.ipynb`)

**Objective:** Add memory to agent workflows

* Persist conversational or task state
* Recall historical context
* Enable long-running interactions

**Key Concepts:**

* Short-term and long-term memory
* Stateful agents
* Context retention

---

### 7️⃣ LangSmith Tracing (`7_langsmith_tracing.ipynb`)

**Objective:** Observe and debug agent executions

* Enable LangSmith tracing
* Visualize graph execution
* Analyze latency, decisions, and failures

**Key Concepts:**

* Observability
* Tracing and debugging
* Production readiness

---

## 🛠️ Tech Stack

* **Python 3.9+**
* **LangGraph**
* **LangChain**
* **OpenAI / LLM APIs** (configurable)
* **LangSmith** (for tracing and observability)
* **Jupyter Notebook**

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

### 3. Install Dependencies

```bash
pip install langchain langgraph langsmith openai jupyter
```

### 4. Set Environment Variables

```bash
export OPENAI_API_KEY=your_api_key
export LANGCHAIN_TRACING_V2=true
export LANGCHAIN_API_KEY=your_langsmith_key
```

### 5. Run Notebooks

```bash
jupyter notebook
```

