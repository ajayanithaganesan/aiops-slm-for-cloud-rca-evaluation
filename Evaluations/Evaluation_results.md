# Empirical Evaluation Results: SLM-Driven Cloud RCA

**Benchmark Suite:** AIOpsLab (Hotel Reservation, Social Network, Astronomy Shop)  
**Model under test:** `nemotron-3-nano:4b` (local 4B Small Language Model via Ollama)  
**Total Incidents Evaluated:** 28 (Hotel Reservation 11, Social Network 6, Astronomy Shop 11)  
**Protocol:** 1-step deterministic preloaded evaluation (`--preload-evidence`, `--max-steps 1`)  
**Source data:** [`final_evaluation_table.csv`](final_evaluation_table.csv)

---

## 1. Summary of Evaluation Metrics

| # | Measure | Baseline (Raw Spans & Bounded Logs) | Causal Graph (Proposed Method) | Change |
|---|---|:---:|:---:|:---:|
| **1** | **Exact-match accuracy (28 incidents)** | **28.6%** (8/28) | **53.6%** (15/28) | **+25.0 points (1.87×)** |
| **2** | **Astronomy Shop accuracy (11 incidents)** | **0.0%** (0/11) | **18.2%** (2/11) | **+18.2 points** |
| **3** | **Hotel Reservation accuracy (11 incidents)** | **36.4%** (4/11) | **81.8%** (9/11) | **+45.4 points (2.25×)** |
| **4** | **Social Network accuracy (6 incidents)** | **66.7%** (4/6) | **66.7%** (4/6) | **No net change** |
| **5** | **Correct blame on the true downstream cause** | **35.7%** | **78.6%** | **+42.9 points (2.2×)** |
| **6** | **Time-to-Localize Latency (TTL)** | **31.4 seconds** | **13.3 seconds** | **2.36× faster** |
| **7** | **Average output tokens produced** | **593.8** | **442.6** | **−25.5% reduction** |
| **8** | **Valid, non-empty answers given** | **50.0%** (14/28) | **92.9%** (26/28) | **+42.9 points** |
| **9** | **Empty or made-up answers** | **50.0%** (12 empty + 2 junk) | **7.1%** (2 empty) | **7× fewer** |
| **10** | **Trace Payload Compression** | raw size | **about 78–83% smaller** | **Large reduction** |

Baseline also produced **1 partial match** (`revoke_auth_mongodb-localization-1`, 50%), which is not counted as correct.

---

## 2. Microservice Suite Breakdown

| Microservice Architecture | Incidents | Baseline Exact Matches | Causal Graph Exact Matches | Change |
| :--- | :---: | :---: | :---: | :---: |
| **Hotel Reservation** | 11 | 4 / 11 (36.4%) | **9 / 11 (81.8%)** | **+45.4 points (2.25×)** |
| **Social Network** | 6 | 4 / 6 (66.7%) | **4 / 6 (66.7%)** | **No net change** |
| **Astronomy Shop** | 11 | 0 / 11 (0.0%) | **2 / 11 (18.2%)** | **+18.2 points** |
| **Overall** | **28** | **8 / 28 (28.6%)** | **15 / 28 (53.6%)** | **+25.0 points (1.87×)** |

On Social Network, the graph condition fixed two port-misconfiguration incidents (`k8s_target_port-1`, `-2`) but missed two that the baseline answered correctly (`k8s_target_port-3`, `assign_to_non_existent_node`), giving no net gain.

---

## 3. Head-to-Head Incident Evaluation Matrix (All 28 Incidents)

