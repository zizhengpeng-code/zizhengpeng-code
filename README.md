# Hi, I'm Zizheng Peng (彭紫政)

**LLM Post-Training (SFT / DPO / GRPO / RLVR) & Agent Evaluation / Benchmarking**  
Building reproducible post-training pipelines, anti-reward-hacking RL verifiers, and statistically rigorous benchmarks for tool-using LLM agents.

> Open to **LLM Post-Training / Evaluation & Benchmark Engineering or Research** roles.  
> Contact: [`pengtzucheng@outlook.com`](mailto:pengtzucheng@outlook.com) · GitHub: [`@zizhengpeng-code`](https://github.com/zizhengpeng-code)

---

## Featured Projects

### 1. [`crosswoz-posttrain-lab`](https://github.com/zizhengpeng-code/crosswoz-posttrain-lab) — Native PyTorch Post-Training & Anti-Memorization Benchmark Lab
- **Zero-black-box PyTorch core**: Hand-written `LoRALinear` (adapter-toggle $\pi_{\text{ref}}$ for 0 extra reference-model VRAM on 16GB GPU), turn-by-turn `-100` assistant-only masking, DPO, GRPO, and **Dr. GRPO + DAPO Clip-Higher** ablations.
- **Anti-memorization evaluation**: Disjoint shifted price/phone perturbed CrossWOZ DB (`held_out_perturbed`), 4-dim deterministic anti-hallucination verifier, Wilson 95% CI, and paired McNemar significance tests.
- **Verified RTX 5080 (16GB) results (`Qwen2.5-3B-Instruct`)**: Data-centric rubric filtering + DPO cuts perturbed memorization leak from `6.1%` to **`0.0%`** and reaches **`100.0%`** zero-hallucination on standard held-out (`12.69 GB` peak VRAM), alongside 3 reproducible deliberate-failure diagnostics (250× LR explosion, 10-epoch overfitting, and GRPO Goodhart's Law reward hacking).

### 2. [`agent-eval-pipeline`](https://github.com/zizhengpeng-code/agent-eval-pipeline) — Offline RL Verifier & Isolated Blind-Eval Harness
- **Anti-reward-hacking for office-file agents**: Lightweight Python 3.9+ **OOXML AST Excel formula recalculator** (no Microsoft Excel or LibreOffice required) to catch forged cached values and hidden `#CIRC!` circular references.
- **Benchmark integrity**: Automated **Gate 1–4** validation, **SHA-256 task-package freezing** (`verify-freeze`), and out-of-repo isolated multi-model Function-Calling blind evaluation with path-escape blocking and timeout-safe trajectory archiving.

### 3. [`aspire-internal-brain`](https://github.com/zizhengpeng-code/aspire-internal-brain) — Permission-Aware Enterprise Knowledge Agent
- Multi-agent **LangGraph** RAG system enforcing **Zanzibar-style pre-retrieval RBAC authorization**, post-generation citation verification, and tamper-evident audit logging across simulated Confluence, Jira, Slack, and Google Drive corpora.
- Evaluated across 132 retrieval cases, 38 agent cases, and 22 targeted prompt-injection/privilege-escalation attacks — dual-layer defense reduced attack success rate (ASR) from **`31.8%` to `0%`**.

### 4. [`health-rumor-filter-public`](https://github.com/zizhengpeng-code/health-rumor-filter-public) — Dual-Filter Fact-Checking & Behavioral Risk Benchmark
- Decouples claim factuality from behavioral harm (e.g., medication-stopping or financial risks) with 3-tier evidence retrieval (local frozen KB + site search + web search).
- On a frozen 81-case test set with paired McNemar testing, boosted high-risk intervention recall from **`0/11` to `10/11` (`90.9%`)** and triage accuracy from **`72.8%` to `87.7%`**.

### 5. [`sea-credit-radar`](https://github.com/zizhengpeng-code/sea-credit-radar) — Southeast Asia Credit Intelligence Agent
- Automated ingestion, deduplication, structured event extraction, and SQLite cross-day event tracking (`223` candidates distilled into `14` structured events at `$0.019`/run), evaluated on `66` dev + `29` held-out cases to diagnose dev-to-held-out generalization gaps.

---

## Open-Source Contributions

- **[`dask/dask`](https://github.com/dask/dask)** — PR [`#12807`](https://github.com/dask/dask/pull/12807): *Fix cross-chunk fancy indexing with array expressions*

---

## Core Focus & Technical Stack

- **Post-Training & Alignment**: SFT, LoRA, DPO, GRPO, Dr. GRPO / DAPO, RLVR, Data-Centric Rubric Filtering, Failure Diagnostics & Training Stability
- **Evaluation & Benchmarking**: Deterministic RL Verifiers, Anti-Reward-Hacking, Anti-Memorization Perturbation, LLM-as-a-Judge Human Alignment, Paired McNemar & Wilson CI Statistical Testing, Docker Isolated Evaluation Sandboxes
- **Engineering & Data**: Python (`PyTorch`, `NumPy`, `pandas`, `SciPy`, `matplotlib`, AST/OOXML parsing), SQL, R, Docker, Git, GitHub Actions CI, LangGraph, RAG, Function Calling, SQLite, Streamlit
