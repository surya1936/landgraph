# landgraph

An AI agent application combining Python-based workflow orchestration (`main.py` and `agents/`) with a browser-based interface (`index.html`).

## About the Project

**landgraph** is structured around multi-step or graph-style agent execution on the backend and a lightweight HTML front end for interacting with it. It is a great starting point for prototyping tool-using assistants, routing tasks across specialized agents, or inspecting agent outputs in a web view.

### Key Components

- **`main.py`** — Application entry point that initializes configuration, wires up the agent workflow, and runs the service/execution loop.
- **`agents/`** — Modular agent definitions, state/graph logic, and task handlers.
- **`index.html`** — Browser UI for triggering workflows or viewing responses.
- **`requirements.txt`** — Python package dependencies required to run the backend.
- **`.env`** — Local environment configuration (API keys, model names, and runtime flags).

## Tech Stack

- **Python (58.6%)** — Core agent orchestration and backend logic
- **HTML (41.4%)** — Frontend interface

## Project Structure

```text
landgraph/
├── agents/           # Agent modules and workflow definitions
├── index.html        # Frontend UI
├── main.py           # Main entry point
├── requirements.txt  # Python dependencies
└── .env              # Local environment variables (do not commit secrets)
