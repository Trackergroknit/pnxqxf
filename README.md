> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# autonomous-agentic-rag

Agentic retrieval-augmented generation (RAG) workflows involve many tunable choices, ranging from retrieval strategies to agent instructions. This notebook-based project investigates an evaluation loop that revises standard operating procedures (SOPs), tests those revisions, and compares their trade-offs through a healthcare trial-design example.

## Features

- Use LangGraph to coordinate specialist agents that produce multi-source documents under a shared SOP.
- Build knowledge stores from sources such as PubMed literature and FDA guidance.
- Assess outputs against multiple criteria, including accuracy, feasibility, and compliance.
- Leverage diagnostician and SOP architect agents to spot weaknesses and suggest revised procedures.
- Compare tested SOPs on a Pareto front, allowing a human to select among the trade-offs.

## Installation

Use a Python environment that is compatible with the dependencies listed in the notebooks. From your local project directory, run:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab nbconvert ipykernel
jupyter lab
```

On Windows, use `.venv\Scripts\activate` to activate the environment instead.

Open the workflow notebook and follow its cells for installing dependencies and configuring the environment. The workflow uses LangChain, LangGraph, Ollama for local models, and LangSmith for evaluation and tracing. Install Ollama separately, and download the models specified in the notebook before running cells that depend on models.

## Usage

Begin with an interactive run in JupyterLab. Configure the model assignments, prepare the knowledge stores, and run the specialist-agent workflow before starting the outer evolution loop. Then review the evaluation results and Pareto analysis to choose an SOP.

For a non-interactive run after setup, use Jupyter's notebook execution command. Replace the placeholder below with the actual notebook path. This is a Jupyter command, not a project-specific CLI.

```bash
NOTEBOOK="path/to/workflow.ipynb"
jupyter nbconvert \
  --to notebook \
  --execute "$NOTEBOOK" \
  --ExecutePreprocessor.timeout=-1 \
  --output run-results.ipynb
```

The command writes an executed notebook that includes cell outputs. Runtime depends on the selected models, source data, and the number of SOP trials configured in the notebook.

**Keep a human in the decision loop.** The healthcare example is an experimental workflow, not clinical advice. Review source material and generated claims before use. Do not send sensitive healthcare data to external models or tracing services without appropriate authorization.

## License

MIT. This project is based on [FareedKhan-dev/autonomous-agentic-rag](https://github.com/FareedKhan-dev/autonomous-agentic-rag). Keep the upstream copyright notice and MIT license text in copies or substantial portions of the original software.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
