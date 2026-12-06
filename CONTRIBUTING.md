# Contributing to Awesome Agent Compression

Thanks for helping keep this list complete and accurate!

## Scope

We include interventions that **reduce the amount, resolution, or active availability of information along an agent's inference pathway while aiming to preserve task utility** — e.g. prompt / trajectory / tool-output compression, memory consolidation, skill distillation, observation pruning, KV-cache and latent-state compression, and compressed inter-agent communication. Standalone weight pruning or quantization is in scope only when studied as a change to agent information flow.

## Entry format

Place the paper under the section matching its **What** axis (the information object's role for its next consumer at intervention time) and the subsection matching its **How** axis. Keep entries ordered by year.

```markdown
* **Name** (Year), *"Full Paper Title"*. [![arXiv](https://img.shields.io/badge/arXiv-XXXX.XXXXX-b31b1b.svg)](https://arxiv.org/abs/XXXX.XXXXX) [![BibTeX](https://img.shields.io/badge/BibTeX-Link-lightgrey.svg)](references.bib#Lxx-Lyy)<br><sub>**Why** Cost · **What** trajectory · **How** periodic summary · **Who** system · **When** periodic</sub>
```

Optional badges, in this order after arXiv: venue, `Website`, `Code`:

```markdown
[![Website](https://img.shields.io/badge/Website-Link-1E5246.svg)](https://project.page)
[![Code](https://img.shields.io/badge/Code-GitHub-2ea44f.svg)](https://github.com/owner/repo)
```

## Five-axis coding guide

| Axis | Record | Values |
|:---|:---|:---|
| **Why** | The objective the authors state | `F` feasibility · `C` cost · `I` interference · `U` unresolved (multiple allowed, e.g. `C/I`) |
| **What** | Role of the object for its next consumer | initial input · working trajectory · evidence & tool output · persistent memory & skills · perceptual observation · model-side state · inter-agent message |
| **How** | Transformation and access path | selection & pruning · rewriting & synthesis · encoding & modality change · structure & state organization · offload & recovery · control policy / hybrid |
| **Who** | Component that decides to compress | system · controller · agent · memory manager · model component · compressor / retriever · sender / receiver |
| **When** | Phase and trigger | pre-run · inference · online / threshold / subgoal · per call / retrieval · post-episode · memory write · send / receive |

## Checklist

- [ ] The paper is in scope and not already listed.
- [ ] The entry is in the right section / subsection.
- [ ] A BibTeX entry is appended to `references.bib`, and the badge links to its line range.
- [ ] A row is added to `data/methods.csv`.

Issues and PRs: https://github.com/kweavr/awesome-agent-compression
