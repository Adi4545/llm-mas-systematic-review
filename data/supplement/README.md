# Supplementary checks on the original review

On 13 December 2026 an AI-assisted check compared the 15 Tier 1 records in [Appendix C.1](../../deliverables/Deliverable_F_Final_Review_Manuscript.md) with public source PDFs. It used versions available by the original 20 November cutoff. These are preprint checks. An independent second human extraction remains pending. The original classifications are retained to make the effect of each decision visible.

## Evidence for each comparison

Row numbers refer to the original comparison index. The source column links the checked version. The model and tool descriptions below identify the comparison under review. Identical tool access, model settings and realized inference cost across all runs remain unverified. “Token” denotes an explicit reasoning or generation budget comparison. A matched window, number of proposals or cost plot alone does not qualify.

| Row | Source and location | Model, task and comparator | Budget evidence and outcome |
|---|---|---|---|
| 1 | [Kim v3](https://arxiv.org/pdf/2512.08296v3), Fig. 2b and methods | OpenAI, Anthropic and Google families, Finance-Agent, centralized team vs solo | Token. Up to +80.8% relative. A best configuration, not a mean. |
| 2 | [Kim v3](https://arxiv.org/pdf/2512.08296v3), Fig. 2a | Same families, BrowseComp-Plus web search, decentralized vs solo | Token. +9.2% relative. |
| 3 | [Kim v3](https://arxiv.org/pdf/2512.08296v3), Fig. 2c | Same families, PlanCraft, four team structures vs solo | Token. Relative losses of 39–70%. |
| 4 | [Kim v3](https://arxiv.org/pdf/2512.08296v3), Fig. 2d | Same families, Workbench tool use vs solo | Token. Approximately −11% to +6% across structures. Mixed. |
| 5 | [Kim v3](https://arxiv.org/pdf/2512.08296v3), Fig. 2e–f | SWE-bench Verified and Terminal-Bench, team structures vs solo | Token. SWE losses of 2–15%, terminal results from −19% to +2%. Retain the combined mixed row here. The prediction accuracy in the original record measures a different endpoint. |
| 6 | [Tran & Kiela v2](https://arxiv.org/pdf/2604.02460v2), Table 1 | FRAMES and MuSiQue, four models, sequential vs solo | Token. At 1,000 thinking tokens the average is 0.379 vs 0.418. This pair represents one architecture. |
| 7 | [Tran & Kiela v2](https://arxiv.org/pdf/2604.02460v2), pp. 6–7 and context degradation experiment | Same QA tasks, 100-token floor and Qwen3-30B-A3B stress test | Token. Mixed coding combines a low budget and degraded access to context. The latter changes available information. |
| 9 | [Nguyen v1](https://arxiv.org/pdf/2610.23246v1), p. 9 | Debate vs self-consistency across 980 window and group settings | Window. Self-consistency matches or wins in 93%. That figure combines ties and losses. Equal total token consumption remains uncertain. |
| 10 | [Nguyen v1](https://arxiv.org/pdf/2610.23246v1), Table 17 | Qwen2.5-7B and Falcon3-7B, long chain of thought vs debate | Token. Debate leads in every displayed cell against long chain of thought. Coding this comparator alone gives a win. The original mixed label incorporates the separate self-consistency comparison. |
| 11 | [Smit v3](https://arxiv.org/pdf/2311.17371v3), Fig. 1 and Table 2 | GPT-3.5 and GPT-4, debate vs self-consistency and Medprompt | Cost curves and best configurations. Results vary. A common token budget across the pooled comparisons remains unconfirmed. |
| 14 | [Zhang v3](https://arxiv.org/pdf/2502.08788v3), Figs. 2–3 and Table 3 | Four models, nine benchmarks, debate vs CoT or self-consistency | Cost curves. The 20% win threshold refers to CoT. It cannot establish a matched self-consistency loss across all settings. |
| 17 | [Li v1](https://arxiv.org/pdf/2502.00674v1), Table 1 | AlpacaEval, WizardLM Self-MoA vs mixed proposers with Qwen aggregator | Proposal count. 59.1 vs 65.7. Different proposers can incur different inference costs. |
| 18 | [Li v1](https://arxiv.org/pdf/2502.00674v1), Tables 3 and 6 | Qwen and DeepSeek variants, MMLU, CRUX and MATH | Proposal count. The authors report a 3.8% average advantage for Self-MoA. The mixed task and task-specific comparisons have different aggregation rules. |
| 23 | [Chen v2](https://arxiv.org/pdf/2510.20963v2), Fig. 1b | GPT-4o-mini and Llama pair, competitive debate vs solo error detection | Token. Direction supports a loss. The magnitude of 15–19% in the matrix remains unconfirmed for this specific contrast. |
| 24 | [Chen v2](https://arxiv.org/pdf/2510.20963v2), Fig. 5 and Finding 5 | Same pair, collaborative debate vs SC@14 | Token. At about 14.7k tokens average F2 is 86.29 vs 81.98 or 77.36. The gain over earlier debate protocols uses a different comparator. |

Kim reports matched reasoning tokens and iteration constraints alongside architecture-dependent orchestration costs. This distinction applies to rows 1–5. For Chen, v3 appeared on 21 November, so this check uses v2.

## Sensitivity to the budget definition

With the original verdicts, restricting to rows 1–7, 10, 23 and 24 yields 3 wins, 3 losses and 4 mixed results in four studies. Scoring row 10 solely against its named comparator gives 4/10 wins. These post hoc checks describe sensitivity to classification. They do not establish equal realized costs. The original seven-study omission analysis appears in Table 9A.

## Coverage check

The following ranked first pages were retrieved on 13 December 2026. The exports preserve the returned fields, rank and identifiers. Rankings can change. This focused check looked for direct comparisons with compute-aware solo baselines. It did not repeat the full dual screening process.

- [OpenAlex query](https://api.openalex.org/works?search=multi-agent%20debate%20single-agent%20LLM%20token%20budget&per_page=25&select=id,title,doi,publication_date) and [25 results](openalex.json)
- [Crossref query](https://api.crossref.org/works?query.title=multi-agent%20debate%20single-agent%20LLM&rows=20&select=title,DOI) and [20 results](crossref.json)

The 45 raw hits include versions of the same work. OpenAlex results 1 and 2 were already screened as SR002 and SR008. Result 20, Recursive Collective Intelligence, is dated 24 November, beyond the original cutoff.

**One directly relevant candidate confirmed at full text.** [Wang et al., EMNLP 2024](https://aclanthology.org/2024.emnlp-main.1112.pdf), Figure 3, compares chain-of-thought self-consistency with debate across five datasets using both queries and tokens. The authors report stronger self-consistency performance with less budget. Its title and DOI are absent from the original screening ledger. Counting the paper illustratively as one additional non-win would give 3/16 (18.8%). That illustration assumes one aggregate comparison. Formal inclusion requires resolving the budget points, task-level units and overlap with other results.

Crossref results 2, 7 and 11 (also preprint 9) describe further direct comparisons in generation, education and screening. Their budget parity remains unresolved. Formal new inclusions and the resulting revised PRISMA totals therefore remain undetermined. The review estimates and the 124 references describe the original corpus.
