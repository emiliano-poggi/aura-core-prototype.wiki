## What the Prototype Does

An experiment consists of:

1. **Surface analysis** (deterministic)
2. **Semantic analysis** (AI-assisted)
3. **Inference analysis** (AI-assisted)

Each experiment processes a narrative text and produces:
- Human-readable explanations
- Optional structured data (when explicitly provided by the model)

### Notes

* All outputs are **console-only** in v0.2
* No experiment data is persisted to disk
* Token usage, limits, and cost controls are not yet implemented
* The mock engine allows full experimentation without external services



## Usage
### Prerequisites
* Python **3.9+**
* (Optional) OpenAI API key for online LLM execution
* (Optional) Local LLM service installed, like Ollama, for offline LLM execution

### Installation v0.2
```bash
pip install git+https://github.com/emiliano-poggi/aura-core-prototype.git@v0.2
```
Verify installation:
```bash
aura --help
```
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

### Run an Experiment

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

### Cognitive Engine Selection

By default, A.U.R.A. uses a **deterministic mock cognitive engine**.

To enable a cloud OpenAI-backed cognitive engine, just set the environment variable:

```bash
export OPENAI_API_KEY="sk-..."      # Linux / macOS
# or
$env:OPENAI_API_KEY="sk-..."        # Windows (PowerShell)
```
Then run the experiment again. 

If no API key is found, A.U.R.A. automatically falls back to the mock engine.

To enable a local AI service cognitive engine, set the following data in the YAML experiment:
```yaml
llm:
  provider: local
  endpoint: <ai-local-service-endpoint>
```

For example, if you have installed Ollama in your local machine you can enable it as a cognitive engine by extending the experiment with:

```yaml
llm:
  provider: local
  endpoint: http://localhost:11434/api/generate
```

This configuration takes precedence over the mock and the OpenAI

---

## Key Design Principles

### 1. Deterministic vs Non-Deterministic Analysis

- Surface analysis is fully deterministic
- AI-based analyses are **non-deterministic by design**
- Running the same experiment multiple times may yield different results

This variability is considered **signal**, not noise.

### 2. Strict Structured Output Policy

A.U.R.A. **never infers structure from prose**.

Structured data (themes, entities, events) is accepted **only if explicitly returned** by the model in
a machine-readable form.

If structure is missing or malformed:
- the system does not fail
- the system does not guess
- the system reports “none detected”

### 3. Raw vs Parsed Cognition

For transparency, the prototype shows:

- **Raw LLM output** (unvalidated, for inspection)
- **Parsed structured data** (strict, contract-based)

This makes cognitive gaps and model limitations explicit.

## Local LLM Support (v0.2)

The prototype supports **local, offline LLMs** via HTTP.

- No external APIs required
- No usage costs
- Reference runtime: **Ollama**

The prototype treats the LLM as an external cognitive service.
Model management and execution are the user’s responsibility.