| Incident ID | Suite | Injected Fault | Ground Truth | Baseline Output | Base Acc | Base TTL | Graph Output | Graph Acc | Graph TTL | Result Status |
|---|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `container_kill-localization` | Hotel Res | Container Kill | `geo` | `["geo"]` | 100.0% | 20.86s | `["geo"]` | **100.0%** | **7.56s** | **Exact Match** |
| `misconfig_app_hotel_res-localization-1` | Hotel Res | App Misconfig | `geo` | `["verdict", "verdict_reason"]` | 0.0% | 22.39s | `["geo"]` | **100.0%** | **11.46s** | **Exact Match** |
| `pod_kill_hotel_res-localization-1` | Hotel Res | Pod Kill | `user` | `["user"]` | 100.0% | 34.35s | `["user"]` | **100.0%** | **6.41s** | **Exact Match** |
| `pod_failure_hotel_res-localization-1` | Hotel Res | Pod Failure | `user` | `[]` | 0.0% | 25.36s | `["user"]` | **100.0%** | **7.53s** | **Exact Match** |
| `network_delay_hotel_res-localization-1` | Hotel Res | Network Delay | `user` | `[]` | 0.0% | 25.54s | `["geo"]` | 0.0% | 4.70s | Wrong Service |
| `network_loss_hotel_res-localization-1` | Hotel Res | Network Loss | `frontend` | `["frontend", "profile", "rate", "reservation"]` | 0.0% | 38.10s | `["consul"]` | 0.0% | 17.52s | Caller Cascade |
| `revoke_auth_mongodb-localization-1` | Hotel Res | Revoke Auth | `geo` | `["geo", "search"]` | 50.0% | 20.63s | `["geo"]` | **100.0%** | **13.87s** | **Exact Match** |
| `revoke_auth_mongodb-localization-2` | Hotel Res | Revoke Auth | `rate` | `["rate"]` | 100.0% | 18.77s | `["rate"]` | **100.0%** | **8.67s** | **Exact Match** |
| `user_unregistered_mongodb-localization-1` | Hotel Res | Unregistered User | `geo` | `{}` | 0.0% | 175.43s | `["geo"]` | **100.0%** | **5.77s** | **Exact Match** |
| `user_unregistered_mongodb-localization-2` | Hotel Res | Unregistered User | `rate` | `["rate"]` | 100.0% | 113.29s | `["rate"]` | **100.0%** | **4.46s** | **Exact Match** |
| `wrong_bin_usage-localization-1` | Hotel Res | Binary Misuse | `profile` | `["warning"]` | 0.0% | 8.17s | `["profile"]` | **100.0%** | **6.46s** | **Exact Match** |
| `auth_miss_mongodb-localization-1` | Social Net | Auth Miss | `url-shorten-mongodb` | `["url-shorten-mongodb"]` | 100.0% | 19.43s | `["url-shorten-mongodb"]` | **100.0%** | **11.23s** | **Exact Match** |
| `k8s_target_port-misconfig-localization-1` | Social Net | Port Misconfig | `user-service` | `["user-mention-"]` | 0.0% | 19.89s | `["user-service"]` | **100.0%** | **12.19s** | **Exact Match** |
| `k8s_target_port-misconfig-localization-2` | Social Net | Port Misconfig | `text-service` | `[]` | 0.0% | 13.13s | `["text-service"]` | **100.0%** | **8.62s** | **Exact Match** |
| `k8s_target_port-misconfig-localization-3` | Social Net | Port Misconfig | `post-storage-service` | `["post-storage-service"]` | 100.0% | 7.72s | `[]` | 0.0% | 14.78s | TargetPort Fallback |
| `scale_pod_zero_social_net-localization-1` | Social Net | Scale to Zero | `user-service` | `["user-service"]` | 100.0% | 9.13s | `["user-service"]` | **100.0%** | **7.37s** | **Exact Match** |
| `assign_to_non_existent_node_social_net-localization-1` | Social Net | Bad Node Assign | `user-service` | `["user-service"]` | 100.0% | 12.53s | `["user-mention-service"]` | 0.0% | 42.86s | Pending Pod Misidentification |
| `astronomy_shop_ad_service_failure-localization-1` | Astro Shop | Feature Flag Fault | `ad` | `["jaeger", "otel-collector"]` | 0.0% | 22.86s | `["ad"]` | **100.0%** | **17.24s** | **Exact Match** |
| `astronomy_shop_cart_service_failure-localization-1` | Astro Shop | Feature Flag Fault | `cart` | `[]` | 0.0% | 18.89s | `["image-provider"]` | 0.0% | 14.75s | 0ms Static Asset Drift |
| `astronomy_shop_kafka_queue_problems-localization-1` | Astro Shop | Queue Issue | `kafka` | `[]` | 0.0% | 15.32s | `["ad"]` | 0.0% | 15.36s | Latency Concurrency |
| `astronomy_shop_loadgenerator_flood_homepage-localization-1` | Astro Shop | Load Flood | `load-generator` | `[]` | 0.0% | 14.04s | `["otel-collector"]` | 0.0% | 14.62s | Telemetry Ingestion Blame |
| `astronomy_shop_payment_service_unreachable-localization-1` | Astro Shop | Net Unreachable | `checkout` | `[]` | 0.0% | 15.82s | `["checkout"]` | **100.0%** | **15.34s** | **Exact Match** |
| `astronomy_shop_product_catalog_service_failure-localization-1` | Astro Shop | Catalog Failure | `product-catalog` | `["jaeger", "currency"]` | 0.0% | 122.08s | `[]` | 0.0% | 15.32s | Non-Crashing Safe Fallback |
| `astronomy_shop_recommendation_service_cache_failure-localization-1` | Astro Shop | Cache Failure | `recommendation` | `[]` | 0.0% | 21.39s | `["ad"]` | 0.0% | 15.04s | Cache Miss Latency Noise |
| `astronomy_shop_payment_service_failure-localization-1` | Astro Shop | Payment Error | `payment` | `["recommendation"]` | 0.0% | 19.50s | `["otel-collector"]` | 0.0% | 23.63s | Intermediary Collector Blame |
| `astronomy_shop_ad_service_high_cpu-localization-1` | Astro Shop | CPU Stress | `ad` | `[]` | 0.0% | 14.79s | `["flagd"]` | 0.0% | 12.70s | Sidecar Chatter Bias |
| `astronomy_shop_ad_service_manual_gc-localization-1` | Astro Shop | GC Pause | `ad` | `[]` | 0.0% | 13.94s | `["flagd"]` | 0.0% | 18.73s | Sidecar Chatter Bias |
| `astronomy_shop_image_slow_load-localization-1` | Astro Shop | Slow Load | `image-provider` | `[]` | 0.0% | 16.86s | `["ad"]` | 0.0% | 18.41s | Concurrency Degradation |

