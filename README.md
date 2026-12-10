# Graph Augmented Root Cause Analysis using Local Small Language Models for Cloud incidents

An empirical research evaluation testing whether a local 4B Small Language Model (`nemotron-3-nano:4b` running via Ollama) can accurately find the root cause of cloud incidents across microservices without relying on cloud-hosted LLMs.

We evaluate across **28 real-world microservice incidents** from the **AIOpsLab** benchmark (Hotel Reservation, Social Network, and OpenTelemetry Astronomy Shop).

---

## The Core Problem & Our Approach

- **The Problem:** 
  Raw cloud telemetry dumps thousands of rows of noisy traces and logs. Small 4B models get overwhelmed, hallucinate table headers, blame innocent frontend services when backend dependencies fail, or collapse into empty answers.
- **Our Approach (Causal Graph):** 
  Instead of raw tabular dumps, we reconstruct parent-child request flows into a compact causal call graph. This gives the local model a clear map of what failed and who called who, severing cascading 500-error blame.

```mermaid
flowchart TD
    subgraph Env ["Cloud Environment (Kind Kubernetes cluster)"]
        Fault["AIOpsLab Fault Injection"] --> App["Microservices (Hotel / Social / Astronomy)"]
        App --> Traces["Raw Traces (Jaeger spans)"]
        App --> Cluster["Cluster State & Error Logs"]
    end

    subgraph Baseline ["Baseline Condition"]
        RawCSV["Raw Spans as CSV rows"]
    end

    subgraph Graph ["Graph Condition (Our Method)"]
        Parser["trace_graph_parser.py<br/>call tree · robust z-score · self-time · terminal error leaf"]
        Compactor["evidence_compactor.py<br/>compact graph evidence (~12,000 chars)"]
        Parser --> Compactor
    end

    subgraph Collector ["Shared Cluster Evidence"]
        SEC["system_evidence_collector.py<br/>pod health · endpoints · port check · events · error logs"]
    end

    Traces -->|baseline| RawCSV
    Traces -->|graph| Parser
    Cluster --> SEC

    RawCSV -->|baseline| Prompt["Same Prompt Template<br/>trace evidence + cluster evidence"]
    Compactor -->|graph| Prompt
    SEC -->|both conditions| Prompt

    subgraph Decision ["Local SLM Reasoning (one decision step)"]
        Agent["slm_agent.py + ollama_client.py"] --> SLM["nemotron-3-nano:4b via Ollama"]
        SLM --> Action["submit(['culprit_service'])"]
    end

    Prompt --> Agent
    Action --> Eval["AIOpsLab Evaluator (exact match)"]
    Eval --> CSV["evaluation_results.csv + timestamped evidence folder"]
```

---

## Final Evaluation Results (All 28 Incidents)

We compared the local model on the exact same 28 incidents under two conditions:
1. **Baseline:** Raw CSV spans and standard bounded logs.
2. **Causal Graph (Our Method):** Clean topological call graph and RPC failure mapping.

| Measure | Baseline | Graph | Change |
| :--- | :---: | :---: | :---: |
| **Exact-match accuracy (28 incidents)** | **28.6%** (8/28) | **53.6%** (15/28) | **+25.0 points (1.87×)** |
| **Astronomy Shop accuracy (11 incidents)** | **0.0%** (0/11) | **18.2%** (2/11) | **+18.2 points** |
| **Hotel Reservation accuracy (11 incidents)** | **36.4%** (4/11) | **81.8%** (9/11) | **+45.4 points (2.25×)** |
| **Social Network accuracy (6 incidents)** | **66.7%** (4/6) | **66.7%** (4/6) | **No net change** |
| **Correct blame on the true downstream cause** | **35.7%** | **78.6%** | **+42.9 points (2.2×)** |
| **Time-to-Localize Latency (TTL)** | **31.4 seconds** | **13.3 seconds** | **2.36× faster** |
| **Average output tokens produced** | **593.8** | **442.6** | **−25.5% reduction** |
| **Valid, non-empty answers given** | **50.0%** | **92.9%** | **+42.9 points** |
| **Empty or made-up answers** | **50.0%** | **7.1%** | **7× fewer** |
| **Trace Payload Compression** | raw size | **about 78–83% smaller** | **Large reduction** |

