Short-Term Memory in LLMs

A hands-on implementation of Short-Term Memory (STM) in LLM applications using LangGraph. This repository explores how conversational memory works, how to persist conversation history, and how to manage growing context using trimming, deletion, and summarization.

Project Overview

LLMs do not inherently remember previous interactions between independent calls. LangGraph provides memory management through checkpointers, allowing applications to maintain conversation state across multiple interactions.

In this repository, I implement different short-term memory techniques using LangGraph and SQLite.

Concepts Covered

Basic Short-Term Memory: Maintaining conversation history using LangGraph.

Persistent Memory: Saving conversation states using SQLite Checkpointer.
