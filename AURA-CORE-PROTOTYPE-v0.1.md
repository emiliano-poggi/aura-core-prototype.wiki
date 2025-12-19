# AURA CORE PROTOTYPE v0.1

## Usage

### Prerequisites

* Python **3.9+**
* A virtual environment is strongly recommended
* (Optional) OpenAI API key for real LLM execution

---

### Installation

Clone the repository and install the package in editable mode:

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# or
.venv\Scripts\Activate.ps1       # Windows

pip install -e .
```

Verify installation:

```bash
aura --help
```

---

### Define an Experiment

Experiments are defined via a minimal YAML configuration file.

Example: `experiments/experiment.yml`

```yaml
experiment:
  name: soc_test_001
  description: >
    First prototype experiment.
    Minimal stream of consciousness fragment.

input:
  source: file
  path: experiments/sample_soc.txt

interpretation:
  mode: structured   # structured | unstructured
```

The narrative text must be provided as a separate UTF-8 text file.

---

### Run an Experiment

From the project root:

```bash
aura run experiments/experiment.yml
```

The execution performs, in order:

1. Configuration validation
2. Narrative text loading
3. Surface analysis
4. Semantic analysis
5. Inference analysis

All results are printed to the console.

---

### Cognitive Engine Selection

By default, A.U.R.A. uses a **deterministic mock cognitive engine**.

To enable a real OpenAI-backed cognitive engine, set the environment variable:

```bash
export OPENAI_API_KEY="sk-..."      # Linux / macOS
# or
$env:OPENAI_API_KEY="sk-..."        # Windows (PowerShell)
```

Then run the experiment again:

```bash
aura run experiments/experiment.yml
```

If no API key is found, A.U.R.A. automatically falls back to the mock engine.

---

### Notes

* All outputs are **console-only** in v0.1
* No experiment data is persisted to disk
* Token usage, limits, and cost controls are not yet implemented
* The mock engine allows full experimentation without external services

