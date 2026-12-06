<div align="center">

# Awesome Agent Compression

### *From Compression Motivation to Evaluation: A Five-Axis Framework for LLM Agent Compression*

**📄 [Paper](#citation) (coming soon)**&nbsp;|&nbsp;**🧭 [Taxonomy](#overview)**&nbsp;|&nbsp;**📚 [BibTeX](references.bib)**&nbsp;|&nbsp;**🗂️ [Data](data/)**&nbsp;|&nbsp;**➕ [Submit a Paper](https://github.com/kweavr/awesome-agent-compression/issues/new)**

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re) [![Papers](https://img.shields.io/badge/Papers-149-4E6E91?style=flat-square)](#table-of-contents) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md) [![Stars](https://img.shields.io/github/stars/kweavr/awesome-agent-compression?style=flat-square&logo=github&color=E3B341)](https://github.com/kweavr/awesome-agent-compression/stargazers) [![Last Commit](https://img.shields.io/github/last-commit/kweavr/awesome-agent-compression?style=flat-square&color=548074)](https://github.com/kweavr/awesome-agent-compression/commits/main) [![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](LICENSE)

</div>

A curated list of papers on **compressing the information that LLM agents carry forward** — instructions, trajectories, tool outputs, retrieved evidence, memories and skills, perceptual observations, model-side state, and inter-agent messages. Every method is coded along the **five axes** of our survey: **Why** (the claimed benefit), **What** (the information object), **How** (the transformation), **Who** (the decision authority), and **When** (the trigger and lifecycle phase).

```mermaid
flowchart LR
    P["Producer<br/>(user · tool · env · agent)"] --> C{{"Compressor<br/>z̃ = C(z; q, u, b)"}}
    C --> X["Active context"]
    C --> AR["Archive / memory"]
    C --> CH["Channel to another agent"]
    AR -. "retrieve / decode" .-> X
    CH -. "receive" .-> X
    X --> CO["Consumer<br/>(policy π)"]
```

<sub><b>Information flow in agent compression.</b> At an intervention the compressor acts on an object <i>z</i> drawn from the system state under budget <i>b</i>. <b>What</b> identifies <i>z</i>, <b>How</b> describes <i>C</i>, <b>Who</b> and <b>When</b> locate its control and timing, and <b>Why</b> determines the baseline and outcome needed to evaluate it.</sub>

## 🔥 News

* **[2026.12.06]** Repository released with **136 methods** indexed by the five-axis taxonomy, plus surveys, analyses, and an evaluation guide.

## Overview

The same operation — say, summarizing history — can solve three different problems: let a run continue that would otherwise stop, make a feasible run cheaper, or remove information that harms decisions. Those outcomes call for **different comparisons**. The five axes describe *what an intervention does* separately from *the claim it serves*, so one method can be evaluated under several budgets without receiving a single permanent label.

<div align="center">

| Axis | Question | Categories |
|:---:|:---|:---|
| 🎯 **Why** | Which operational benefit is claimed? | **F** feasibility under a hard limit · **C** complete-run cost · **I** reduced interference · **U** unresolved |
| 📦 **What** | Which information object, in its role for the next consumer? | Initial Input · Working Trajectory · External Evidence & Tool Output · Persistent Memory & Skills · Perceptual Observation · Model-Side State · Inter-Agent Communication |
| 🛠️ **How** | Which transformation and access path? | Selection & Pruning · Rewriting & Synthesis · Encoding & Modality Change · Structure & State Organization · Offload & Recovery · Control Policies & Hybrid Methods |
| 🧑‍⚖️ **Who** | Which component decides whether, when, or what to compress? | System rule · Separate controller · Task agent · Memory manager · Model component · Compressor / retriever · Sending or receiving agent |
| ⏱️ **When** | Which lifecycle phase and trigger? | Before the run · Model execution · During the run · Per call / retrieval · Between runs · Memory update · Communication hand-off |

</div>

**Why-conditioned evaluation.** The claimed benefit, not the output length, decides the baseline and the primary outcome:

| Why | Baseline gate | Primary estimand | Minimum comparison | Insufficient proxy |
|:---:|:---|:---|:---|:---|
| **Feasibility** | Uncompressed run breaches a documented hard limit | Complete-task success over *all* assigned tasks at that limit | Same task and limit, with an uncompressed baseline and a simple budget-matched selector | Token ratio or one extra turn |
| **Cost** | Uncompressed run completes within constraints | Task quality and full-run resources across all tasks | Pair by task and model; include failures and charge compression, retrieval, retries, and preparation | Prompt-token savings, or cost among successes only |
| **Interference** | Uncompressed content fits, but its quality may impair action | Change in action and task utility due to content selection | Feasible full-context and matched-format controls; manipulate relevance, staleness, or conflict | Accuracy against an overflowing baseline |

**Machine-readable index.**

* [`data/methods.csv`](data/methods.csv) — every indexed method with its five-axis codes, venue, and arXiv ID.
* [`references.bib`](references.bib) — BibTeX for every paper in this list.

## Table of Contents

- 📚 [1. Surveys & Position Papers](#1-surveys--position-papers)
- 📥 [2. Initial Input Compression](#2-initial-input-compression)
  - [2.1 Selection & Pruning](#21-selection--pruning)
  - [2.2 Rewriting & Synthesis](#22-rewriting--synthesis)
  - [2.3 Encoding & Modality Change](#23-encoding--modality-change)
  - [2.4 Structure & State Organization](#24-structure--state-organization)
  - [2.5 Offload & Recovery](#25-offload--recovery)
- 🧭 [3. Working Trajectory Compression](#3-working-trajectory-compression)
  - [3.1 Selection & Pruning](#31-selection--pruning)
  - [3.2 Rewriting & Synthesis](#32-rewriting--synthesis)
  - [3.3 Encoding & Modality Change](#33-encoding--modality-change)
  - [3.4 Structure & State Organization](#34-structure--state-organization)
  - [3.5 Offload & Recovery](#35-offload--recovery)
  - [3.6 Control Policies & Hybrid Methods](#36-control-policies--hybrid-methods)
- 🔎 [4. External Evidence & Tool Output Compression](#4-external-evidence--tool-output-compression)
  - [4.1 Selection & Pruning](#41-selection--pruning)
  - [4.2 Rewriting & Synthesis](#42-rewriting--synthesis)
  - [4.3 Encoding & Modality Change](#43-encoding--modality-change)
  - [4.4 Structure & State Organization](#44-structure--state-organization)
  - [4.5 Offload & Recovery](#45-offload--recovery)
  - [4.6 Control Policies & Hybrid Methods](#46-control-policies--hybrid-methods)
- 🧠 [5. Persistent Memory & Skills Compression](#5-persistent-memory--skills-compression)
  - [5.1 Selection & Pruning](#51-selection--pruning)
  - [5.2 Rewriting & Synthesis](#52-rewriting--synthesis)
  - [5.3 Encoding & Modality Change](#53-encoding--modality-change)
  - [5.4 Structure & State Organization](#54-structure--state-organization)
  - [5.5 Offload & Recovery](#55-offload--recovery)
  - [5.6 Control Policies & Hybrid Methods](#56-control-policies--hybrid-methods)
- 👁️ [6. Perceptual Observation Compression](#6-perceptual-observation-compression)
  - [6.1 Selection & Pruning](#61-selection--pruning)
  - [6.2 Encoding & Modality Change](#62-encoding--modality-change)
  - [6.3 Structure & State Organization](#63-structure--state-organization)
- ⚙️ [7. Model-Side State Compression](#7-model-side-state-compression)
  - [7.1 Selection & Pruning](#71-selection--pruning)
  - [7.2 Encoding & Modality Change](#72-encoding--modality-change)
  - [7.3 Structure & State Organization](#73-structure--state-organization)
- 🤝 [8. Inter-Agent Communication Compression](#8-inter-agent-communication-compression)
  - [8.1 Selection & Pruning](#81-selection--pruning)
  - [8.2 Encoding & Modality Change](#82-encoding--modality-change)
  - [8.3 Structure & State Organization](#83-structure--state-organization)
  - [8.4 Control Policies & Hybrid Methods](#84-control-policies--hybrid-methods)
- 📏 [9. Evaluation, Analysis & Benchmarks](#9-evaluation-analysis--benchmarks)
- 🗺️ [10. Axis Maps: Who & When](#10-axis-maps-who--when)
- 🚀 [11. Applications & Open Problems](#11-applications--open-problems)
- 📝 [Citation](#citation)
- 🤝 [Contributing](#contributing)

---

## 1. Surveys & Position Papers

Surveys that delimit the scope of agent compression and adjacent memory, search-agent, and rate–distortion perspectives.

* **Context Compression Survey** (2026), *"Context Compression for LLM Agents: A Survey of Methods, Failure Modes, and Evaluation"*. ![EMNLP 2026](https://img.shields.io/badge/EMNLP%202026-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=Context+Compression+for+LLM+Agents%3A+A+Survey+of+Methods%2C+Failure+Modes%2C+and+Evaluation) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1-L6)
* **Memory in the Age of AI Agents** (2025), *"Memory in the Age of AI Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.13564-b31b1b.svg)](https://arxiv.org/abs/2512.13564) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L8-L14)
* **Memory-Centric Compression Survey** (2026), *"From Long Context to Selective Memory: A Survey of Memory-Centric Compression for Large Language Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2610.21165-b31b1b.svg)](https://arxiv.org/abs/2610.21165) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L16-L22)
* **Rate–Distortion Compaction** (2026), *"What to Keep, What to Forget: A Rate–Distortion View of Memory Compaction in LLMs and Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.08032-b31b1b.svg)](https://arxiv.org/abs/2607.08032) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L24-L30)
* **Search Agent Survey** (2026), *"A Survey of Large Language Model-based Search Agents"*. ![ACL 2026](https://img.shields.io/badge/ACL%202026-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=A+Survey+of+Large+Language+Model-based+Search+Agents) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L32-L37)

---

## 2. Initial Input Compression

Instructions, demonstrations, and task material compressed before the first call. *Preserve:* constraints, exceptions, and output format. (26 methods)

### 2.1 Selection & Pruning

* **DietCode** (2022), *"Diet Code Is Healthy: Simplifying Programs for Pre-trained Models of Code"*. ![ESEC/FSE 2022](https://img.shields.io/badge/ESEC--FSE%202022-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2206.14390-b31b1b.svg)](https://arxiv.org/abs/2206.14390) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L104-L111)<br><sub>**Why** Cost · **What** code input · **How** attention selection · **Who** compressor · **When** pre-run</sub>
* **LLMLingua** (2023), *"LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models"*. ![EMNLP 2023](https://img.shields.io/badge/EMNLP%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2310.05736-b31b1b.svg)](https://arxiv.org/abs/2310.05736) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L113-L120)<br><sub>**Why** Cost · **What** input · **How** token selection · **Who** compressor · **When** pre-run</sub>
* **Selective Context** (2023), *"Compressing Context to Enhance Inference Efficiency of Large Language Models"*. ![EMNLP 2023](https://img.shields.io/badge/EMNLP%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2310.06201-b31b1b.svg)](https://arxiv.org/abs/2310.06201) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L122-L129)<br><sub>**Why** Cost · **What** input · **How** self-information pruning · **Who** compressor · **When** pre-run</sub>
* **LLMLingua-2** (2024), *"LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression"*. ![ACL Findings 2024](https://img.shields.io/badge/ACL%20Findings%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2403.12968-b31b1b.svg)](https://arxiv.org/abs/2403.12968) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L131-L138)<br><sub>**Why** Cost · **What** input · **How** extractive selection · **Who** compressor · **When** pre-run</sub>
* **SlimCode** (2024), *"Natural Is The Best: Model-Agnostic Code Simplification for Pre-trained Large Language Models"*. ![FSE 2024](https://img.shields.io/badge/FSE%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2405.11196-b31b1b.svg)](https://arxiv.org/abs/2405.11196) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L140-L147)<br><sub>**Why** Cost · **What** code input · **How** category pruning · **Who** system · **When** pre-run</sub>
* **DAC** (2025), *"DAC: A Dynamic Attention-aware Approach for Task-Agnostic Prompt Compression"*. ![ACL 2025](https://img.shields.io/badge/ACL%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2507.11942-b31b1b.svg)](https://arxiv.org/abs/2507.11942) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L149-L156)<br><sub>**Why** Cost · **What** input · **How** attention / entropy pruning · **Who** compressor · **When** pre-run</sub>
* **LLM-DCP** (2025), *"Dynamic Compressing Prompts for Efficient Inference of Large Language Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2504.11004-b31b1b.svg)](https://arxiv.org/abs/2504.11004) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L158-L164)<br><sub>**Why** Cost · **What** input · **How** RL-guided token removal · **Who** model component · **When** pre-run</sub>
* **LongCodeZip** (2025), *"LongCodeZip: Compress Long Context for Code Language Models"*. ![ASE 2025](https://img.shields.io/badge/ASE%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2510.00446-b31b1b.svg)](https://arxiv.org/abs/2510.00446) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L166-L173)<br><sub>**Why** Cost / Interference · **What** code input · **How** code selection · **Who** compressor · **When** pre-run</sub>
* **ProCut** (2025), *"ProCut: LLM Prompt Compression via Attribution Estimation"*. ![EMNLP Industry 2025](https://img.shields.io/badge/EMNLP%20Industry%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2508.02053-b31b1b.svg)](https://arxiv.org/abs/2508.02053) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L175-L182)<br><sub>**Why** Cost · **What** input · **How** attribution pruning · **Who** compressor · **When** pre-run</sub>

### 2.2 Rewriting & Synthesis

* **AutoCompressors** (2023), *"Adapting Language Models to Compress Contexts"*. ![EMNLP 2023](https://img.shields.io/badge/EMNLP%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2305.14788-b31b1b.svg)](https://arxiv.org/abs/2305.14788) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L184-L191)<br><sub>**Why** Cost · **What** input · **How** summary vectors · **Who** model component · **When** pre-run</sub>
* **Style-Compress** (2024), *"Style-Compress: An LLM-Based Prompt Compression Framework Considering Task-Specific Styles"*. ![EMNLP Findings 2024](https://img.shields.io/badge/EMNLP%20Findings%202024-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=Style-Compress%3A+An+LLM-Based+Prompt+Compression+Framework+Considering+Task-Specific+Styles) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L193-L198)<br><sub>**Why** Cost · **What** input · **How** style-guided rewrite · **Who** compressor · **When** pre-run</sub>

### 2.3 Encoding & Modality Change

* **Gist Tokens** (2023), *"Learning to Compress Prompts with Gist Tokens"*. ![NeurIPS 2023](https://img.shields.io/badge/NeurIPS%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2304.08467-b31b1b.svg)](https://arxiv.org/abs/2304.08467) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L200-L207)<br><sub>**Why** Cost · **What** input · **How** learned gist tokens · **Who** model component · **When** pre-run</sub>
* **ICAE** (2023), *"In-context Autoencoder for Context Compression in a Large Language Model"*. [![arXiv](https://img.shields.io/badge/arXiv-2307.06945-b31b1b.svg)](https://arxiv.org/abs/2307.06945) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L209-L215)<br><sub>**Why** Feasibility / Cost · **What** input · **How** latent memory slots · **Who** model component · **When** pre-run</sub>
* **Dodo** (2024), *"Dodo: Dynamic Contextual Compression for Decoder-only LMs"*. ![ACL 2024](https://img.shields.io/badge/ACL%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2310.02409-b31b1b.svg)](https://arxiv.org/abs/2310.02409) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L217-L224)<br><sub>**Why** Cost · **What** input · **How** dynamic hidden states · **Who** model component · **When** inference</sub>
* **500xCompressor** (2025), *"500xCompressor: Generalized Prompt Compression for Large Language Models"*. ![ACL 2025](https://img.shields.io/badge/ACL%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2408.03094-b31b1b.svg)](https://arxiv.org/abs/2408.03094) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L226-L233)<br><sub>**Why** Cost · **What** input · **How** learned latent tokens · **Who** model component · **When** pre-run</sub>
* **Activation Beacon** (2025), *"Long Context Compression with Activation Beacon"*. ![ICLR 2025](https://img.shields.io/badge/ICLR%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2401.03462-b31b1b.svg)](https://arxiv.org/abs/2401.03462) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L235-L242)<br><sub>**Why** Cost · **What** input · **How** compressed activations · **Who** model component · **When** inference</sub>
* **PCC** (2025), *"Pretraining Context Compressor for Large Language Models with Embedding-Based Memory"*. ![ACL 2025](https://img.shields.io/badge/ACL%202025-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=Pretraining+Context+Compressor+for+Large+Language+Models+with+Embedding-Based+Memory) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L244-L249)<br><sub>**Why** Cost · **What** long input · **How** embedding memory · **Who** model component · **When** pre-run</sub>
* **Activation Aggregation** (2026), *"Prompt Compression via Activation Aggregation"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.08399-b31b1b.svg)](https://arxiv.org/abs/2607.08399) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L251-L257)<br><sub>**Why** Cost · **What** input · **How** activation vector · **Who** model component · **When** pre-run</sub>
* **CoMem** (2026), *"Beyond Compressing Everything: Contrastive Memory Learning for Selective Context Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2611.16384-b31b1b.svg)](https://arxiv.org/abs/2611.16384) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L259-L265)<br><sub>**Why** Cost / Interference · **What** document context · **How** query-guided latent slots · **Who** model component · **When** pre-run</sub>
* **Glyph** (2026), *"Glyph: Scaling Context Windows via Visual-Text Compression"*. ![ACL 2026](https://img.shields.io/badge/ACL%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2510.17800-b31b1b.svg)](https://arxiv.org/abs/2510.17800) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L267-L274)<br><sub>**Why** Feasibility / Cost · **What** text input · **How** rendered visual pages · **Who** model component · **When** pre-run</sub>
* **Progressive Cramming** (2026), *"Progressive Cramming: Reliable Token Compression and What It Reveals"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.21231-b31b1b.svg)](https://arxiv.org/abs/2607.21231) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L276-L282)<br><sub>**Why** Interference · **What** input prefix · **How** learned embedding · **Who** model component · **When** pre-run</sub>
* **RAM** (2026), *"Read As Human: Compressing Context via Parallelizable Close Reading and Skimming"*. ![ACL 2026](https://img.shields.io/badge/ACL%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2602.01840-b31b1b.svg)](https://arxiv.org/abs/2602.01840) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L284-L291)<br><sub>**Why** Cost · **What** long input · **How** text / latent hybrid · **Who** model component · **When** pre-run</sub>

### 2.4 Structure & State Organization

* **GMSA** (2025), *"GMSA: Enhancing Context Compression via Group Merging and Layer Semantic Alignment"*. [![arXiv](https://img.shields.io/badge/arXiv-2505.12215-b31b1b.svg)](https://arxiv.org/abs/2505.12215) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L293-L299)<br><sub>**Why** Cost · **What** text context · **How** group merging / soft tokens · **Who** model component · **When** pre-run</sub>
* **Commitment codec** (2026), *"Compress the Context, Keep the Commitments: A Formal Framework for Verifiable LLM Context Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2605.17304-b31b1b.svg)](https://arxiv.org/abs/2605.17304) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L301-L307)<br><sub>**Why** Interference · **What** prompt / dialogue history · **How** typed commitments · **Who** controller · **When** compression time</sub>
* **Linguistic rules** (2026), *"Every Time I Hire a Linguist, Inference Costs Go Down: On Linguistic Rules as Effective Prompt Compressors"*. ![EMNLP 2026](https://img.shields.io/badge/EMNLP%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2607.25335-b31b1b.svg)](https://arxiv.org/abs/2607.25335) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L309-L316)<br><sub>**Why** Cost · **What** input · **How** deterministic text rules · **Who** system · **When** pre-run</sub>

### 2.5 Offload & Recovery

* **LycheeMemory** (2026), *"Dynamic Long Context Reasoning over Compressed Memory via End-to-End Reinforcement Learning"*. ![ACL 2026](https://img.shields.io/badge/ACL%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2602.08382-b31b1b.svg)](https://arxiv.org/abs/2602.08382) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L318-L325)<br><sub>**Why** Cost · **What** long input · **How** compressed blocks / recall · **Who** model component · **When** online</sub>

---

## 3. Working Trajectory Compression

Actions, observations, reasoning state, and open plans carried through the current run. *Preserve:* temporal order, open goals, and tool-state references. (38 methods)

### 3.1 Selection & Pruning

* **PAACE** (2025), *"PAACE: A Plan-Aware Automated Agent Context Engineering Framework"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.16970-b31b1b.svg)](https://arxiv.org/abs/2512.16970) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L327-L333)<br><sub>**Why** Cost / Interference · **What** trajectory · **How** plan-aware selection · **Who** controller · **When** online</sub>
* **TokenSkip** (2025), *"TokenSkip: Controllable Chain-of-Thought Compression in LLMs"*. [![arXiv](https://img.shields.io/badge/arXiv-2502.12067-b31b1b.svg)](https://arxiv.org/abs/2502.12067) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L335-L341)<br><sub>**Why** Cost · **What** reasoning · **How** token skipping · **Who** model component · **When** decode</sub>
* **Agent-Omit** (2026), *"Agent-Omit: Adaptive Context Omission for Efficient LLM Agents"*. ![ICML 2026](https://img.shields.io/badge/ICML%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2602.04284-b31b1b.svg)](https://arxiv.org/abs/2602.04284) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L343-L350)<br><sub>**Why** Cost · **What** reasoning / observations · **How** adaptive omission · **Who** model component · **When** online</sub>
* **AgentDiet** (2026), *"Reducing Cost of LLM Agents with Trajectory Reduction"*. ![FSE 2026](https://img.shields.io/badge/FSE%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2509.23586-b31b1b.svg)](https://arxiv.org/abs/2509.23586) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L352-L359)<br><sub>**Why** Cost · **What** trajectory · **How** waste removal · **Who** system · **When** online</sub>
* **AttnCompress** (2026), *"AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2609.08318-b31b1b.svg)](https://arxiv.org/abs/2609.08318) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L361-L367)<br><sub>**Why** Cost / Interference · **What** code trajectory · **How** attention-guided selection · **Who** controller · **When** online</sub>
* **CliffCompaction** (2026), *"CliffCompaction: Cost-Efficient Compaction for Long-Horizon Coding Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2609.26779-b31b1b.svg)](https://arxiv.org/abs/2609.26779) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L369-L375)<br><sub>**Why** Feasibility / Cost · **What** trajectory · **How** source-based deletion · **Who** system · **When** threshold</sub>
* **ContextBudget** (2026), *"ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2604.01664-b31b1b.svg)](https://arxiv.org/abs/2604.01664) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L377-L383)<br><sub>**Why** Feasibility / Cost · **What** trajectory · **How** budgeted selection · **Who** controller · **When** online</sub>
* **Contextual Memory Virtualisation** (2026), *"Contextual Memory Virtualisation: DAG-Based State Management and Structurally Lossless Trimming for LLM Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2602.22402-b31b1b.svg)](https://arxiv.org/abs/2602.22402) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L385-L391)<br><sub>**Why** Feasibility · **What** trajectory · **How** DAG state / trimming · **Who** system · **When** session branch</sub>
* **SCOPE** (2026), *"SCOPE: Stratum-Coordinated Optimization Pipeline for Efficient Agent Context"*. ![EMNLP Industry 2026](https://img.shields.io/badge/EMNLP%20Industry%202026-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=SCOPE%3A+Stratum-Coordinated+Optimization+Pipeline+for+Efficient+Agent+Context) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L393-L398)<br><sub>**Why** Cost / Interference · **What** history / schemas / prompt · **How** joint budget selection · **Who** controller · **When** per call</sub>
* **WAAC** (2026), *"Rethinking Agent Trajectory Compression: A Workflow-Aware Perspective"*. [![arXiv](https://img.shields.io/badge/arXiv-2611.08865-b31b1b.svg)](https://arxiv.org/abs/2611.08865) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L400-L406)<br><sub>**Why** Cost / Interference · **What** trajectory · **How** dependency-aware selection · **Who** controller · **When** online</sub>
* **WebClipper** (2026), *"WebClipper: Efficient Evolution of Web Agents with Graph-based Trajectory Pruning"*. [![arXiv](https://img.shields.io/badge/arXiv-2602.12852-b31b1b.svg)](https://arxiv.org/abs/2602.12852) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L408-L414)<br><sub>**Why** Cost · **What** trajectory · **How** graph pruning · **Who** agent · **When** offline training</sub>

### 3.2 Rewriting & Synthesis

* **Context-Folding** (2025), *"Scaling Long-Horizon LLM Agent via Context-Folding"*. [![arXiv](https://img.shields.io/badge/arXiv-2510.11967-b31b1b.svg)](https://arxiv.org/abs/2510.11967) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L416-L422)<br><sub>**Why** Feasibility · **What** trajectory · **How** branch / fold summary · **Who** agent · **When** subgoal</sub>
* **HiAgent** (2025), *"HiAgent: Hierarchical Working Memory Management for Solving Long-Horizon Agent Tasks with Large Language Model"*. ![ACL 2025](https://img.shields.io/badge/ACL%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2408.09559-b31b1b.svg)](https://arxiv.org/abs/2408.09559) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L424-L431)<br><sub>**Why** Feasibility · **What** trajectory · **How** subgoal summary · **Who** agent · **When** subgoal</sub>
* **LightThinker** (2025), *"LightThinker: Thinking Step-by-Step Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2502.15589-b31b1b.svg)](https://arxiv.org/abs/2502.15589) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L433-L439)<br><sub>**Why** Cost · **What** reasoning · **How** stepwise summary · **Who** model component · **When** online</sub>
* **On-device context management** (2025), *"Efficient On-Device Agents via Adaptive Context Management"*. [![arXiv](https://img.shields.io/badge/arXiv-2511.03728-b31b1b.svg)](https://arxiv.org/abs/2511.03728) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L441-L447)<br><sub>**Why** Feasibility / Cost · **What** trajectory / tool schemas · **How** state distillation / loading · **Who** system / learned · **When** online</sub>
* **ReSum** (2025), *"ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization"*. [![arXiv](https://img.shields.io/badge/arXiv-2509.13313-b31b1b.svg)](https://arxiv.org/abs/2509.13313) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L449-L455)<br><sub>**Why** Feasibility · **What** trajectory · **How** periodic summary · **Who** system · **When** periodic</sub>
* **SUPO** (2025), *"Scaling LLM Multi-turn RL with End-to-end Summarization-based Context Management"*. [![arXiv](https://img.shields.io/badge/arXiv-2510.06727-b31b1b.svg)](https://arxiv.org/abs/2510.06727) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L457-L463)<br><sub>**Why** Feasibility · **What** trajectory · **How** learned periodic summary · **Who** model component · **When** periodic</sub>
* **Active Context Compression** (2026), *"Active Context Compression: Autonomous Memory Management in LLM Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2601.07190-b31b1b.svg)](https://arxiv.org/abs/2601.07190) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L465-L471)<br><sub>**Why** Feasibility / Cost · **What** trajectory · **How** state consolidation · **Who** agent · **When** online</sub>
* **MementoGUI** (2026), *"MementoGUI: Learning Agentic Multimodal Memory Control for Long-Horizon GUI Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2605.18652-b31b1b.svg)](https://arxiv.org/abs/2605.18652) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L473-L479)<br><sub>**Why** Cost / Interference · **What** GUI trajectory / memory · **How** summary / visual regions · **Who** model component · **When** online</sub>
* **RE-TRAC** (2026), *"RE-TRAC: REcursive TRAjectory Compression for Deep Search Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2602.02486-b31b1b.svg)](https://arxiv.org/abs/2602.02486) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L481-L487)<br><sub>**Why** Cost / Interference · **What** trajectory · **How** recursive state summary · **Who** agent · **When** between trajectories</sub>
* **SelfCompact** (2026), *"Self-Compacting Language Model Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2606.23525-b31b1b.svg)](https://arxiv.org/abs/2606.23525) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L489-L495)<br><sub>**Why** Feasibility / Cost · **What** trajectory · **How** agent-chosen summary · **Who** agent · **When** subgoal / online</sub>
* **StateComp** (2026), *"StateComp: Learning When to Compress History in Long Horizon Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2609.27298-b31b1b.svg)](https://arxiv.org/abs/2609.27298) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L497-L503)<br><sub>**Why** Cost · **What** trajectory · **How** state summary · **Who** model component · **When** online</sub>

### 3.3 Encoding & Modality Change

* **AgentOCR** (2026), *"AgentOCR: Reimagining Agent History via Optical Self-Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2601.04786-b31b1b.svg)](https://arxiv.org/abs/2601.04786) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L505-L511)<br><sub>**Why** Cost · **What** trajectory · **How** text-to-image rendering · **Who** model component · **When** online</sub>
* **ASTC** (2026), *"In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2610.41291-b31b1b.svg)](https://arxiv.org/abs/2610.41291) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L513-L519)<br><sub>**Why** Cost · **What** trajectory · **How** soft / hard token mix · **Who** model component · **When** online</sub>
* **Implicit context compression** (2026), *"On Problems of Implicit Context Compression for Software Engineering Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2605.11051-b31b1b.svg)](https://arxiv.org/abs/2605.11051) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L521-L527)<br><sub>**Why** Feasibility · **What** code trajectory · **How** latent encoding · **Who** model component · **When** online</sub>
* **LCLM** (2026), *"End-to-End Context Compression at Scale"*. [![arXiv](https://img.shields.io/badge/arXiv-2606.09659-b31b1b.svg)](https://arxiv.org/abs/2606.09659) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L529-L535)<br><sub>**Why** Cost · **What** input / generated reasoning · **How** latent encoding / expansion · **Who** model component · **When** pre-run / online</sub>

### 3.4 Structure & State Organization

* **Compressed Context Memory** (2023), *"Compressed Context Memory For Online Language Model Interaction"*. [![arXiv](https://img.shields.io/badge/arXiv-2312.03414-b31b1b.svg)](https://arxiv.org/abs/2312.03414) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L537-L543)<br><sub>**Why** Feasibility · **What** trajectory · **How** recursive state update · **Who** system · **When** online</sub>
* **CODI** (2025), *"CODI: Compressing Chain-of-Thought into Continuous Space via Self-Distillation"*. ![EMNLP 2025](https://img.shields.io/badge/EMNLP%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2502.21074-b31b1b.svg)](https://arxiv.org/abs/2502.21074) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L545-L552)<br><sub>**Why** Cost · **What** reasoning · **How** continuous thought state · **Who** model component · **When** decode</sub>
* **MEM1** (2025), *"MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2506.15841-b31b1b.svg)](https://arxiv.org/abs/2506.15841) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L554-L560)<br><sub>**Why** Cost · **What** trajectory · **How** learned recurrent state · **Who** model component · **When** online</sub>
* **C-DIC** (2026), *"Context-Driven Incremental Compression for Multi-Turn Dialogue Generation"*. [![arXiv](https://img.shields.io/badge/arXiv-2606.12411-b31b1b.svg)](https://arxiv.org/abs/2606.12411) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L562-L568)<br><sub>**Why** Cost / Interference · **What** dialogue history · **How** revisable thread states · **Who** model component · **When** per turn</sub>
* **MemoSight** (2026), *"MemoSight: Unifying Context Compression and Multi Token Prediction for Reasoning Acceleration"*. [![arXiv](https://img.shields.io/badge/arXiv-2604.14889-b31b1b.svg)](https://arxiv.org/abs/2604.14889) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L570-L576)<br><sub>**Why** Cost · **What** reasoning · **How** state compression · **Who** model component · **When** online</sub>

### 3.5 Offload & Recovery

* **MemGPT** (2023), *"MemGPT: Towards LLMs as Operating Systems"*. [![arXiv](https://img.shields.io/badge/arXiv-2310.08560-b31b1b.svg)](https://arxiv.org/abs/2310.08560) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L578-L584)<br><sub>**Why** Feasibility · **What** trajectory · **How** tiering / retrieval · **Who** agent · **When** online</sub>
* **Agentic Context Management** (2026), *"ACM: Agentic Context Management for Long Horizon Tasks"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.23809-b31b1b.svg)](https://arxiv.org/abs/2607.23809) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L586-L592)<br><sub>**Why** Feasibility · **What** trajectory · **How** offload / retrieve · **Who** agent · **When** online</sub>
* **Memex(RL)** (2026), *"Memex(RL): Scaling Long-Horizon LLM Agents via Indexed Experience Memory"*. [![arXiv](https://img.shields.io/badge/arXiv-2603.04257-b31b1b.svg)](https://arxiv.org/abs/2603.04257) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L594-L600)<br><sub>**Why** Feasibility / Interference · **What** trajectory · **How** indexed archive / retrieve · **Who** model component · **When** online</sub>

### 3.6 Control Policies & Hybrid Methods

* **Context as a Tool** (2025), *"Context as a Tool: Context Management for Long-Horizon SWE-Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.22087-b31b1b.svg)](https://arxiv.org/abs/2512.22087) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L602-L608)<br><sub>**Why** Feasibility / Cost · **What** trajectory · **How** tool-mediated management · **Who** agent · **When** online</sub>
* **ACON** (2026), *"ACON: Optimizing Context Compression for Long-horizon LLM Agents"*. ![ICML 2026](https://img.shields.io/badge/ICML%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2510.00615-b31b1b.svg)](https://arxiv.org/abs/2510.00615) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L610-L617)<br><sub>**Why** Cost · **What** trajectory · **How** adaptive compression · **Who** controller · **When** online</sub>
* **ARC** (2026), *"ARC: Active and Reflection-driven Context Management for Long-Horizon Information Seeking Agents"*. ![ACL Findings 2026](https://img.shields.io/badge/ACL%20Findings%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2601.12030-b31b1b.svg)](https://arxiv.org/abs/2601.12030) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L619-L626)<br><sub>**Why** Cost / Interference · **What** search trajectory · **How** reflective management · **Who** agent · **When** online</sub>
* **CompactionRL** (2026), *"CompactionRL: Reinforcement Learning with Context Compaction for Long-Horizon Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.05378-b31b1b.svg)](https://arxiv.org/abs/2607.05378) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L628-L634)<br><sub>**Why** Feasibility · **What** trajectory · **How** compaction policy · **Who** model component · **When** online</sub>

---

## 4. External Evidence & Tool Output Compression

Retrieved documents or tool results in their incoming role, such as a textual test report. *Preserve:* source links, exact identifiers, and error codes. (23 methods)

### 4.1 Selection & Pruning

* **RECOMP** (2023), *"RECOMP: Improving Retrieval-Augmented LMs with Compression and Selective Augmentation"*. [![arXiv](https://img.shields.io/badge/arXiv-2310.04408-b31b1b.svg)](https://arxiv.org/abs/2310.04408) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L636-L642)<br><sub>**Why** Cost / Interference · **What** evidence · **How** select / summarize · **Who** retriever · **When** retrieval</sub>
* **IB filter** (2024), *"An Information Bottleneck Perspective for Effective Noise Filtering on Retrieval-Augmented Generation"*. ![ACL 2024](https://img.shields.io/badge/ACL%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2406.01549-b31b1b.svg)](https://arxiv.org/abs/2406.01549) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L644-L651)<br><sub>**Why** Cost / Interference · **What** evidence · **How** information-bottleneck filter · **Who** model component · **When** retrieval</sub>
* **LongLLMLingua** (2024), *"LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression"*. ![ACL 2024](https://img.shields.io/badge/ACL%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2310.06839-b31b1b.svg)](https://arxiv.org/abs/2310.06839) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L653-L660)<br><sub>**Why** Cost / Interference · **What** evidence · **How** query-aware selection · **Who** compressor · **When** retrieval</sub>
* **QGC** (2024), *"Retaining Key Information under High Compression Ratios: Query-Guided Compressor for LLMs"*. [![arXiv](https://img.shields.io/badge/arXiv-2406.02376-b31b1b.svg)](https://arxiv.org/abs/2406.02376) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L662-L668)<br><sub>**Why** Cost / Interference · **What** evidence · **How** query-guided selection · **Who** compressor · **When** retrieval</sub>
* **Reward-model filter** (2025), *"Context Filtering with Reward Modeling in Question Answering"*. ![COLING 2025](https://img.shields.io/badge/COLING%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2412.11707-b31b1b.svg)](https://arxiv.org/abs/2412.11707) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L670-L677)<br><sub>**Why** Interference · **What** evidence · **How** selective synthesis · **Who** model component · **When** retrieval</sub>
* **CodePromptZip** (2026), *"CODEPROMPTZIP: Code-specific Prompt Compression for Retrieval-Augmented Generation in Coding Tasks with LMs"*. ![ACL Findings 2026](https://img.shields.io/badge/ACL%20Findings%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2502.14925-b31b1b.svg)](https://arxiv.org/abs/2502.14925) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L679-L686)<br><sub>**Why** Cost · **What** retrieved code · **How** code-aware token selection · **Who** compressor · **When** pre-run</sub>
* **RepoDistill** (2026), *"RepoDistill: Distilling Repository Knowledge through Compression-Aware Budget Allocation and Policy Optimization"*. ![ACL Findings 2026](https://img.shields.io/badge/ACL%20Findings%202026-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=RepoDistill%3A+Distilling+Repository+Knowledge+through+Compression-Aware+Budget+Allocation+and+Policy+Optimization) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L688-L693)<br><sub>**Why** Cost / Interference · **What** repository evidence · **How** budgeted code selection · **Who** model component · **When** retrieval</sub>
* **Squeez** (2026), *"Squeez: Task-Conditioned Tool-Output Pruning for Coding Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2604.04979-b31b1b.svg)](https://arxiv.org/abs/2604.04979) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L695-L701)<br><sub>**Why** Cost · **What** tool output · **How** verbatim span pruning · **Who** compressor · **When** per observation</sub>
* **SWE-Pruner** (2026), *"SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2601.16746-b31b1b.svg)](https://arxiv.org/abs/2601.16746) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L703-L709)<br><sub>**Why** Cost · **What** code context · **How** goal-guided line pruning · **Who** compressor · **When** per call</sub>

### 4.2 Rewriting & Synthesis

* **GraphRAG** (2024), *"From Local to Global: A Graph RAG Approach to Query-Focused Summarization"*. [![arXiv](https://img.shields.io/badge/arXiv-2404.16130-b31b1b.svg)](https://arxiv.org/abs/2404.16130) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L711-L717)<br><sub>**Why** Interference · **What** evidence · **How** community summary · **Who** system · **When** indexing / retrieval</sub>
* **RECON** (2025), *"RECON: Reasoning with Condensation for Efficient Retrieval-Augmented Generation"*. [![arXiv](https://img.shields.io/badge/arXiv-2510.10448-b31b1b.svg)](https://arxiv.org/abs/2510.10448) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L719-L725)<br><sub>**Why** Cost · **What** observations · **How** condensation · **Who** compressor · **When** per search turn</sub>
* **BRIEF-Pro** (2026), *"BRIEF-Pro: Universal Context Compression with Short-to-Long Synthesis for Fast and Accurate Multi-Hop Reasoning"*. ![ACL Findings 2026](https://img.shields.io/badge/ACL%20Findings%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2510.13799-b31b1b.svg)](https://arxiv.org/abs/2510.13799) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L727-L734)<br><sub>**Why** Cost / Interference · **What** evidence · **How** abstractive synthesis · **Who** compressor · **When** retrieval</sub>
* **CoACT** (2026), *"CoACT: Action-Preserving Observation Compression for Coding Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.02911-b31b1b.svg)](https://arxiv.org/abs/2607.02911) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L736-L742)<br><sub>**Why** Cost · **What** tool output · **How** action-preserving rewrite · **Who** compressor · **When** per observation</sub>

### 4.3 Encoding & Modality Change

* **COCOM** (2024), *"Context Embeddings for Efficient Answer Generation in RAG"*. [![arXiv](https://img.shields.io/badge/arXiv-2407.09252-b31b1b.svg)](https://arxiv.org/abs/2407.09252) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L744-L750)<br><sub>**Why** Cost · **What** evidence · **How** context embedding · **Who** model component · **When** retrieval</sub>
* **xRAG** (2024), *"xRAG: Extreme Context Compression for Retrieval-augmented Generation with One Token"*. [![arXiv](https://img.shields.io/badge/arXiv-2405.13792-b31b1b.svg)](https://arxiv.org/abs/2405.13792) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L752-L758)<br><sub>**Why** Cost · **What** evidence · **How** latent embedding · **Who** model component · **When** retrieval</sub>
* **CLaRa** (2025), *"CLaRa: Bridging Retrieval and Generation with Continuous Latent Reasoning"*. [![arXiv](https://img.shields.io/badge/arXiv-2511.18659-b31b1b.svg)](https://arxiv.org/abs/2511.18659) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L760-L766)<br><sub>**Why** Cost · **What** evidence · **How** latent reasoning · **Who** model component · **When** retrieval</sub>
* **PISCO** (2025), *"PISCO: Pretty Simple Compression for Retrieval-Augmented Generation"*. ![ACL Findings 2025](https://img.shields.io/badge/ACL%20Findings%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2501.16075-b31b1b.svg)](https://arxiv.org/abs/2501.16075) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L768-L775)<br><sub>**Why** Cost · **What** evidence · **How** distilled soft context · **Who** model component · **When** retrieval</sub>
* **Coca-Cola** (2026), *"Tools Need Not Speak in Text: Latent Context Compression for Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2611.06500-b31b1b.svg)](https://arxiv.org/abs/2611.06500) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L777-L783)<br><sub>**Why** Cost / Interference · **What** tool output · **How** action-sufficient latent tokens · **Who** model component · **When** per observation</sub>
* **LOHA** (2026), *"Compress What You See, Not What You Say: Anchored Context Distillation for Latent-Observation Software Engineering Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2609.31430-b31b1b.svg)](https://arxiv.org/abs/2609.31430) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L785-L791)<br><sub>**Why** Feasibility / Cost · **What** code observations · **How** latent old observations · **Who** model component · **When** online</sub>
* **OSCAR** (2026), *"OSCAR: Online Soft Compression And Reranking"*. [![arXiv](https://img.shields.io/badge/arXiv-2504.07109-b31b1b.svg)](https://arxiv.org/abs/2504.07109) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L793-L799)<br><sub>**Why** Cost · **What** evidence · **How** online soft encoding · **Who** model component · **When** retrieval</sub>

### 4.4 Structure & State Organization

* **TACO** (2026), *"A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2604.19572-b31b1b.svg)](https://arxiv.org/abs/2604.19572) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L801-L807)<br><sub>**Why** Cost · **What** terminal output · **How** reusable rules · **Who** agent · **When** online</sub>

### 4.5 Offload & Recovery

* **HippoRAG** (2024), *"HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2405.14831-b31b1b.svg)](https://arxiv.org/abs/2405.14831) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L809-L815)<br><sub>**Why** Interference · **What** evidence index (adjacent) · **How** graph index / retrieval · **Who** system · **When** indexing / retrieval</sub>

### 4.6 Control Policies & Hybrid Methods

* **CORE-RAG** (2026), *"Less Is More: Elevating RAG via Performance-Driven Context Compression"*. ![ICML 2026](https://img.shields.io/badge/ICML%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2508.19282-b31b1b.svg)](https://arxiv.org/abs/2508.19282) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L817-L824)<br><sub>**Why** Cost / Interference · **What** evidence · **How** performance-driven policy · **Who** model component · **When** retrieval</sub>

---

## 5. Persistent Memory & Skills Compression

Records, lessons, or procedures retained across episodes. *Preserve:* provenance, versions, preconditions, and applicability. (21 methods)

### 5.1 Selection & Pruning

* **LightMem** (2026), *"LightMem: Lightweight and Efficient Memory-Augmented Generation"*. ![ICLR 2026](https://img.shields.io/badge/ICLR%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2510.18866-b31b1b.svg)](https://arxiv.org/abs/2510.18866) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L826-L833)<br><sub>**Why** Cost / Interference · **What** persistent memory · **How** filter / consolidate · **Who** manager · **When** write / sleep</sub>
* **StreamMeCo** (2026), *"StreamMeCo: Long-Term Agent Memory Compression for Efficient Streaming Video Understanding"*. ![ACL Findings 2026](https://img.shields.io/badge/ACL%20Findings%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2604.09000-b31b1b.svg)](https://arxiv.org/abs/2604.09000) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L835-L842)<br><sub>**Why** Cost / Interference · **What** video memory · **How** graph-node pruning · **Who** manager · **When** update / retrieve</sub>

### 5.2 Rewriting & Synthesis

* **ExpeL** (2023), *"ExpeL: LLM Agents Are Experiential Learners"*. [![arXiv](https://img.shields.io/badge/arXiv-2308.10144-b31b1b.svg)](https://arxiv.org/abs/2308.10144) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L844-L850)<br><sub>**Why** Interference · **What** experience / lessons · **How** lesson distillation · **Who** agent · **When** post-episode</sub>
* **Reflexion** (2023), *"Reflexion: Language Agents with Verbal Reinforcement Learning"*. ![NeurIPS 2023](https://img.shields.io/badge/NeurIPS%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2303.11366-b31b1b.svg)](https://arxiv.org/abs/2303.11366) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L852-L859)<br><sub>**Why** Interference · **What** experience / reflections · **How** verbal feedback · **Who** agent · **When** post-episode</sub>
* **PRISE** (2024), *"PRISE: LLM-Style Sequence Compression for Learning Temporal Action Abstractions in Control"*. [![arXiv](https://img.shields.io/badge/arXiv-2402.10450-b31b1b.svg)](https://arxiv.org/abs/2402.10450) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L861-L867)<br><sub>**Why** Cost / Interference · **What** action sequences → skills · **How** action abstraction · **Who** model component · **When** post-episode</sub>
* **AstraNav-Memory** (2025), *"AstraNav-Memory: Contexts Compression for Long Memory"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.21627-b31b1b.svg)](https://arxiv.org/abs/2512.21627) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L869-L875)<br><sub>**Why** Feasibility · **What** visual memory · **How** context summary · **Who** unspecified · **When** online</sub>
* **Mem0** (2025), *"Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory"*. [![arXiv](https://img.shields.io/badge/arXiv-2504.19413-b31b1b.svg)](https://arxiv.org/abs/2504.19413) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L877-L883)<br><sub>**Why** Cost / Interference · **What** persistent memory · **How** extract / consolidate · **Who** manager · **When** write / retrieve</sub>
* **AutoAgent** (2026), *"AutoAgent: Evolving Cognition and Elastic Memory Orchestration for Adaptive Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2603.09716-b31b1b.svg)](https://arxiv.org/abs/2603.09716) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L885-L891)<br><sub>**Why** Cost / Interference · **What** persistent memory · **How** elastic abstraction · **Who** manager · **When** online / post-episode</sub>
* **Sleeping Agent** (2026), *"The Sleeping Agent: What Gist-Based Context Compression Loses and Why"*. [![arXiv](https://img.shields.io/badge/arXiv-2608.11775-b31b1b.svg)](https://arxiv.org/abs/2608.11775) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L893-L899)<br><sub>**Why** Interference · **What** persistent memory · **How** salience-weighted gist · **Who** system · **When** consolidation</sub>
* **Trace2Skill** (2026), *"Trace2Skill: Distill Trajectory-Local Lessons into Transferable Agent Skills"*. [![arXiv](https://img.shields.io/badge/arXiv-2603.25158-b31b1b.svg)](https://arxiv.org/abs/2603.25158) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L901-L907)<br><sub>**Why** Interference · **What** trajectory → skills · **How** skill distillation · **Who** agent · **When** post-episode</sub>

### 5.3 Encoding & Modality Change

* **CMT** (2024), *"CMT: A Memory Compression Method for Continual Knowledge Learning of Large Language Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2412.07393-b31b1b.svg)](https://arxiv.org/abs/2412.07393) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L909-L915)<br><sub>**Why** Cost · **What** document knowledge memory · **How** memory encoding · **Who** model component · **When** update</sub>
* **R3Mem** (2025), *"R3Mem: Bridging Memory Retention and Retrieval via Reversible Compression"*. ![ACL Findings 2025](https://img.shields.io/badge/ACL%20Findings%202025-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=R3Mem%3A+Bridging+Memory+Retention+and+Retrieval+via+Reversible+Compression) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L917-L922)<br><sub>**Why** Feasibility / Interference · **What** persistent memory · **How** latent encoding / recovery · **Who** model component · **When** write / retrieve</sub>
* **MemOCR** (2026), *"MemOCR: Layout-Aware Visual Memory for Efficient Long-Horizon Reasoning"*. ![ICML 2026](https://img.shields.io/badge/ICML%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2601.21468-b31b1b.svg)](https://arxiv.org/abs/2601.21468) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L924-L931)<br><sub>**Why** Feasibility / Cost · **What** persistent memory · **How** visual layout encoding · **Who** model component · **When** online</sub>

### 5.4 Structure & State Organization

* **Voyager** (2023), *"Voyager: An Open-Ended Embodied Agent with Large Language Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2305.16291-b31b1b.svg)](https://arxiv.org/abs/2305.16291) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L933-L939)<br><sub>**Why** Interference · **What** skill library · **How** executable skill store · **Who** agent · **When** post-episode</sub>
* **AOI** (2025), *"AOI: Context-Aware Multi-Agent Operations via Dynamic Scheduling and Hierarchical Memory Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.13956-b31b1b.svg)](https://arxiv.org/abs/2512.13956) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L941-L947)<br><sub>**Why** Cost / Interference · **What** shared memory · **How** hierarchy / scheduling · **Who** manager · **When** online</sub>

### 5.5 Offload & Recovery

* **Generative Agents** (2023), *"Generative Agents: Interactive Simulacra of Human Behavior"*. ![UIST 2023](https://img.shields.io/badge/UIST%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2304.03442-b31b1b.svg)](https://arxiv.org/abs/2304.03442) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L949-L956)<br><sub>**Why** Interference · **What** persistent memory · **How** reflection / retrieval · **Who** agent · **When** online</sub>

### 5.6 Control Policies & Hybrid Methods

* **CASCADE** (2025), *"CASCADE: Cumulative Agentic Skill Creation through Autonomous Development and Evolution"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.23880-b31b1b.svg)](https://arxiv.org/abs/2512.23880) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L958-L964)<br><sub>**Why** Interference · **What** skill library · **How** cumulative skill creation · **Who** agent · **When** post-episode</sub>
* **EvolveR** (2025), *"EvolveR: Self-Evolving LLM Agents through an Experience-Driven Lifecycle"*. [![arXiv](https://img.shields.io/badge/arXiv-2510.16079-b31b1b.svg)](https://arxiv.org/abs/2510.16079) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L966-L972)<br><sub>**Why** Interference · **What** experience · **How** experience update · **Who** agent · **When** post-episode</sub>
* **AutoSkill** (2026), *"AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution"*. [![arXiv](https://img.shields.io/badge/arXiv-2603.01145-b31b1b.svg)](https://arxiv.org/abs/2603.01145) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L974-L980)<br><sub>**Why** Interference · **What** skill library · **How** skill evolution · **Who** agent · **When** post-episode</sub>
* **EvoSkill** (2026), *"EvoSkill: Automated Skill Discovery for Multi-Agent Systems"*. [![arXiv](https://img.shields.io/badge/arXiv-2603.02766-b31b1b.svg)](https://arxiv.org/abs/2603.02766) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L982-L988)<br><sub>**Why** Interference · **What** skill library · **How** skill discovery · **Who** agent · **When** post-episode</sub>
* **SkillRL** (2026), *"SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning"*. [![arXiv](https://img.shields.io/badge/arXiv-2602.08234-b31b1b.svg)](https://arxiv.org/abs/2602.08234) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L990-L996)<br><sub>**Why** Interference · **What** skill library · **How** recursive skill update · **Who** model component · **When** post-episode</sub>

---

## 6. Perceptual Observation Compression

Current scene, signal, or interface representation, such as a screenshot or accessibility tree. *Preserve:* action-relevant entities, locations, text, and temporal cues. (10 methods)

### 6.1 Selection & Pruning

* **FastV** (2024), *"An Image is Worth 1/2 Tokens After Layer 2: Plug-and-Play Inference Acceleration for Large Vision-Language Models"*. ![ECCV 2024](https://img.shields.io/badge/ECCV%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2403.06764-b31b1b.svg)](https://arxiv.org/abs/2403.06764) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L998-L1005)<br><sub>**Why** Cost · **What** visual observation · **How** token pruning · **Who** system · **When** inference</sub>
* **LLaVA-PruMerge** (2024), *"LLaVA-PruMerge: Adaptive Token Reduction for Efficient Large Multimodal Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2403.15388-b31b1b.svg)](https://arxiv.org/abs/2403.15388) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1007-L1013)<br><sub>**Why** Cost · **What** visual observation · **How** token pruning / merging · **Who** system · **When** inference</sub>
* **TextMonkey** (2024), *"TextMonkey: An OCR-Free Large Multimodal Model for Understanding Document"*. [![arXiv](https://img.shields.io/badge/arXiv-2403.04473-b31b1b.svg)](https://arxiv.org/abs/2403.04473) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1015-L1021)<br><sub>**Why** Cost · **What** visual observation · **How** visual-token reduction · **Who** model component · **When** inference</sub>
* **SimpAgent** (2025), *"Less is More: Empowering GUI Agent with Context-Aware Simplification"*. ![ICCV 2025](https://img.shields.io/badge/ICCV%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2507.03730-b31b1b.svg)](https://arxiv.org/abs/2507.03730) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1023-L1030)<br><sub>**Why** Cost / Interference · **What** GUI observation / history · **How** element masking / history summary · **Who** agent · **When** online</sub>
* **A11y-Compressor** (2026), *"A11yCompressor: A Framework for Enhancing the Efficiency of GUI Agent Observations through Visual Context Reconstruction and Redundancy Reduction"*. ![ACL SRW 2026](https://img.shields.io/badge/ACL%20SRW%202026-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=A11yCompressor%3A+A+Framework+for+Enhancing+the+Efficiency+of+GUI+Agent+Observations+through+Visual+Context+Reconstruction+and+Redundancy+Reduction) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1032-L1037)<br><sub>**Why** Cost / Interference · **What** GUI observation · **How** structural reduction · **Who** system · **When** per observation</sub>

### 6.2 Encoding & Modality Change

* **BLIP-2** (2023), *"BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models"*. ![ICML 2023](https://img.shields.io/badge/ICML%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2301.12597-b31b1b.svg)](https://arxiv.org/abs/2301.12597) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1039-L1046)<br><sub>**Why** Cost · **What** visual observation · **How** learned query tokens · **Who** model component · **When** inference</sub>
* **InstructBLIP** (2023), *"InstructBLIP: Towards General-purpose Vision-Language Models with Instruction Tuning"*. ![NeurIPS 2023](https://img.shields.io/badge/NeurIPS%202023-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=InstructBLIP%3A+Towards+General-purpose+Vision-Language+Models+with+Instruction+Tuning) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1048-L1053)<br><sub>**Why** Cost · **What** visual observation · **How** instruction-aware queries · **Who** model component · **When** inference</sub>
* **LLaMA-VID** (2024), *"LLaMA-VID: An Image is Worth 2 Tokens in Large Language Models"*. ![ECCV 2024](https://img.shields.io/badge/ECCV%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2311.17043-b31b1b.svg)](https://arxiv.org/abs/2311.17043) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1055-L1062)<br><sub>**Why** Cost · **What** visual observation · **How** frame tokens · **Who** model component · **When** pre-run</sub>
* **VoCo-LLaMA** (2025), *"VoCo-LLaMA: Towards Vision Compression with Large Language Models"*. ![CVPR 2025](https://img.shields.io/badge/CVPR%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2406.12275-b31b1b.svg)](https://arxiv.org/abs/2406.12275) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1064-L1071)<br><sub>**Why** Cost · **What** visual observation · **How** compression tokens · **Who** model component · **When** inference</sub>

### 6.3 Structure & State Organization

* **Token Merging** (2023), *"Token Merging: Your ViT But Faster"*. ![ICLR 2023](https://img.shields.io/badge/ICLR%202023-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2210.09461-b31b1b.svg)](https://arxiv.org/abs/2210.09461) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1073-L1080)<br><sub>**Why** Cost · **What** visual observation · **How** token merging · **Who** system · **When** inference</sub>

---

## 7. Model-Side State Compression

Activations, cache entries, or runtime state consumed inside the model. *Preserve:* compatibility and downstream task information. (10 methods)

### 7.1 Selection & Pruning

* **LTP** (2022), *"Learned Token Pruning for Transformers"*. ![KDD 2022](https://img.shields.io/badge/KDD%202022-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2107.00910-b31b1b.svg)](https://arxiv.org/abs/2107.00910) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1082-L1089)<br><sub>**Why** Cost · **What** token activations · **How** learned token pruning · **Who** model component · **When** inference</sub>
* **SnapKV** (2024), *"SnapKV: LLM Knows What You are Looking for Before Generation"*. ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2404.14469-b31b1b.svg)](https://arxiv.org/abs/2404.14469) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1091-L1098)<br><sub>**Why** Cost · **What** KV cache · **How** attention-based selection · **Who** system · **When** prefill</sub>
* **KVzip** (2025), *"KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction"*. ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2505.23416-b31b1b.svg)](https://arxiv.org/abs/2505.23416) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1100-L1107)<br><sub>**Why** Cost · **What** KV cache · **How** cache eviction · **Who** system · **When** prefill</sub>
* **AKV** (2026), *"Cache Engineering for Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2610.28577-b31b1b.svg)](https://arxiv.org/abs/2610.28577) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1109-L1115)<br><sub>**Why** Feasibility / Cost · **What** KV cache · **How** cache pruning / repositioning · **Who** system · **When** online</sub>

### 7.2 Encoding & Modality Change

* **Recurrent Memory Transformer** (2022), *"Recurrent Memory Transformer"*. ![NeurIPS 2022](https://img.shields.io/badge/NeurIPS%202022-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2207.06881-b31b1b.svg)](https://arxiv.org/abs/2207.06881) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1117-L1124)<br><sub>**Why** Feasibility · **What** model memory · **How** recurrent tokens · **Who** model component · **When** online</sub>
* **CacheGen** (2024), *"CacheGen: KV Cache Compression and Streaming for Fast Large Language Model Serving"*. ![SIGCOMM 2024](https://img.shields.io/badge/SIGCOMM%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2310.07240-b31b1b.svg)](https://arxiv.org/abs/2310.07240) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1126-L1133)<br><sub>**Why** Cost · **What** KV cache · **How** cache compression / stream · **Who** system · **When** loading</sub>
* **Krul** (2025), *"Krul: Efficient State Restoration for Multi-turn Conversations with Dynamic Cross-layer KV Sharing"*. [![arXiv](https://img.shields.io/badge/arXiv-2507.08045-b31b1b.svg)](https://arxiv.org/abs/2507.08045) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1135-L1141)<br><sub>**Why** Cost · **What** KV cache · **How** cross-layer sharing · **Who** system · **When** online</sub>

### 7.3 Structure & State Organization

* **Compressive Transformer** (2020), *"Compressive Transformers for Long-Range Sequence Modelling"*. ![ICLR 2020](https://img.shields.io/badge/ICLR%202020-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-1911.05507-b31b1b.svg)](https://arxiv.org/abs/1911.05507) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1143-L1150)<br><sub>**Why** Feasibility · **What** model memory · **How** compressed memory · **Who** model component · **When** online</sub>
* **MiniCache** (2024), *"MiniCache: KV Cache Compression in Depth Dimension for Large Language Models"*. ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS%202024-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2405.14366-b31b1b.svg)](https://arxiv.org/abs/2405.14366) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1152-L1159)<br><sub>**Why** Cost · **What** KV cache · **How** cross-layer merging · **Who** system · **When** inference</sub>
* **DuoAttention** (2025), *"DuoAttention: Efficient Long-Context LLM Inference with Retrieval and Streaming Heads"*. ![ICLR 2025](https://img.shields.io/badge/ICLR%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2410.10819-b31b1b.svg)](https://arxiv.org/abs/2410.10819) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1161-L1168)<br><sub>**Why** Cost · **What** KV cache · **How** head-specific cache · **Who** system · **When** inference</sub>

---

## 8. Inter-Agent Communication Compression

Coordination payload for another agent, whether text or latent state. *Preserve:* sender intent, delegated constraints, and action state. (8 methods)

### 8.1 Selection & Pruning

* **AgentPrune** (2025), *"Cut the Crap: An Economical Communication Pipeline for LLM-based Multi-Agent Systems"*. ![ICLR 2025](https://img.shields.io/badge/ICLR%202025-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2410.02506-b31b1b.svg)](https://arxiv.org/abs/2410.02506) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1170-L1177)<br><sub>**Why** Cost / Interference · **What** message graph · **How** graph-edge pruning · **Who** system · **When** pre-run</sub>
* **Two-agent relay** (2026), *"State Compression in Two-Agent LLM Relays: A Closed-World Study of Constraint Preservation"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.18265-b31b1b.svg)](https://arxiv.org/abs/2607.18265) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1179-L1185)<br><sub>**Why** Interference · **What** inter-agent message · **How** JSON / summary / pruning · **Who** sender · **When** send</sub>

### 8.2 Encoding & Modality Change

* **Q-KVComm** (2025), *"Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2512.17914-b31b1b.svg)](https://arxiv.org/abs/2512.17914) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1187-L1193)<br><sub>**Why** Cost · **What** inter-agent message · **How** adaptive cache compression · **Who** sender · **When** send</sub>
* **CondenseFlow** (2026), *"CondenseFlow: Scalable Latent Space Collaboration via Semantic Compression for Multi-Agent Systems"*. ![ACL Findings 2026](https://img.shields.io/badge/ACL%20Findings%202026-F5F5F5.svg) [![Paper](https://img.shields.io/badge/Paper-Link-4E6E91.svg)](https://scholar.google.com/scholar?q=CondenseFlow%3A+Scalable+Latent+Space+Collaboration+via+Semantic+Compression+for+Multi-Agent+Systems) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1195-L1200)<br><sub>**Why** Cost · **What** inter-agent message · **How** semantic latent compression · **Who** sender · **When** send</sub>
* **Interlat** (2026), *"Enabling Agents to Communicate Entirely in Latent Space"*. ![ACL 2026](https://img.shields.io/badge/ACL%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2511.09149-b31b1b.svg)](https://arxiv.org/abs/2511.09149) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1202-L1209)<br><sub>**Why** Cost · **What** inter-agent message · **How** latent-state encoding · **Who** sender / model component · **When** send</sub>
* **LatComm** (2026), *"LatComm: Reusable Context Compression for Latent Communication between Large Language Models"*. [![arXiv](https://img.shields.io/badge/arXiv-2610.26840-b31b1b.svg)](https://arxiv.org/abs/2610.26840) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1211-L1217)<br><sub>**Why** Cost · **What** shared context packet · **How** reusable latent packet · **Who** sender / receiver · **When** send / read</sub>

### 8.3 Structure & State Organization

* **PACT** (2026), *"What Should Agents Say? Action-state Communication for Efficient Multi-Agent Systems"*. [![arXiv](https://img.shields.io/badge/arXiv-2606.05304-b31b1b.svg)](https://arxiv.org/abs/2606.05304) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1219-L1225)<br><sub>**Why** Cost / Interference · **What** inter-agent message · **How** action-state projection · **Who** sender · **When** send</sub>

### 8.4 Control Policies & Hybrid Methods

* **LatCom** (2026), *"LatCom: Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration"*. ![EMNLP 2026](https://img.shields.io/badge/EMNLP%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2609.37017-b31b1b.svg)](https://arxiv.org/abs/2609.37017) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L1227-L1234)<br><sub>**Why** Cost · **What** inter-agent message · **How** cross-agent compression · **Who** model component · **When** receive</sub>

---

## 9. Evaluation, Analysis & Benchmarks

Studies that question how compression is measured — complete-run cost, interaction costs, compaction cliffs, and evidence preservation — together with related systems used as reference points in the survey.

* **The Complexity Trap** (2025), *"The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management"*. [![arXiv](https://img.shields.io/badge/arXiv-2508.21433-b31b1b.svg)](https://arxiv.org/abs/2508.21433) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L39-L45)
* **Token Reduction ≠ Cost Reduction** (2026), *"Token Reduction Is Not Cost Reduction"*. [![arXiv](https://img.shields.io/badge/arXiv-2607.12161-b31b1b.svg)](https://arxiv.org/abs/2607.12161) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L47-L53)
* **Interaction Costs of Compression** (2026), *"What Does Context Compression Cost an Agent? Interaction Costs Unrevealed by Task-Completion Metrics"*. [![arXiv](https://img.shields.io/badge/arXiv-2608.16370-b31b1b.svg)](https://arxiv.org/abs/2608.16370) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L55-L61)
* **The Compaction Cliff** (2026), *"The Compaction Cliff in Long-Running AI Agent Memory"*. [![arXiv](https://img.shields.io/badge/arXiv-2608.22752-b31b1b.svg)](https://arxiv.org/abs/2608.22752) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L63-L69)
* **Keep-Bench** (2026), *"KEEP-Bench: Evaluating Evidence Preservation in Context Compression"*. [![arXiv](https://img.shields.io/badge/arXiv-2610.26827-b31b1b.svg)](https://arxiv.org/abs/2610.26827) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L71-L77)
* **Context Interference in Search Agents** (2026), *"Mitigating Context Interference for Reliable and Efficient Search Agents"*. ![ACL 2026](https://img.shields.io/badge/ACL%202026-F5F5F5.svg) [![arXiv](https://img.shields.io/badge/arXiv-2608.10743-b31b1b.svg)](https://arxiv.org/abs/2608.10743) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L79-L86)
* **AgentFold** (2025), *"AgentFold: Long-Horizon Web Agents with Proactive Context Management"*. [![arXiv](https://img.shields.io/badge/arXiv-2510.24699-b31b1b.svg)](https://arxiv.org/abs/2510.24699) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L88-L94)
* **SimpleMem** (2026), *"SimpleMem: Efficient Lifelong Memory for LLM Agents"*. [![arXiv](https://img.shields.io/badge/arXiv-2601.02553-b31b1b.svg)](https://arxiv.org/abs/2601.02553) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#L96-L102)

**Choosing a benchmark by objective.**

| Setting | Benchmark | What to compare | What to report |
|:---|:---|:---|:---|
| Long-horizon search | BrowseComp / BrowseComp-zh | Stopping vs. continuation at a shared resource boundary | Pass@1, boundary encounters, tool usage |
| Interactive desktop | OSWorld | End-state success under observation compression | Snapshot, observation mode, actionable-control retention |
| Repository repair | SWE-bench (stated split + harness) | Solve rate on *all* assigned issues | Test-check outcomes, tool output volume, cost |
| Structured app tools | AppWorld | Success and side effects with the same API access | Complete cost, failed calls, compressor requests |
| Multi-session memory | LoCoMo / LongMemEval | Retained facts with fixed sources and scoring | Retrieval and update behavior, judge version |
| Multi-agent communication | Matched topology & protocol | Dense vs. compressed messages | Rounds, message direction, team outcome |

> [!TIP]
> For **F**, pick a task that can hit a logged, enforceable limit under an uncompressed policy. For **C**, pick an environment where both systems can finish the same tasks and all major resource components are observable. For **I**, pick a task with a separable perturbation that does not change the correct action.

**Complete-run cost.** Cost claims should charge every stage once, amortizing shared preparation over the *N* runs that reuse it:

$$L_{run} = \frac{L_{prepare}}{N} + L_{compress} + L_{retrieve} + L_{model} + L_{tool} + L_{retry} + L_{recover}$$

**Reporting checklist.** Exact source location · task · model · limit or budget · comparison · five-axis description · per-arm outcome with denominator · resource units (tokens ≠ price ≠ wall-clock) · evaluation scope (model call / offline replay / interactive run).

---

## 10. Axis Maps: Who & When

The paper list above is organized by **What** and **How**. The maps below regroup all indexed methods by decision authority and timing.

<details>
<summary><b>🧑‍⚖️ Who decides to compress?</b></summary>

| Category | Methods |
|:---|:---|
| **Compressor or retriever** (17) | BRIEF-Pro, CoACT, CodePromptZip, DAC, DietCode, LLMLingua, LLMLingua-2, LongCodeZip, LongLLMLingua, ProCut, QGC, RECOMP, RECON, Selective Context, Squeez, Style-Compress, SWE-Pruner |
| **Model component** (56) | 500xCompressor, Activation Aggregation, Activation Beacon, Agent-Omit, AgentOCR, ASTC, AutoCompressors, BLIP-2, C-DIC, CLaRa, CMT, Coca-Cola, COCOM, CODI, CoMem, CompactionRL, Compressive Transformer, CORE-RAG, Dodo, Gist Tokens, Glyph, GMSA, IB filter, ICAE, Implicit context compression, InstructBLIP, LatCom, LCLM, LightThinker, LLaMA-VID, LLM-DCP, LOHA, LTP, LycheeMemory, MEM1, MementoGUI, Memex(RL), MemOCR, MemoSight, OSCAR, PCC, PISCO, PRISE, Progressive Cramming, R3Mem, RAM, Recurrent Memory Transformer, RepoDistill, Reward-model filter, SkillRL, StateComp, SUPO, TextMonkey, TokenSkip, VoCo-LLaMA, xRAG |
| **System policy** (23) | A11y-Compressor, AgentDiet, AgentPrune, AKV, CacheGen, CliffCompaction, Compressed Context Memory, Contextual Memory Virtualisation, DuoAttention, FastV, GraphRAG, HippoRAG, Krul, KVzip, Linguistic rules, LLaVA-PruMerge, MiniCache, On-device context management, ReSum, Sleeping Agent, SlimCode, SnapKV, Token Merging |
| **Separate controller** (7) | ACON, AttnCompress, Commitment codec, ContextBudget, PAACE, SCOPE, WAAC |
| **Task agent** (21) | Active Context Compression, Agentic Context Management, ARC, AutoSkill, CASCADE, Context as a Tool, Context-Folding, EvolveR, EvoSkill, ExpeL, Generative Agents, HiAgent, MemGPT, RE-TRAC, Reflexion, SelfCompact, SimpAgent, TACO, Trace2Skill, Voyager, WebClipper |
| **Memory manager** (5) | AOI, AutoAgent, LightMem, Mem0, StreamMeCo |
| **Communicating agents** (6) | CondenseFlow, Interlat, LatComm, PACT, Q-KVComm, Two-agent relay |
| **Unspecified** (1) | AstraNav-Memory |

</details>

<details>
<summary><b>⏱️ When is compression triggered?</b></summary>

| Category | Methods |
|:---|:---|
| **Before the run** (26) | 500xCompressor, Activation Aggregation, AgentPrune, AutoCompressors, CodePromptZip, CoMem, DAC, DietCode, Gist Tokens, Glyph, GMSA, ICAE, LCLM, Linguistic rules, LLaMA-VID, LLM-DCP, LLMLingua, LLMLingua-2, LongCodeZip, PCC, ProCut, Progressive Cramming, RAM, Selective Context, SlimCode, Style-Compress |
| **Model execution** (17) | Activation Beacon, BLIP-2, CacheGen, CODI, Dodo, DuoAttention, FastV, InstructBLIP, KVzip, LLaVA-PruMerge, LTP, MiniCache, SnapKV, TextMonkey, Token Merging, TokenSkip, VoCo-LLaMA |
| **During the run** (44) | ACON, Active Context Compression, Agent-Omit, AgentDiet, Agentic Context Management, AgentOCR, AKV, AOI, ARC, ASTC, AstraNav-Memory, AttnCompress, CliffCompaction, Commitment codec, CompactionRL, Compressed Context Memory, Compressive Transformer, Context as a Tool, Context-Folding, ContextBudget, Contextual Memory Virtualisation, Generative Agents, HiAgent, Implicit context compression, Krul, LightThinker, LOHA, LycheeMemory, MEM1, MementoGUI, Memex(RL), MemGPT, MemOCR, MemoSight, On-device context management, PAACE, Recurrent Memory Transformer, ReSum, SelfCompact, SimpAgent, StateComp, SUPO, TACO, WAAC |
| **Per call or retrieval** (23) | A11y-Compressor, BRIEF-Pro, C-DIC, CLaRa, CoACT, Coca-Cola, COCOM, CORE-RAG, GraphRAG, HippoRAG, IB filter, LongLLMLingua, OSCAR, PISCO, QGC, RECOMP, RECON, RepoDistill, Reward-model filter, SCOPE, Squeez, SWE-Pruner, xRAG |
| **Between runs** (13) | AutoAgent, AutoSkill, CASCADE, EvolveR, EvoSkill, ExpeL, PRISE, RE-TRAC, Reflexion, SkillRL, Trace2Skill, Voyager, WebClipper |
| **Memory update** (6) | CMT, LightMem, Mem0, R3Mem, Sleeping Agent, StreamMeCo |
| **Communication hand-off** (7) | CondenseFlow, Interlat, LatCom, LatComm, PACT, Q-KVComm, Two-agent relay |

</details>

<details>
<summary><b>🎯 Why — which benefit is claimed?</b></summary>

| Category | Methods |
|:---|:---|
| **Feasibility (F)** (26) | Active Context Compression, Agentic Context Management, AKV, AstraNav-Memory, CliffCompaction, CompactionRL, Compressed Context Memory, Compressive Transformer, Context as a Tool, Context-Folding, ContextBudget, Contextual Memory Virtualisation, Glyph, HiAgent, ICAE, Implicit context compression, LOHA, Memex(RL), MemGPT, MemOCR, On-device context management, R3Mem, Recurrent Memory Transformer, ReSum, SelfCompact, SUPO |
| **Cost (C)** (104) | 500xCompressor, A11y-Compressor, ACON, Activation Aggregation, Activation Beacon, Active Context Compression, Agent-Omit, AgentDiet, AgentOCR, AgentPrune, AKV, AOI, ARC, ASTC, AttnCompress, AutoAgent, AutoCompressors, BLIP-2, BRIEF-Pro, C-DIC, CacheGen, CLaRa, CliffCompaction, CMT, CoACT, Coca-Cola, COCOM, CodePromptZip, CODI, CoMem, CondenseFlow, Context as a Tool, ContextBudget, CORE-RAG, DAC, DietCode, Dodo, DuoAttention, FastV, Gist Tokens, Glyph, GMSA, IB filter, ICAE, InstructBLIP, Interlat, Krul, KVzip, LatCom, LatComm, LCLM, LightMem, LightThinker, Linguistic rules, LLaMA-VID, LLaVA-PruMerge, LLM-DCP, LLMLingua, LLMLingua-2, LOHA, LongCodeZip, LongLLMLingua, LTP, LycheeMemory, Mem0, MEM1, MementoGUI, MemOCR, MemoSight, MiniCache, On-device context management, OSCAR, PAACE, PACT, PCC, PISCO, PRISE, ProCut, Q-KVComm, QGC, RAM, RE-TRAC, RECOMP, RECON, RepoDistill, SCOPE, Selective Context, SelfCompact, SimpAgent, SlimCode, SnapKV, Squeez, StateComp, StreamMeCo, Style-Compress, SWE-Pruner, TACO, TextMonkey, Token Merging, TokenSkip, VoCo-LLaMA, WAAC, WebClipper, xRAG |
| **Interference (I)** (47) | A11y-Compressor, AgentPrune, AOI, ARC, AttnCompress, AutoAgent, AutoSkill, BRIEF-Pro, C-DIC, CASCADE, Coca-Cola, CoMem, Commitment codec, CORE-RAG, EvolveR, EvoSkill, ExpeL, Generative Agents, GraphRAG, HippoRAG, IB filter, LightMem, LongCodeZip, LongLLMLingua, Mem0, MementoGUI, Memex(RL), PAACE, PACT, PRISE, Progressive Cramming, QGC, R3Mem, RE-TRAC, RECOMP, Reflexion, RepoDistill, Reward-model filter, SCOPE, SimpAgent, SkillRL, Sleeping Agent, StreamMeCo, Trace2Skill, Two-agent relay, Voyager, WAAC |

</details>

---

## 11. Applications & Open Problems

| Scenario | Information that must survive compression | Representative work |
|:---|:---|:---|
| 💻 Coding agents | File paths, error messages, test outcomes, unresolved constraints | SWE-Pruner, AgentDiet, CoACT, Squeez, CliffCompaction, The Complexity Trap |
| 🌐 Web & deep-search agents | Page state, locators needed by later subgoals, evidence provenance | ReSum, AgentFold, Context-Folding, RE-TRAC, ARC |
| 🗂️ Multi-session assistants | Latest preference versions, stale vs. updated facts | MemGPT, Mem0, LightMem, SimpleMem |
| 🖥️ GUI agents | Visual details and controls needed by later actions | SimpAgent, A11y-Compressor, MementoGUI, AgentOCR |
| 🤝 Multi-agent systems | Delegated constraints, sender intent, team outcome | Two-agent relay, PACT, CondenseFlow, AgentPrune |

**Open problems.**

1. **Learning *whether* to compress** — abstain when risk, future reuse, or unavailable recovery make compression unsafe.
2. **Information value under changing goals** — material irrelevant now may become decisive after a later tool result; motivates active / archive / discard tiers and deferred-value tests.
3. **Verifiable compaction** — preserve typed commitments, identifiers, polarity, timestamps, and source references, and detect and repair omissions.
4. **Cross-stage compression** — an observation may be pruned as tool output, summarized into trajectory state, consolidated into memory, and retrieved in another compressed form; errors across these transitions need not be independent.

---

## Citation

If you find this repository useful, please consider citing our survey. The BibTeX entry will be updated once the paper is publicly released.

```bibtex
@article{agentcompression2026survey,
  title   = {From Compression Motivation to Evaluation: A Five-Axis Framework for LLM Agent Compression},
  author  = {TBD},
  journal = {TBD},
  year    = {2026}
}
```

## Contributing

Contributions are welcome! To add a paper or fix an entry:

1. **Submit a paper** — open an [issue](https://github.com/kweavr/awesome-agent-compression/issues/new) with the title, link, and (optionally) its five-axis codes.
2. **Open a pull request** — follow the entry format and checklist in [CONTRIBUTING.md](CONTRIBUTING.md).
3. **Report a correction** — if a paper is mis-coded or a link is broken, please let us know.

<div align="center">

If this list helps your research, please give it a ⭐!

[![Star History Chart](https://api.star-history.com/svg?repos=kweavr/awesome-agent-compression&type=Date)](https://star-history.com/#kweavr/awesome-agent-compression&Date)

</div>
