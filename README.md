# Short-Term Memory in LLMs

A hands-on implementation of **Short-Term Memory (STM) in LLM applications using LangGraph**. This repository explores how conversational memory works, how to persist conversation history, and how to manage growing context using trimming, deletion, and summarization.

## Project Overview

LLMs do not inherently remember previous interactions between independent calls. LangGraph provides memory management through checkpointers, allowing applications to maintain conversation state across multiple interactions.

In this repository, I implement different short-term memory techniques using LangGraph and SQLite.

## Concepts Covered

- **Basic Short-Term Memory:** Maintaining conversation history using LangGraph.
- **Persistent Memory:** Saving conversation states using SQLite Checkpointer.
- **Message Trimming:** Managing token usage by retaining relevant recent messages.
- **Message Deletion:** Removing older messages from conversation history.
- **Message Summarization:** Condensing older conversations to manage context efficiently.

## Repository Structure

```text
memory-in-llm/
│
├── stm.ipynb
│
├── stm_trimming.ipynb
│
├── 3_stm_deletion.ipynb
│
├── 4_stm_summarization.ipynb
│
├── checkpoints.sqlite
│
├── newcheckpoints.sqlite
│
└── README.md
```

## Tech Stack

- Python
- LangGraph
- LangChain
- SQLite
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/AtharvaPandey-coder/memory-in-llm.git

cd memory-in-llm
```

Install the required dependencies:

```bash
pip install -U langgraph langchain langchain-openai langgraph-checkpoint-sqlite python-dotenv
```

## SQLite Persistence

Instead of using PostgreSQL, this implementation uses SQLite for persistent conversation storage.

```python
from langgraph.checkpoint.sqlite import SqliteSaver

DB_URI = "checkpoints.sqlite"

with SqliteSaver.from_conn_string(DB_URI) as checkpointer:
    graph = builder.compile(checkpointer=checkpointer)
```

SQLite stores checkpoint information in a local database file without requiring a separate database server.

## Key Learning Outcomes

- Understanding how LangGraph maintains conversational state.
- Understanding the role of `thread_id` in separating conversations.
- Implementing persistent memory using SQLite.
- Managing context windows and token limits.
- Understanding message trimming, deletion, and summarization.

## Learning Approach

This repository follows the Short-Term Memory concepts taught in the CampusX Agentic AI playlist, with SQLite used as an alternative to PostgreSQL for persistence.

**Goal:** Understand and implement practical memory-management techniques used in LLM-powered applications.