### Accuracy by Microservice Architecture

- **Hotel Reservation (11 incidents):** Baseline 36.4% (4/11) $\rightarrow$ **Graph 81.8% (9/11)**
- **Social Network (6 incidents):** Baseline 66.7% (4/6) $\rightarrow$ **Graph 66.7% (4/6)**
- **Astronomy Shop (11 incidents, 30+ pods):** Baseline 0.0% (0/11) $\rightarrow$ **Graph 18.2% (2/11)**
---

## Key Observations

1. **Reducing Cascading Upstream Blame:**
   When a backend service fails, upstream gateways naturally return HTTP `500` errors. Under the baseline condition, the model frequently attributed failures to these caller services. Providing the causal dependency graph allowed the model to trace errors to the terminal leaf, increasing true downstream attribution from **35.7% to 78.6%**.

2. **More Concise and Faster Decisions:**
   With raw telemetry, the model often produced lengthy reasoning before guessing. The structured graph context enabled faster convergence, reducing average output tokens from **593.8 to 442.6 (−25.5%)** and cutting mean decision latency from **31.4s to 13.3s**.

3. **Fewer Formatting Failures and Hallucinations:**
   Wide raw CSV tables frequently caused the 4B model to emit invalid tokens (such as `["verdict"]` or `["warning"]`) or empty submissions (`[]`). Graph-based compaction improved valid, non-empty answer formatting from **50.0% to 92.9%**.

4. **Scale Limits and Sidecar Noise:**
   While the causal graph achieved **67% to 82% accuracy** on small and medium applications (Social Network and Hotel Reservation), Social Network showed no net gain over the baseline, and performance dropped to **18.2%** on Astronomy Shop (30+ pods). In large topologies, high-frequency utility sidecars (`flagd`, `otel-collector`) generate heavy background traffic, leading the model to misattribute non-crashing faults (such as CPU stress, GC pauses or load floods) to those sidecars.

---

## Repository Structure

### Core Pipeline (`aiopslab_local_agent/`)
- **`slm_agent.py`**: The agent brain. Formats prompts, interfaces with the local model, enforces output formatting rules, and parses model decisions into valid submissions.
- **`run_case.py`**: The test runner. Orchestrates single incident evaluations, gathers telemetry, executes Baseline vs. Graph runs, and saves timestamped artifacts.
- **`system_evidence_collector.py`**: Universal cluster inspector. Checks pod health, container restarts, port misconfigurations, and extracts bounded error logs without polluting the terminal.
- **`evidence_compactor.py`**: Context summarizer. Condenses repetitive trace logs and formats the causal graph evidence to safely fit within small model context limits.
- **`ollama_client.py`**: Local model connector. Sends HTTP requests to the Ollama server and tracks prompt/completion token usage and latency.

### Causal Graph Engine (`research/trace_parser/`)
- **`trace_graph_parser.py`**: The graph builder. Converts raw OpenTelemetry/Jaeger trace dumps into structured parent-child call trees, isolates span self-time, and pinpoints terminal failure leaves.

### Evaluation Artifacts (`Evaluations/`)
- **[`final_evaluation_table.csv`](Evaluations/final_evaluation_table.csv)**: Canonical 28-incident head-to-head comparison table between Baseline and Causal Graph runs.
- **[`Evaluation_results.md`](Evaluations/Evaluation_results.md)**: Detailed report covering all 10 evaluation metrics, the per-application breakdown, and per-incident failure analysis.

---

## Getting Started & Reproduction Guide

The full setup and run instructions are in the project's **Configuration Manual**, submitted with the research report. It covers the local environment (WSL2, Docker, Kind, AIOpsLab and Ollama), the GitHub Codespace used for Astronomy Shop, and how to run each incident in the baseline and graph conditions.

This repository contains the code and evaluation results referenced in that manual:
- `aiopslab_local_agent/`: the SLM agent, evidence collector, evidence compactor and run script
- `research/trace_parser/`: the trace graph parser
- `Evaluations/`: the final 28-incident results
