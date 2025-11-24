# CMBAgent Project Summary

## What It Is
CMBAgent is an autonomous multi-agent system for scientific discovery, built on AG2 (formerly AutoGen). It uses AI agents to plan, execute, and complete complex research tasks with minimal human intervention.

## Core Architecture

**Two-Phase Workflow:**
1. **Planning Phase**: Task refinement → Plan creation → Review → Approval
2. **Control Phase**: Orchestrated step-by-step execution by specialized agents

**Multi-Agent System**: 46 specialized agents working collaboratively
- Planning & Control (4): planner, plan_reviewer, plan_recorder, control
- Core Execution (3): engineer, executor, researcher
- RAG Agents (10): camb, classy, cobaya, planck, act, getdist, etc.
- Idea Generation (6): idea_maker, idea_hater, idea_saver
- Utilities (7+): admin, installer, plot_judge, plot_debugger, perplexity

## Key Capabilities

- **Code Generation**: Engineer agent writes Python code for computations/visualizations
- **Code Execution**: Executor agent runs code and captures results
- **Research & Writing**: Researcher agent conducts literature searches, writes reports
- **Domain Knowledge**: RAG agents provide specialized knowledge for cosmology tools
- **Plot Quality Assessment**: VLM integration for evaluating visualizations
- **Idea Generation**: Brainstorm and critically evaluate research ideas
- **Data Retrieval**: Fetch and process scientific datasets

## Main Entry Points

### CLI
```bash
cmbagent run        # Streamlit GUI (default)
cmbagent run --next # Next.js UI + FastAPI backend
```

### Python API
```python
import cmbagent

# Single-agent execution
cmbagent.one_shot(task="...", agent='engineer', model='gpt-4o')

# Full planning and control workflow
cmbagent.planning_and_control(task="...", max_plan_steps=3)

# Deep research with context carryover
cmbagent.deep_research(task="...")
```

## Target Domain
Primarily designed for **cosmology and CMB research** but architecture is domain-agnostic. Pre-configured with:
- Cosmology tools: CAMB, CLASS, Cobaya, GetDist
- Data sources: Planck, ACT
- Literature search and citation management
- Scientific data retrieval and analysis

## Technical Stack
- **Framework**: AG2 (AutoGen)
- **Core Package**: `/cmbagent/` (Python)
- **Web UI**: `/cmbagent-ui/` (Next.js/React/TypeScript)
- **Backend**: `/backend/` (FastAPI with WebSocket)
- **LLMs**: OpenAI, Anthropic, Google Gemini support

## Workflow Example
**User asks**: "Compare dark energy models using Planck data"

1. **Planner** breaks down into steps: data retrieval → model computation → plotting → analysis
2. **Control** orchestrates execution:
   - Data retriever fetches Planck data
   - Engineer writes Python code using CAMB/CLASS
   - Executor runs the code
   - Plot judge evaluates output quality
   - Researcher writes comparative analysis
3. **Output**: Generated code, plots, data files, and written report in organized work directory

## Context Management
Sophisticated `shared_context` dictionary maintains state across:
- Planning (plans, reviews, current step)
- Task specification (original, improved)
- Execution (attempts, codebase, results)
- Agent transitions and handoffs
- Plot evaluation and code reuse

## Agent Implementation Pattern
Each agent = Python class + YAML configuration
- Python: Inherits from `BaseAgent`, implements agent logic
- YAML: Contains instructions, description, model settings
