# CMBAgent Repository Structure

## Overview

CMBAgent is a multi-agent system for autonomous scientific discovery, built on AG2 (AutoGen). It uses a two-phase approach: **Planning** (strategizing task execution) and **Control** (step-by-step execution with specialized agents).

## Main Components

### 1. Core Python Package (`/cmbagent/`)

**Entry Points & Main APIs:**
- `cli.py` - Command-line interface (`cmbagent` command)
- `cmbagent.py` - Core orchestration with main APIs:
  - `one_shot()` - Single-agent execution
  - `planning_and_control()` - Full planning and control workflow
  - `deep_research()` - Advanced context carryover

**Agent Infrastructure:**
- `base_agent.py` - Base agent class with factory methods
- `hand_offs.py` - Agent transition patterns
- `functions.py` - Callable functions for agents
- `context.py` - Shared context dictionary

**Utilities:**
- `utils.py` - Configuration, paths, model configs
- `rag_utils.py` - RAG agent management
- `vlm_utils.py` - Vision-Language Model integration
- `literature.py` - Literature search and citations
- `data_retriever.py` - Scientific data retrieval

### 2. Next.js Web UI (`/cmbagent-ui/`)

**Structure:**
- React/TypeScript interface with TailwindCSS
- Key components: `TaskInput.tsx`, `ResultDisplay.tsx`, `ConsoleOutput.tsx`, `FileBrowser.tsx`
- Custom hooks: `useWebSocket.ts`, `useCredentials.ts`
- Real-time WebSocket communication

### 3. FastAPI Backend (`/backend/`)

**Files:**
- `main.py` - FastAPI app with WebSocket endpoints
- `run.py` - Server startup
- `credentials.py` - Credential validation

## Agent System

### Agent Organization (46 agents in `/cmbagent/agents/`)

**Planning & Control (9 agents):**
- `planner`, `plan_reviewer`, `plan_recorder`, `control`

**Execution (7 agents):**
- `engineer` - Generates Python code for computations/plots
- `executor` - Executes Python code
- `researcher` - Conducts research, writes reports

**RAG Agents (10 agents in `/agents/rag_agents/`):**
- `camb`, `classy`, `classy_sz`, `cobaya`, `getdist`, `act`, `planck`, `cosmocnc`, `camels`, `memory`

**Idea Generation (6 agents):**
- `idea_maker`, `idea_hater`, `idea_saver`

**Research & Content (5 agents):**
- `researcher`, `summarizer`, `session_summarizer`

**Utility (7+ agents):**
- `admin`, `terminator`, `task_improver`, `installer`, `perplexity`, `plot_judge`, `plot_debugger`

**Response Formatters:**
- Intermediary agents that parse and structure outputs (e.g., `engineer_response_formatter`)

### Agent Implementation Pattern

Each agent has:
1. **Python file** (e.g., `engineer.py`) - Inherits from `BaseAgent`
2. **YAML configuration** (e.g., `engineer.yaml`) - Instructions, description, settings

```python
class EngineerAgent(BaseAgent):
    def __init__(self, llm_config=None, **kwargs):
        agent_id = os.path.splitext(os.path.abspath(__file__))[0]
        super().__init__(llm_config=llm_config, agent_id=agent_id, **kwargs)

    def set_agent(self, **kwargs):
        super().set_assistant_agent(**kwargs)
```

## Two-Phase Workflow

### Phase 1: Planning
1. `task_improver` refines task specification
2. `planner` creates execution plan
3. `plan_reviewer` reviews plan (iterate up to `n_plan_reviews` times)
4. `plan_recorder` finalizes approved plan

### Phase 2: Control (Step-by-Step Execution)
1. `control` agent orchestrates execution
2. For each step: assign to specialized agent → execute → record results
3. Continue until completion or termination

## Key Entry Points

### CLI Commands
```bash
cmbagent run               # Launch Streamlit GUI (default)
cmbagent run --next        # Launch Next.js UI + FastAPI backend
cmbagent deploy            # Deploy to Hugging Face Spaces
```

### Python API
```python
import cmbagent

# One-shot execution
cmbagent.one_shot(
    task="Your research task",
    agent='engineer',  # or 'researcher'
    model='gpt-4o',
    work_dir='~/Desktop/cmbdir'
)

# Planning and control
cmbagent.planning_and_control(
    task="Your research task",
    max_plan_steps=3,
    n_plan_reviews=1
)

# Deep research
cmbagent.deep_research(task="Your research task")
```

## Directory Structure

```
cmbagent/
├── cmbagent/                # Core Python package
│   ├── agents/              # 46 specialized agents
│   │   └── rag_agents/      # 10 RAG agents
│   ├── apis/                # Model configurations (JSON)
│   ├── gui/                 # Streamlit application
│   └── keywords/            # Keyword taxonomies
├── cmbagent-ui/             # Next.js web interface
│   ├── app/                 # Next.js app
│   ├── components/          # React components
│   └── hooks/               # Custom hooks
├── backend/                 # FastAPI server
├── tests/                   # Test scripts (standalone)
├── docs/                    # Sphinx documentation
│   └── notebooks/           # Example notebooks
├── evals/                   # Evaluation scripts
└── plans/                   # Sample execution plans (JSON)
```

### Runtime Output Structure
```
work_dir/
├── chats/      # Conversation histories
├── codebase/   # Generated Python scripts
├── cost/       # Cost analysis logs
├── data/       # Generated data, plots, results
├── time/       # Timing reports
└── context/    # Pickled context files
```

