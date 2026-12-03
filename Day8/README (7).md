# Day 8 – An AI Workforce with a Supervisor

An interactive tutorial from the **AI Agents Workshop – Level 3: Multi-Agent Systems**.

This lesson uses **Sweet Crumbs Home Bakery** as a case study to explain how multiple AI agents can work together under a supervisor. It walks through the design first, then demonstrates how to coordinate agents, require owner approval for important actions, prevent runaway loops, and record each step.

## Open the tutorial

1. Download or clone this repository.
2. Keep `README.md` and the HTML tutorial in the same folder.
3. Open `Day 8 · An AI workforce with a supervisor.html` in a modern web browser.

The tutorial is a standalone HTML page. Its interactive exercises and visual explanations run in the browser; no server is required to view the lesson.

## What you'll learn

1. **Design from business problems** – identify where an owner loses time or money, then turn those pain points into clear agent roles.
2. **Role cards** – define each agent's job, tools, inputs, outputs, approval requirements, and boundaries.
3. **Shared-state contract** – define who reads and writes each state key, with one clear writer for important keys.
4. **Project structure** – organize the implementation into `tools.py`, `agents.py`, `team.py`, and `app.py`.
5. **Supervisor pattern** – use a supervisor to decide which agent should work next.
6. **Supervisor decisions** – combine deterministic code rules with model-based judgement.
7. **Loop protection** – use a recursion limit and handle `GraphRecursionError`.
8. **Logging and end-to-end flow** – trace a customer enquiry through order collection, owner approval, order processing, and invoice creation.

## Case study: Sweet Crumbs Home Bakery

The example team contains three specialist roles:

| Agent | Responsibility |
|---|---|
| Marketing | Draft promotional posts and offers for the owner |
| Sales & Support | Answer customer questions and collect complete orders |
| Operations | Save approved orders and generate invoices |

The supervisor routes work to the appropriate agent. Orders go through an owner-approval step before Operations saves them.

## Example project structure

The implementation taught in the lesson is organized like this:

```text
my-ai-workforce/
├── app.py
├── team.py
├── agents.py
├── tools.py
├── requirements.txt
├── .env
├── .gitignore
├── data/
│   ├── orders.csv
│   └── chroma/
├── team.log
└── tests/
    └── tests.csv
```

## Technologies covered

- Python
- LangChain agents and tools
- LangGraph state graphs, routing, interrupts, and checkpointing
- Pydantic structured output
- ChromaDB for persistent FAQ storage
- VS Code

The HTML lesson can be viewed without installing these Python packages. They are relevant when building and running the Python multi-agent example shown inside the tutorial.

## Run the Python example

After preparing the Python project and configuring the model provider and API key:

```bash
python app.py
```

Try the example scenarios from the lesson:

- Ask a customer question such as `Do you deliver?`
- Submit a complete bakery order and approve it.
- Submit an order and reject it.
- Enter an owner request such as `Owner: write a Diwali post for our plum cakes`.
- Inspect `team.log` to follow the supervisor's decisions and the agents' actions.

Refer to the tutorial for the full code and the expected test flow.

## Security notes

- Keep API keys and other credentials in `.env`.
- Add `.env` to `.gitignore`; never commit secrets to GitHub.
- Do not commit `team.log` if it contains customer information.
- Review generated posts, orders, and other external actions before approving them.

Example `.gitignore` entries:

```gitignore
.env
.venv/
__pycache__/
*.py[cod]
team.log
data/
```

Adjust the ignore rules if you intentionally want to version non-sensitive sample data.

## Learning outcome

By the end of Day 8, you should be able to design a small multi-agent team, define a shared-state contract, route tasks through a supervisor, include a human approval checkpoint, prevent uncontrolled loops, and inspect logs to understand what happened.

---

**Workshop:** AI Agents Workshop · Level 3 · Day 8  
**Case study:** Sweet Crumbs Home Bakery
