# Day 7 – VS Code, Hand-offs and Owner Approval

An interactive lesson from the **AI Agents Workshop – Level 3: Multi-Agent Systems**.

This tutorial moves the Sweet Crumbs Home Bakery project from Google Colab into a real VS Code project. It then introduces a two-agent workflow in which **Sales & Support** prepares an order, the **owner approves or rejects it**, and **Operations** saves only approved orders.

## Open the tutorial

1. Download or clone this repository.
2. Keep the README and HTML tutorial in the same folder.
3. Open `Day 7 · VS Code, hand-offs and owner approval.html` in a modern web browser.

The lesson is a standalone HTML page. You do not need to install Python packages or run a server just to read the tutorial and use its browser-based exercises.

## What you'll learn

1. **From Colab to VS Code** – move from notebook cells to a project folder containing Python files, run the app from a terminal, and keep the program running when needed.
2. **Project setup, virtual environments and secrets** – create a `.venv`, install dependencies from `requirements.txt`, store API keys in `.env`, and protect secrets with `.gitignore`.
3. **When to split an agent** – recognize too many tools, conflicting rules, different permissions, human approval requirements, and testing difficulty as reasons to separate responsibilities.
4. **Hand-off through shared state** – pass a structured order from one agent to another through the graph state instead of having agents communicate directly.
5. **Checkpoints** – save graph progress so a workflow can pause and resume.
6. **Human in the loop** – decide which actions require the owner's approval before the system proceeds.
7. **`interrupt()` and resume** – pause execution, request a human decision, and continue using the saved state.
8. **The approval graph** – connect Sales & Support, owner approval, Operations, and the decline path.

## Case study: Sweet Crumbs Home Bakery

The Day 7 workflow has two specialist agents and a human approval step:

| Step | Responsibility |
|---|---|
| Sales & Support | Talks to the customer and prepares a checked draft order |
| Owner approval | Reviews the draft and chooses yes or no |
| Operations | Saves and confirms the order only after approval |
| Decline path | Sends a polite reply when the owner rejects the order |

The core business rule is: **“Nothing is saved or confirmed until I say yes.”** The approval requirement is built into the graph flow, rather than relying only on an instruction in an agent prompt.

## Example project structure

The lesson organizes the VS Code project like this:

```text
my-ai-workforce/
├── app.py              # run the application
├── graph.py            # state, nodes and edges (LangGraph)
├── tools.py            # model, menu, tools and order saving
├── requirements.txt    # project dependencies
├── .env                # API key; do not commit
├── .gitignore          # files Git must ignore
├── data/               # orders.csv and Chroma data
└── tests/
    └── tests.csv
```

## Set up the Python environment

Run these commands in the VS Code terminal from the project folder:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the project's dependencies and run the application:

```bash
pip install -r requirements.txt
python app.py
```

The lesson's example `requirements.txt` includes:

```text
langchain
langchain-groq
langgraph
chromadb
python-dotenv
pydantic
```

## Environment variables and GitHub safety

Put your model API key in a local `.env` file, for example:

```env
GROQ_API_KEY=your_api_key_here
```

Add sensitive and local-only files to `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
data/chroma/
credentials.json
```

Never commit API keys or credentials to GitHub. If a real key has already been committed, remove it from the repository history as appropriate and rotate the exposed key.

## Key concepts

- **Shared state:** a structured place where graph nodes read and write information.
- **Hand-off:** Sales & Support writes the checked `order` into the state; the next step reads it.
- **Checkpoint:** saved graph progress that supports pausing and resuming a workflow.
- **Human in the loop:** a person reviews a consequential action before the workflow continues.
- **`interrupt()` and resume:** the graph pauses for a human decision and then continues from its saved checkpoint.

## Learning outcome

By the end of Day 7, you should be able to organize a Python AI project in VS Code, manage its environment and secrets, split responsibilities between agents, pass structured data through shared state, and build a human approval checkpoint into a LangGraph workflow.

---

**Workshop:** AI Agents Workshop · Level 3 · Day 7  
**Case study:** Sweet Crumbs Home Bakery