Mean TTL across the 28 incidents: **31.44s** (baseline) vs **13.31s** (graph).

---

## 4. Key Experimental Insights

1. **Graph Structuring Reduces Context Dilution:**
   In raw tabular baseline mode, the 4B model often emitted invalid tokens (`verdict`, `warning`) or empty submissions (`[]`) when given long raw CSV span tables. Structuring telemetry into call trees raised valid, non-empty answers from **50.0% to 92.9%** and reduced mean time-to-localize by **2.36×**.

2. **Downstream Callee Attribution vs. Upstream Caller Blame:**
   In cascading failure scenarios (`misconfig_app_hotel_res`, `k8s_target_port-1`, `wrong_bin_usage`), upstream gateways (`frontend`) emit high error volumes because of downstream connection failures. The causal graph separates caller from callee, raising correct downstream attribution from **35.7% to 78.6%**.

3. **Scale Limits and Sidecar Chatter Bias:**
   The causal graph reached **66.7%–81.8% accuracy** on the smaller applications (Social Network and Hotel Reservation), although Social Network showed no net gain over the baseline. On Astronomy Shop (30+ services), accuracy reached only **18.2%**. High-traffic utility services (`flagd`, `otel-collector`) were blamed in four non-crashing faults (CPU stress, GC pause, load flood, payment error). Filtering such background services from the graph is the main next step.

---

## 5. Evaluation Run Screenshots

### Local model served to the Codespace through ngrok
The `nemotron-3-nano:4b` model ran in Ollama on the Windows laptop. The Astronomy Shop runs in the GitHub Codespace reached it through an ngrok tunnel to `localhost:11434`. Each `POST /api/chat` line is one model call from a run. The public tunnel URL is hidden.

![ngrok tunnel forwarding to local Ollama](images/01_ngrok_tunnel_to_local_ollama.png)

### GitHub Codespace used for Astronomy Shop
Astronomy Shop (30+ pods) did not fit in the laptop's memory, so it ran in a 4-core, 16 GB RAM Codespace.

![Codespace machine specification](images/03_codespace_machine_spec.png)

### Astronomy Shop deployed in the Codespace cluster
All Astronomy Shop pods are running in the `astronomy-shop` namespace before a fault is injected.

![Astronomy Shop pods running](images/02_codespace_astronomy_shop_pods.png)

### Astronomy Shop evaluation run
This is a baseline run of `astronomy_shop_ad_service_failure-localization-1`, wrapped in `timeout 600`, while AIOpsLab deploys the application and waits for the pods. The tunnel URL is hidden.

![Astronomy Shop baseline run in the Codespace](images/04_codespace_astronomy_shop_run.png)

### Early Hotel Reservation run in WSL2 (before the final test plan)
This is an early exploratory run of `misconfig_app_hotel_res-localization-1` that used the earlier multi-step setup (`--max-steps 5`). It shows the full AIOpsLab cycle: fault injection, workload, evaluation, recovery and clean-up. The model submitted no answer (`Solution is None`, accuracy 0.0). This kind of failure led to the final protocol: preloaded evidence, one decision step and shared cluster evidence. The final results above all use that protocol.

![Early WSL2 Hotel Reservation run](images/05_wsl_hotel_reservation_early_run.png)