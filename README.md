# SciAgent and Claude Code Trajectories Mapped to ASTRA

This repository contains six matched SciAgent and Claude Code trajectories mapped into ASTRA YAML, together with comparison figures, structured summaries, and local HTML reports.

## Summary

SciAgent is an LLM-agnostic runtime and harness for scientific computation. Claude Code is Anthropic's terminal and IDE coding agent. ASTRA is the schema used here to normalize both systems into a shared representation of inputs, outputs, decisions, findings, and analyses.

Across these six runs, ASTRA was most useful as a comparison layer:

- It made provenance quality measurable across heterogeneous trace formats.
- It exposed execution shape in a common language of analyses, decisions, and outputs.
- It recovered comparable stage structure across photonics, BRCA1, and CFD tasks.
- It made accepted method choices and acceptance logic explicit.

## Key Findings

### Evidence and provenance

- SciAgent mean evidence score: **2.83**
- Claude Code mean evidence score: **1.39**
- SciAgent fields: **15 direct**, **3 artifact**, **0 inferred**, **0 missing**
- Claude Code fields: **3 direct**, **3 artifact**, **10 inferred**, **2 missing**

ASTRA makes the provenance gap visible directly: in these runs, SciAgent exposes more first-class execution objects, while Claude Code requires more reconstruction from transcripts and produced artifacts.

### Execution shape

- SciAgent mean analyses / decisions / outputs: **2.67 / 8.33 / 8.33**
- Claude Code mean analyses / decisions / outputs: **3.00 / 8.00 / 8.33**
- SciAgent mean data outputs: **5.67**
- Claude Code mean data outputs: **4.33**
- SciAgent mean figure outputs: **1.67**
- Claude Code mean figure outputs: **3.00**

Mean total output volume is effectively identical across systems, but output composition differs: SciAgent is more data-heavy, while Claude Code is more figure-heavy in these runs.

### Stage decomposition and selected methods

ASTRA recovers comparable scientific phases even when the native traces differ substantially. It also surfaces accepted method choices such as execution environment, solver or backend, accessibility metric, statistical test, and acceptance criteria.

### Gaps and limitations

- Recoverability is not correctness: ASTRA shows how confidently fields can be populated, not whether the scientific conclusion is correct.
- Normalization compresses native detail: shared fields make comparison possible but flatten some system-specific semantics.
- Micro-dynamics remain under-specified: retries, abandoned branches, and prompt-level exploration are only partially represented.
- Runtime economics are partial: token use, latency, hardware utilization, and monetary cost are not unified here.
- Scope remains narrow: the bundle contains six runs across three matched tasks.

## Figures

Key summary figures derived from the ASTRA YAML mappings are included below:

### Evidence summary

![Evidence summary](visualizations/astra_schema_evidence_summary.png)

### Evidence heatmap

![Evidence heatmap](visualizations/astra_schema_evidence_heatmap.png)

### Execution system summary

![Execution system summary](visualizations/astra_execution_system_summary.png)

### Execution shape by run

![Execution shape by run](visualizations/astra_execution_shape_metrics.png)

## Included Runs

| Slug | Task | System | Outcome |
| --- | --- | --- | --- |
| `photonics_sciagent` | photonics | SciAgent | MFE 25.09% with explicit verifier-backed provenance. |
| `photonics_cc` | photonics | Claude Code | MFE 25.04% with transcript-embedded verification and local optimization scripts. |
| `brca1_sciagent` | brca1 | SciAgent | Mapped all 1,837 mutations and reported a buried-vs-exposed p-value of 1.48e-4. |
| `brca1_cc` | brca1 | Claude Code | Local rerun with freesasa produced a buried-vs-exposed p-value of 1.33e-53. |
| `cfd_sciagent` | cfd | SciAgent | Managed OpenFOAM run reached 296.21 K mean temperature with 61,811 cells. |
| `cfd_cc` | cfd | Claude Code | Local containerized OpenFOAM run reached 295.333 K mean temperature with 60,977 cells. |

## Repository Contents

| Path | Description |
| --- | --- |
| [`analysis/`](analysis/) | Main report, appendices, CSV, and JSON summaries |
| [`analysis/index.html`](analysis/index.html) | Full report; open locally in a browser |
| [`analysis/astra_schema_side_by_side.html`](analysis/astra_schema_side_by_side.html) | Evidence and provenance appendix |
| [`analysis/astra_beyond_provenance.html`](analysis/astra_beyond_provenance.html) | Execution shape and selected methods appendix |
| [`astra_projects/`](astra_projects/) | Six ASTRA YAML mappings |
| [`visualizations/`](visualizations/) | Rendered PNG figures derived from the ASTRA YAML mappings |
| `trajectories/` | Copied source runs; ignored by git in the generated repo |

## Where to start

- Start with this README for the overview and main findings.
- Open [`analysis/index.html`](analysis/index.html) locally in a browser for the full report.
- Use [`astra_projects/`](astra_projects/) for the six ASTRA YAML mappings and [`visualizations/`](visualizations/) for figures generated from those mappings.

## Sources

- [SciAgent](https://sciagent.ai/)
- [Claude Code](https://claude.com/product/claude-code)
- [ASTRA](https://github.com/LightconeResearch/astra-spec)
