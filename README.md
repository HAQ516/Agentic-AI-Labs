# Agentic AI Labs

These are the slides and Colab notebooks from the Agentic AI labs I taught as a TA at PUCIT. We used LangChain, LangGraph and Groq.

I started with the basics (what an LLM is, how an agent loops) and ended with deep agents, multi-agent systems and evals.

## What each lab covers

**Lab 01:** What an LLM is, tool calling, agent vs workflow, and building the agent loop by hand.

**Lab 02:** Chat messages and roles, chat models, turning a plain function into a tool, and `create_agent`.

**Lab 03:** LangGraph basics: state, nodes, edges, conditional edges and loops.

**Lab 04:** How tools reach the model, `bind_tools`, writing good tool descriptions and handling tool errors.

**Lab 06:** Short-term memory (threads and checkpointers) and streaming.

**Lab 07:** MCP (Model Context Protocol) and using MCP servers from an agent.

**Lab 08:** Middleware, observability, long-term memory and an intro to RAG.

**Lab 09:** RAG (2-step, CRAG, Self-RAG) and an intro to deep agents.

**Lab 10:** Deep agents, context engineering, subagents, multi-agent patterns, guardrails and evals.

Lab 05 was a graded lab, so it is not included. Labs 01 to 03 only have slides.

## Running the notebooks

Open a notebook in Google Colab and add your own API key in Colab Secrets. Most notebooks need `GROQ_API_KEY`. Lab 07 also needs `GITHUB_TOKEN` and Lab 08 needs `LANGSMITH_API_KEY`.

No keys are saved in this repo.