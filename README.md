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

This repository contains the autonomous SLM agent, causal graph parser, and evaluation pipeline. It integrates with the upstream **[Microsoft AIOpsLab](https://github.com/microsoft/AIOpsLab)** cloud benchmark harness.

### 1. Prerequisites
- **OS:** Windows 10/11 with **WSL2 (Ubuntu)**
- **Python:** 3.11+ (inside WSL2)
- **Kubernetes:** A running local cluster (Kind / Minikube / K3s) inside WSL2 with `kubectl` and `helm` configured
- **Hardware:** Minimum 16 GB RAM for Hotel Reservation and Social Network. Astronomy Shop was run on a 16 GB GitHub Codespace, with Ollama reached through an ngrok tunnel.

---

### 2. Setting Up WSL2 on Windows
Open **PowerShell as Administrator** on Windows and install WSL2 with Ubuntu:

```powershell
wsl --install -d Ubuntu
```

Restart your machine if prompted, then open **Ubuntu (WSL2)** from the Start Menu and install base dependencies:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git python3 python3-pip python3-venv curl
```

---

### 3. Setting Up Ollama & Downloading the Model (Windows CLI)
On your **Windows** machine (PowerShell or Command Prompt), install Ollama via `winget` (or download from [ollama.com](https://ollama.com/)):

```powershell
winget install Ollama.Ollama
```

Expose Ollama so WSL2 can connect to it, then restart Ollama/your terminal and pull the `nemotron-3-nano:4b` model:

```powershell
setx OLLAMA_HOST "0.0.0.0:11434"
```

After restarting the Ollama app/terminal:

```powershell
ollama pull nemotron-3-nano:4b
ollama list
```

---

### 4. Cloning & Installing AIOpsLab + This Repository (Inside WSL2)
Inside your **Ubuntu (WSL2)** terminal, clone the upstream **Microsoft AIOpsLab** benchmark harness and this research repository:

```bash
# 1. Clone and install Microsoft AIOpsLab
cd ~
git clone --recurse-submodules https://github.com/microsoft/AIOpsLab.git
cd AIOpsLab
python3 -m venv .venv
source .venv/bin/activate
pip install -e .

# 2. Clone this evaluation repository
cd ~
git clone https://github.com/ajayanithaganesan/aiops-slm-for-cloud-rca-evaluation.git
cd aiops-slm-for-cloud-rca-evaluation
pip install requests pyyaml
```

*(Ensure your Kubernetes cluster is running and `kubectl get nodes` shows `Ready` before running an evaluation.)*

---

### 5. Reproducing an Evaluation Case (From WSL2)

Get your Windows host IP from inside WSL2 so `run_case.py` can reach Ollama running on Windows (or use `http://localhost:11434` if WSL2 mirrored networking is enabled):

```bash
export WINDOWS_HOST_IP=$(ip route show | grep -i default | awk '{ print $3}')
```

**Run under Causal Graph Mode (Our Proposed Method):**
```bash
python3 -m aiopslab_local_agent.run_case astronomy_shop_ad_service_failure-localization-1 \
    --condition graph \
    --preload-evidence \
    --model nemotron-3-nano:4b \
    --ollama-url "http://${WINDOWS_HOST_IP}:11434" \
    --max-steps 1
```

**Run under Baseline Mode (Raw Spans Control):**
```bash
python3 -m aiopslab_local_agent.run_case astronomy_shop_ad_service_failure-localization-1 \
    --condition baseline \
    --preload-evidence \
    --model nemotron-3-nano:4b \
    --ollama-url "http://${WINDOWS_HOST_IP}:11434" \
    --max-steps 1
```

Evaluation metrics, token counts, and localization decisions are automatically appended to `evaluation_results.csv`, and detailed run artifacts are saved in `research/test_evaluations/`.