## Context Management

The `shared_context` dictionary maintains:
- Planning state (plans, reviews, current step)
- Task information (main_task, improved_main_task)
- Execution state (attempts, codebase, hardware constraints)
- Agent transfer flags
- Plot evaluation state
- Code reuse and previous step summaries

## Key Features

1. **Response Formatters** - Intermediary agents for output structuring
2. **Context Carryover** - Sophisticated context management across steps
3. **Multi-Modal** - VLM integration for plot quality evaluation
4. **RAG Specialization** - 10 domain-specific knowledge agents
5. **Two-Phase Strategy** - Explicit planning/execution separation
6. **Cosmology Focus** - Pre-configured for CMB research but domain-agnostic
7. **Three UI Options** - Streamlit, Next.js, or Python API

## Dependencies

**Core:**
- `cmbagent_autogen` - Modified AG2 framework
- `anthropic`, `mistralai` - LLM providers
- `fastapi`, `uvicorn` - Backend server
- `streamlit` - GUI

**Optional [astro]:**
- `camb`, `astropy`, `healpy`, `emcee`

**Optional [data]:**
- `scipy`, `pandas`, `matplotlib`, `seaborn`, `plotly`
- `scikit-learn`, `xgboost`

## Codebase Size Metrics

**Total: ~20,088 lines of code**
- **Python**: 15,912 lines (79.2%)
- **TypeScript/JavaScript**: 4,176 lines (20.8%)

### Component Breakdown

| Component | Lines | Percentage | Key Files |
|-----------|-------|------------|-----------|
| **Core Python Package** | **11,879** | **59.1%** | Main orchestration, agents, utilities, GUI |
| **Next.js Web UI** | **4,176** | **20.8%** | Components, hooks, pages |
| **FastAPI Backend** | **1,321** | **6.6%** | WebSocket server, credentials |
| **Tests** | **2,169** | **10.8%** | 28 test files |
| **Documentation & Config** | **543** | **2.7%** | README, docs, configs |

### Core Python Package (11,879 lines)

**Main Orchestration (5,172 lines):**
- `cmbagent.py` - 2,688 lines (largest file - main API)
- `functions.py` - 1,477 lines (agent functions)
- `hand_offs.py` - 348 lines (agent transitions)
- `base_agent.py` - 313 lines (base agent class)
- `cli.py` - 269 lines (CLI interface)
- `context.py` - 77 lines (context management)

**Agent System (1,834 lines, 99 Python files):**
- Regular agents - 1,632 lines (88 files)
- RAG agents - 202 lines (11 files)
- Agent configs - 4,601 lines (55 YAML files)

**Utilities (3,374 lines):**
- `vlm_injections.py` - 676 lines (vision-language injections)
- `ocr.py` - 636 lines (OCR functionality)
- `vlm_utils.py` - 587 lines (VLM utilities)
- `literature.py` - 344 lines (literature search)
- `utils.py` - 310 lines (general utilities)
- `rag_utils.py` - 302 lines (RAG management)
- `arxiv_downloader.py` - 214 lines
- Other utilities - 305 lines

**GUI (Streamlit) (1,499 lines):**
- `gui/gui.py` - 1,499 lines (Streamlit application)

**Keywords (10,410 lines):**
- Scientific keyword taxonomies for cosmology research

### Next.js Web UI (4,176 lines)

**Components (3,549 lines):**
- `ResultDisplay.tsx` - 1,166 lines (largest UI component)
- `TaskInput.tsx` - 1,062 lines (task input interface)
- `FileBrowser.tsx` - 352 lines (file browsing)
- `CredentialsModal.tsx` - 323 lines (credential management)
- `ConsoleOutput.tsx` - 202 lines (console display)
- `CredentialsStatus.tsx` - 195 lines (credential status)
- Other components - 249 lines

**Hooks (297 lines):**
- `useWebSocket.ts` - 155 lines (WebSocket communication)
- `useCredentials.ts` - 142 lines (credentials state)

**Pages/App (224 lines):** Next.js routing and page components

**Configuration (106 lines):** Next.js, Tailwind, TypeScript configs

### FastAPI Backend (1,321 lines)

- `main.py` - 1,005 lines (WebSocket server, API endpoints)
- `credentials.py` - 290 lines (credential validation)
- `run.py` - 26 lines (server startup)

### Tests (2,169 lines, 28 files)

**Notable Test Files:**
- `test_engineer_run_codebase.py` - 373 lines
- `test_methodology.py` - 372 lines
- `test_smartphones.py` - 209 lines
- `test_idea_maker.py` - 145 lines
- Other 24 test files - ~1,070 lines

### Key Insights

- **Largest Single File**: `cmbagent.py` at 2,688 lines is the heart of the system
- **Most Complex UI Component**: `ResultDisplay.tsx` at 1,166 lines
- **Agent System**: 99 agent Python files + 55 YAML configs = comprehensive multi-agent architecture
- **Well-Tested**: 2,169 lines of test code (~11% of codebase)
- **Modern Stack**: Nearly 80% Python for AI/research logic, 20% TypeScript/JavaScript for web UI
- **Configuration-Driven**: 4,601 lines of YAML for agent configurations
- **Scientific Focus**: 10,410 lines of keyword taxonomies for cosmology research
