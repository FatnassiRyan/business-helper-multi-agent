
# Business Helper — Multi-Agent AI Assistant

A multi-agent AI system designed to evaluate business ideas through
specialized LLM agents, using LangGraph for workflow orchestration,
parallel execution, and Human-in-the-Loop interaction.

## Project Overview

Business Helper assists entrepreneurs in evaluating their business ideas
from multiple professional perspectives.

The system dynamically collects information from the user, determines
whether the available context is sufficient, and orchestrates four
specialized AI agents to generate a comprehensive business evaluation report.

## Key Features

- **Multi-Agent Orchestration:** Four specialized LLM agents coordinated
  through LangGraph.
- **Human-in-the-Loop:** Interactive collection of missing information
  through an LLM-driven decision loop.
- **Conditional Routing:** Dynamic workflow transitions based on the
  completeness of the collected information.
- **Fan-out/Fan-in Architecture:** Parallel execution of specialized
  agents followed by report consolidation.
- **Shared State Management:** Centralized conversation history and
  automatic merging of agent outputs using state reducers.
- **Automated Report Generation:** Synthesis of individual evaluations
  into a structured business assessment.

## System Architecture

```mermaid
flowchart TD
    A[User Business Idea] --> B[Decision Node - LLM]
    B --> C{Enough Information?}
    C -->|No| D[Human-in-the-Loop]
    D --> B
    C -->|Yes| E[Fan-out]

    E --> F[Market Analyst]
    E --> G[Legal Advisor]
    E --> H[Technical Advisor]
    E --> I[Strategist]

    F --> J[Fan-in and Report Generation]
    G --> J
    H --> J
    I --> J

    J --> K[Final Business Evaluation Report]
```

## Specialized Agents

| Agent | Responsibilities |
|---|---|
| Market Analyst | Market potential, competition, customer segmentation, and industry trends |
| Legal Advisor | Intellectual property, licensing, regulatory compliance, and legal risks |
| Technical Advisor | Technical feasibility, technology stack, scalability, and development costs |
| Strategist | Launch strategy, positioning, distribution channels, and growth opportunities |

All four agents use the same underlying LLM with specialized prompts
and a shared conversation context.

## State Management

The workflow uses a shared LangGraph state containing:

- `idea`: The original business idea.
- `messages`: Conversation history managed through the `add_messages` reducer.
- `advisor_reports`: Individual agent reports merged using `operator.or_`.
- `final_report`: Consolidated business evaluation.

State reducers enable the aggregation of parallel agent outputs
without overwriting individual reports.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| LangGraph | Multi-agent workflow orchestration |
| LangChain | LLM integration and message management |
| OpenAI GPT-4o | Reasoning and report generation |
| TypedDict & Annotated | State schema and reducer definitions |
| Jupyter Notebook | Interactive execution and experimentation |

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/business-helper-multi-agent.git
cd business-helper-multi-agent
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure the OpenAI API key

Set the `OPENAI_API_KEY` environment variable securely before
launching the notebook.

Never commit API keys or credentials to the repository.

### 5. Run the project

Open `Main.ipynb` in VS Code or Jupyter Notebook and execute
the cells sequentially.

## Example Use Case

A user proposes an AI-powered fitness application.

The assistant:

1. Collects information about the target audience, business model,
   budget, and product objectives.
2. Determines whether sufficient information is available.
3. Executes the four specialized advisors in parallel.
4. Aggregates their individual evaluations.
5. Generates a structured business evaluation report.

## Project Structure

```text
business-helper-multi-agent/
├── Main.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Limitations and Future Improvements

The current implementation is a notebook-based prototype.
Advisor evaluations rely on LLM knowledge and user-provided context
rather than external research tools.

Potential improvements include:

- Web search and external API integration.
- RAG for evidence-based market and legal research.
- Persistent memory and checkpointing.
- Structured outputs and automated evaluation.
- LangSmith tracing and observability.
- REST API and interactive frontend.
- Production deployment with Docker.

## Learning Objectives

This project explores practical AI engineering concepts:

- Multi-agent system design
- LLM orchestration
- Graph-based workflows
- Parallel agent execution
- Human-in-the-Loop interaction
- Conditional routing
- Shared state and reducers
- Prompt engineering

## Acknowledgments

Developed as part of hands-on learning in AI agent development
through the 365 Data Science curriculum.
