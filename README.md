# CheckIN

**Know where your code is, and why it's there.**

CheckIN is a multi-project developer-intelligence and project-memory workspace built with Streamlit. It records what changed in a Git repository, captures *why* it changed, scores the project's health with explainable rules, and produces a **CheckOUT** handoff document so another developer (or your future self) can pick the work up without guessing.

![CheckIN dashboard](https://github.com/user-attachments/assets/c91ae1f8-fc30-477a-a3b4-9bacc2a36774)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Technologies Used](#3-technologies-used)
4. [System Architecture](#4-system-architecture)
5. [Installation Instructions](#5-installation-instructions)
6. [Screenshots / Demo](#6-screenshots--demo)
7. [Key Features](#7-key-features)
8. [Testing](#8-testing)
9. [Limitations and Roadmap](#9-limitations-and-roadmap)

---

## 1. Project Overview

Every time a developer stops working on a project, context is lost: what was the goal, what was left unfinished, what failed, what assumptions were made. CheckIN turns each stopping point into a structured **CheckIN event** that combines:

- **Git evidence**: branch, recent commits, modified, staged and untracked files
- **Development context**: intent, assumptions, actions taken, failures, unresolved work and verification notes
- **Dependency impact**: which modules the changed files touch
- **Intelligence scores**: completion, risk, context debt, intent drift and readiness

The events are stored per project, forming a searchable **project memory**, and can be exported as a Markdown **CheckOUT** handoff.

CheckIN works with several projects at once. Every stored object and query is scoped by `project_id`. It starts in **demo mode** with three sample projects, so you can explore it before connecting a real repository.

> **Note:** The intelligence layer is rule-based (transparent heuristics), not a machine-learning or LLM model. Every score can be traced back to the evidence behind it.

---

## 2. Problem Statement

Software work is constantly interrupted by context switches, handoffs, vacations, team changes and AI-assisted coding sessions. Today the reasoning behind a change usually lives in someone's head, a chat thread, or an agent session that is never saved. This causes:

- **Lost intent:** the diff shows *what* changed but not *why*.
- **Hidden unfinished work:** half-done tasks and failed attempts are forgotten.
- **Risky handoffs:** a new developer cannot tell how ready a project is for release or transfer.
- **Scope creep:** changes drift away from the original goal without anyone noticing.
- **No project-wide visibility:** it is hard to see which of several projects needs attention first.

CheckIN addresses this by capturing context at the moment of a check-in, scoring it with explainable rules, and keeping it as persistent, searchable project memory.

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| **Python 3.10+** | Core language |
| **Streamlit** | Multipage web UI (portfolio view plus 8 project pages) |
| **Pydantic v2** | Typed data models (`Project`, `DevelopmentEvent`, `ProjectIntelligence`, `ProjectHandoff`, and others) |
| **GitPython** | Reads branch, commits, and working-tree changes from a local repository |
| **pandas** | Tabular views of changed files and dependency impact |
| **python-dotenv** | Loads configuration from `.env` |
| **Databricks SQL Connector** *(optional)* | Appends sanitised CheckIN records to a Databricks table |
| **Entire CLI** *(optional)* | Reads agent-session checkpoint history linked to Git commits |
| **JSON file storage** | Default local persistence (`data/checkin_local.json`) |
| **unittest** | Automated tests for the privacy and storage boundaries |

---

## 4. System Architecture

```
Git + Entire context + dependency evidence
        │
        ▼
  DevelopmentEvent  ──►  Storage  ──►  Intelligence  ──►  Project Memory  ──►  Streamlit UI  ──►  CheckOUT
                       (JSON / Databricks)  (rule-based scores)    (searchable history)
```

### CheckIN pipeline

When you click **CHECK IN PROJECT**, `sync_service.check_in_project` runs these steps:

1. **`git_service`** collects the branch, last commits, and changed or untracked files.
2. **`entire_service`** builds the development context (from the context form or Entire).
3. **`graph_service`** scans changed Python files for imports (heuristic dependency impact).
4. **`event_normalizer`** merges everything into one `DevelopmentEvent`.
5. **`analysis_service`** computes the intelligence scores.
6. **`databricks_service`** stores the event and analysis locally, and in Databricks if configured.
7. **`project_service`** updates the project's last check-in time.

### Project structure

```
checkin/
├── app.py                      # Portfolio dashboard (entry point)
├── pages/
│   ├── 1_Project_Overview.py   # Health metrics and next step
│   ├── 2_Development_Timeline.py
│   ├── 3_Code_Changes.py
│   ├── 4_Entire_Context.py     # Context form and Entire checkpoints
│   ├── 5_Graph_Impact.py
│   ├── 6_Project_Intelligence.py
│   ├── 7_CheckOUT.py           # Handoff generator and download
│   └── 8_Project_Memory.py     # Search past events
├── models/                     # Pydantic data models
├── services/
│   ├── git_service.py          # Git evidence
│   ├── entire_service.py       # Entire CLI integration
│   ├── graph_service.py        # Dependency and blast-radius evidence
│   ├── event_normalizer.py     # Builds DevelopmentEvent
│   ├── analysis_service.py     # Scoring rules
│   ├── privacy_service.py      # Redacts prompts and transcripts
│   ├── databricks_service.py   # Local JSON store + optional Databricks sink
│   ├── handoff_service.py      # CheckOUT Markdown
│   ├── project_service.py      # Project registry
│   └── sync_service.py         # Orchestrates a CheckIN
├── utils/                      # Config, helpers, UI styling, demo seed data
├── tests/                      # Privacy and storage tests
├── data/                       # Local JSON store (created at runtime)
├── .env.example                # Configuration template
└── requirements.txt
```

### How the scores are calculated

| Score | Rule (summary) |
|---|---|
| **Context debt** (0–100) | Adds points for a missing intent, missing assumptions or actions, each unresolved item or failure, a large change set (over 8 files), and incomplete context |
| **Risk** | Adds points per unresolved item, failure, impacted component, and Git warnings. Below 35 is Low, below 65 is Medium, otherwise High |
| **Completion** | Starts at 82, then subtracts for unresolved work, failures, and unavailable Git evidence |
| **Intent drift** | Compares keywords in the stated intent with the changed file paths: *None*, *Minor Drift* or *Significant Drift* |
| **Blast radius** | Low, Medium or High, based on the number of impacted components and dependencies |
| **Handoff / release readiness** | Derived from the scores above and the completeness of the captured context |

### Privacy

`privacy_service` strips fields such as prompts, transcripts, messages and chat history from checkpoints before storage. Each checkpoint is labelled `complete`, `partial`, `redacted` or `unavailable`, and incomplete context lowers readiness instead of being hidden.

---

## 5. Installation Instructions

### Prerequisites

- Python 3.10 or newer
- Git installed and available on your `PATH`
- *(Optional)* [Entire CLI](https://entire.io) for checkpoint history
- *(Optional)* A Databricks SQL warehouse for remote storage

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/context_flow-checkin.git
cd context_flow-checkin

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
python -m pip install -r requirements.txt

# 4. (Optional) Create your configuration file
cp .env.example .env            # Windows: copy .env.example .env

# 5. Run the app
streamlit run app.py
```

Open the URL Streamlit prints (usually `http://localhost:8501`).

### First run

The app opens in **demo mode** with three sample projects (Atlas API, Beacon Console, Legacy Bridge). To check in a real project:

1. Use the sidebar to **register a local Git repository** (enter its folder path).
2. Open **Entire Context** and fill in the intent, assumptions, actions, failures and unresolved work.
3. Click **CHECK IN PROJECT**.
4. Review the pages, then open **CheckOUT** to download the handoff.

### Configuration (`.env`)

All settings are optional. Without them, CheckIN runs fully on local storage.

| Variable | Purpose |
|---|---|
| `CHECKIN_DEMO_MODE` | Demo mode flag (default `true`) |
| `DATABRICKS_SERVER_HOSTNAME`, `DATABRICKS_HTTP_PATH`, `DATABRICKS_ACCESS_TOKEN` | Databricks connection |
| `DATABRICKS_CATALOG`, `DATABRICKS_SCHEMA` | Records are appended to `<catalog>.<schema>.checkin_records` |
| `ENTIRE_CLI_PATH` | Path to the Entire executable (default `entire`) |

Never commit your `.env` file. It is already listed in `.gitignore`.

### Using Entire checkpoints (optional)

CheckIN displays real Entire checkpoint history when Entire is installed and enabled for the repository. Checkpoints are created by Entire when an agent session is linked to a Git commit:

```bash
entire enable --agent codex
# work with your agent, then stage and commit the change
```

Saving the CheckIN context form creates a local CheckIN event, not an Entire checkpoint.

---

## 6. Screenshots / Demo

**Portfolio dashboard**

![CheckIN dashboard](https://github.com/user-attachments/assets/c91ae1f8-fc30-477a-a3b4-9bacc2a36774)

**Project overview**: completion, risk, context debt and handoff readiness, with what changed and why, unresolved work and the recommended next step. The sidebar shows the **Register project** form and the **CHECK IN PROJECT** button. (Shown with the built-in sample project, Atlas API.)

![Project overview](docs/screenshots/overview.png)

More screenshots can be added in the same way:

| Page | Screenshot |
|---|---|
| Development Timeline | `docs/screenshots/timeline.png` |
| Project Intelligence | `docs/screenshots/intelligence.png` |
| CheckOUT handoff | `docs/screenshots/checkout.png` |

**Demo video:** *add a link here (YouTube or Drive). Avoid committing large video files directly to Git.*

---

## 7. Key Features

- **Multi-project portfolio:** registers any number of local Git repositories and shows health at a glance (projects, healthy, needs attention, release-ready).
- **One-click CheckIN:** captures Git state, development context and dependency evidence into a single structured event.
- **Development timeline:** a chronological record of every CheckIN for each project.
- **Code change view:** branch, latest commit, changed files and recent commit history.
- **Entire context integration:** shows agent-session checkpoints and lets you record intent, assumptions, actions, failures and unresolved work.
- **Dependency and blast-radius view:** lists the modules touched by each change.
- **Explainable project intelligence:** completion, risk, context debt, intent drift, and handoff and release readiness, each with the evidence behind it.
- **CheckOUT handoff:** generates a Markdown handoff document you can download and share.
- **Project memory search:** search past events to recover why something was done.
- **Privacy by design:** prompts and transcripts are redacted before storage, and missing context is flagged instead of hidden.
- **Optional Databricks sink:** append sanitised records to a Databricks table for team-level storage.
- **Graceful degradation:** works with only Git and local storage when Entire or Databricks are not configured.

---

## 8. Testing

Run the tests by file:

```bash
python -m unittest tests/test_privacy_boundary.py tests/test_databricks_boundary.py
```

The suite currently covers the privacy redaction and storage boundaries.

---

## 9. Limitations and Roadmap

**Current limitations**

- Intelligence scores are heuristic rules, not AI models.
- Dependency impact currently reads Python `import` statements of changed files only.
- Local JSON storage is intended for demos and single-user use.
- Databricks is write-only: records are exported but not read back.

**Planned improvements**

- Replace the JSON store with SQLite or a proper database, and add a Databricks read path.
- Include staged changes and line counts in Git evidence.
- Compute true reverse-dependency impact, and support more languages.
- Add an LLM-assisted summary layer (for example a local model through Ollama) for diff summaries and "why was this changed?" questions.
- Add trend charts with Plotly, a pre-commit hook or GitHub Action for automatic CheckIN, PDF export, and more tests plus CI.

---

## License

Add a license of your choice (for example MIT) before publishing.
