# Day 6: Workflows, Planning and LangGraph

**AI Agents Workshop, Level 3 Multi-agent, Session 1 of 3**
**Case study:** Sweet Crumbs Home Bakery

## What I learned
- **Workflow vs agent:** in a workflow I decide the steps in code. In an agent the model decides the steps. Good systems use a workflow on the outside and agents inside the steps that need judgement.
- **Planning techniques:** Chain-of-Thought (think step by step), ReAct (think, use a tool, observe, repeat) and Plan-and-Execute (write the whole plan first, then do it).
- **Router:** one LLM call sorts a message into order, faq or other, and the code sends it to the right path.
- **LangGraph basics:**
  - State is one shared dictionary that travels through the graph.
  - A node is a step (a Python function) that returns only the keys it changes.
  - An edge is an arrow between steps. A conditional edge picks the next step by reading the state.
- **Debugging:** I can draw the graph and stream it step by step to see exactly where a message went wrong.
- **Agents inside a workflow:** small agents with fewer tools make fewer mistakes and are easier to test.

## What I built
A router for a bakery that classifies each customer message and sends it to one of three paths:
- **FAQ agent:** answers questions using search, price and opening-hours tools.
- **Order agent:** takes orders and saves them with a demo order tool.
- **Other:** a fixed polite reply.

Built with LangGraph, LangChain, ChatGroq and ChromaDB in Google Colab.

## What I gained
I can now explain and build a LangGraph workflow: state, nodes, edges, conditional routing, drawing and streaming. I also understand how a router with focused agents is the first step toward a multi-agent system. Day 7 adds an owner-approval step and Day 8 adds a third agent and a supervisor.
