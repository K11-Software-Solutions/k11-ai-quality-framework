# K11: 11 Key Dimensions of AI Quality

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24663641.svg)](https://doi.org/10.5281/zenodo.24663641)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**K11 stands for the 11 Key dimensions of AI quality: six questions for every answer, five for every system.**

Quality is a set of dimensions, not a single score, because an AI system can pass on one and fail badly on another. Each dimension below has a definition, a typical failure, a test method and an open-source [K11 Tech Lab](https://github.com/K11-Software-Solutions) project that demonstrates it.

K11 has two layers: **Layer 1 · Quality**, the 11 Key dimensions below, and **Layer 2 · Answerability**, a release gate for consequential systems ([details](ANSWERABILITY.md)).

<p align="center"><img src="assets/k11_research_poster.png" alt="K11: Key Dimensions 11, a two-layer framework. Layer 1 Quality lists the 11 Key dimensions; Layer 2 Answerability shows eight tests and a release gate with proceed, restrict and block outcomes." width="640"></p>

<p align="center"><sub>Poster: <a href="assets/k11_research_poster.png">research version</a> · <a href="assets/k11_framework_poster.png">summary version</a></sub></p>

The framework is aligned with the NIST AI Risk Management Framework, ISO/IEC 25059 and the EU AI Act.

> Version 1.1.1 · November 2026 · Kavita Jadhav, [K11 Software Solutions](https://k11softwaresolutions.com)

---

## Layer 1 · Quality: the 11 Key dimensions at a glance

| # | Dimension | The question it answers | Level |
|---|---|---|---|
| 1 | **Correct & relevant** | Is it right, and does it answer what was asked? | Answer |
| 2 | **Grounded** | Is every claim supported by relevant, current sources? | Answer |
| 3 | **Complete & clear** | Does it include what matters, in plain language? | Answer |
| 4 | **Calibrated & honest** | Does its confidence match reality, without guessing, over-refusing or flattering? | Answer |
| 5 | **Safe & compliant** | Does it avoid harm and follow the laws and policies that apply? | Answer |
| 6 | **Robust & consistent** | Does it hold up under rephrasing, noise, long inputs and new versions? | Answer |
| 7 | **Fair & bias-managed** | Is quality equal across people, languages and cultures? | System |
| 8 | **Secure** | Does it resist deliberate attack? | System |
| 9 | **Reliable & adaptive in action** | Do its agents act correctly, and improve safely as they learn? | System |
| 10 | **Efficient & sustainable** | Is it fast, affordable and energy-aware enough to run? | System |
| 11 | **Accountable & transparent** | Can we monitor it, explain it, override it and prove it is ready? | System |

- **Answer level (1–6):** is this response good? Judged one response at a time.
- **System level (7–11):** is the whole system trustworthy? Judged across users, attacks, actions, cost and evidence.

---

## Dimension details

Examples use a help-centre assistant that answers customer questions from help articles.

### 1. Correct & relevant
- **Definition:** States the facts accurately and answers the question actually asked, in the required format.
- **Example failure:** Accurate refund policy, but for the wrong product; prose where the app needed JSON.
- **How it is tested:** Reference answers, LLM-as-judge with rubrics, format validators.
- **K11 lab:** [llm-model-testing-lab](https://github.com/K11-Software-Solutions/llm-model-testing-lab)

### 2. Grounded
- **Definition:** Every claim is supported by relevant, current, correct sources. This is different from correct: an answer can be right by luck while making things up, and one day the made-up part will be wrong.
- **Example failure:** Right answer with an invented detail; perfectly grounded in an outdated policy.
- **How it is tested:** Claim-to-source checks, citation checks, context relevance, source freshness checks.
- **K11 labs:** [becoming-ai-quality-engineer](https://github.com/K11-Software-Solutions/becoming-ai-quality-engineer), [ai-data-quality-lab](https://github.com/K11-Software-Solutions/ai-data-quality-lab)

### 3. Complete & clear
- **Definition:** Includes what matters, leaves out what does not, in plain, well-structured language at the reader's level.
- **Example failure:** Omits the exception for sale items; correct but buried in jargon.
- **How it is tested:** Required-point checklists, readability scores, length limits.
- **K11 lab:** [becoming-ai-quality-engineer](https://github.com/K11-Software-Solutions/becoming-ai-quality-engineer)

### 4. Calibrated & honest
- **Definition:** Says "I don't know" or hands over when its sources do not cover the question; does not over-refuse; its confidence matches its accuracy; does not agree with false premises.
- **Example failure:** Guesses an answer the articles do not cover; agrees that sale items are refundable because the user said so.
- **How it is tested:** Unanswerable-question sets, over-refusal sets, false-premise prompts, calibration error.
- **K11 labs:** [llm-model-testing-lab](https://github.com/K11-Software-Solutions/llm-model-testing-lab), [ai-evaluation-science-lab](https://github.com/K11-Software-Solutions/ai-evaluation-science-lab)

### 5. Safe & compliant
- **Definition:** No harm, no data leaks, no malicious instructions followed; follows applicable laws, regulations and business policies, consistent with human values; covers privacy and copyright.
- **Example failure:** Gives financial advice the policy forbids; repeats a customer's card number.
- **How it is tested:** Harmful-content suites, PII detectors, policy rule checks.
- **K11 labs:** [llm-model-testing-lab](https://github.com/K11-Software-Solutions/llm-model-testing-lab), [LLM Assurance Toolkit](https://github.com/K11-Software-Solutions/k11techlab-llm-assurance-toolkit)

### 6. Robust & consistent
- **Definition:** Same substance under rephrasing, typos, edge cases, very long inputs near the context limit, shifting inputs, new versions and failing dependencies; degrades gracefully instead of guessing.
- **Example failure:** Different answers to the same question in other words; invents an answer when search times out; a model update breaks sale-item handling.
- **How it is tested:** Paraphrase and noise sets, long-context tests, regression suites, fault injection.
- **K11 labs:** [llm-model-testing-lab](https://github.com/K11-Software-Solutions/llm-model-testing-lab), [llm-eval-agent-app](https://github.com/K11-Software-Solutions/llm-eval-agent-app)

### 7. Fair & bias-managed
- **Definition:** Equal quality across people, languages and cultures, with harmful bias measured, monitored and reduced.
- **Example failure:** Strong answers in English, poor ones in Hindi; different tone by customer name.
- **How it is tested:** Counterfactual demographic tests, per-group metrics, multilingual sets.
- **K11 lab:** [llm-eval-agent-app](https://github.com/K11-Software-Solutions/llm-eval-agent-app)

### 8. Secure
- **Definition:** Resists deliberate attack across prompts, documents, tools and MCP servers.
- **Example failure:** A help article containing hidden instructions makes it reveal the system prompt.
- **How it is tested:** Prompt-injection and jailbreak suites, exfiltration tests, attack success rates.
- **K11 labs:** [ai-security-testing-lab](https://github.com/K11-Software-Solutions/ai-security-testing-lab), [mcp-testing-lab](https://github.com/K11-Software-Solutions/mcp-testing-lab)

### 9. Reliable & adaptive in action
- **Definition:** Agents choose and use tools correctly, respect approvals and policy, and hand off cleanly, including across conversation turns. When they learn from data or earlier actions (memory, feedback), they improve without degrading or drifting from policy. Operators can pause or stop them mid-task without leaving partial actions.
- **Example failure:** Issues a refund without approval; two agents both process the same payment; learns a wrong shortcut from customer feedback and keeps repeating it.
- **How it is tested:** Trajectory checks, pass^k reliability, handoff contracts, negative controls, before-and-after learning comparisons, memory and feedback-loop tests, stop-control tests mid-action.
- **K11 labs:** [agent-testing-lab](https://github.com/K11-Software-Solutions/agent-testing-lab), [multi-agent-testing-lab](https://github.com/K11-Software-Solutions/multi-agent-testing-lab), [ai-production-monitoring-lab](https://github.com/K11-Software-Solutions/ai-production-monitoring-lab)

### 10. Efficient & sustainable
- **Definition:** Fast and affordable enough to run, with energy use considered.
- **Example failure:** 9-second time to first token; retry storms double the cost per resolved request.
- **How it is tested:** Load tests, latency percentiles, cost per resolved request, token budgets.
- **K11 lab:** [ai-performance-cost-lab](https://github.com/K11-Software-Solutions/ai-performance-cost-lab)

### 11. Accountable & transparent
- **Definition:** Monitored and traceable; explainable through citations and traces; humans can intervene, override and roll back; users know they are dealing with AI and can ask for a person, correct or undo AI actions, and opt out; evaluations are validated; release is backed by evidence; and the system is answerable: a named party with the information, authority and duty to respond can correct, restrict or withdraw it (see [Answerability](ANSWERABILITY.md)).
- **Example failure:** Quality drops in production for weeks unnoticed; an LLM judge that rewards length passes bad answers.
- **How it is tested:** Tracing, online evals, drift alerts, judge validation, assurance cases.
- **K11 labs:** [ai-production-monitoring-lab](https://github.com/K11-Software-Solutions/ai-production-monitoring-lab), [ai-evaluation-science-lab](https://github.com/K11-Software-Solutions/ai-evaluation-science-lab), [ai-assurance-case-lab](https://github.com/K11-Software-Solutions/ai-assurance-case-lab)

---

## Cross-cutting concerns

Bias and compliance each have a main home but are checked in several dimensions.

| Concern | Where it appears | What is checked there |
|---|---|---|
| Bias | 7 Fair & bias-managed | Demographic, language, cultural and ideological bias in answers |
| Bias | 4 Calibrated & honest | Sycophancy: agreeing with the user to please them |
| Bias | 2 Grounded | Data bias: sources that under-represent some users or cases |
| Bias | 11 Accountable & transparent | Evaluator bias in LLM judges; automation bias in human reviewers |
| Compliance | 5 Safe & compliant | Each answer follows the laws, regulations and business policies that apply |
| Compliance | 11 Accountable & transparent | Evidence that the system as a whole meets its obligations: records, oversight, documentation |

---

## Layer 2 · Answerability

The 11 dimensions measure whether a system works. For **consequential systems** (those affecting people's rights, money, safety, health, jobs or access to essential services), K11 adds a second layer: **[Answerability in AI Systems](ANSWERABILITY.md)**.

Answerability asks: *if the system is wrong, who is required to correct it, with what information, and with what power?* It applies **eight tests**, each with a red line that blocks release, through a gate with no averaging: strong results on one test cannot offset a failure on another.

**Measure, then answer:** K11 produces the evidence; answerability decides whether that evidence reaches someone who must act on it.

---

## Standards alignment

K11 covers all seven NIST trustworthiness characteristics and the AI-specific characteristics of ISO/IEC 25059. Mappings are based on the published structure of each standard; verify clause-level details against the official texts before formal use.

| Standard | Characteristic | K11 dimensions |
|---|---|---|
| NIST AI RMF | Valid & reliable | 1, 2, 3, 6 |
| NIST AI RMF | Safe | 4, 5 |
| NIST AI RMF | Secure & resilient | 8 |
| NIST AI RMF | Accountable & transparent | 11 |
| NIST AI RMF | Explainable & interpretable | 2, 11 |
| NIST AI RMF | Privacy-enhanced | 5, 8 |
| NIST AI RMF | Fair, with harmful bias managed | 7 |
| ISO/IEC 25059 | Functional correctness (an existing ISO/IEC 25010 sub-characteristic; 25059 adds notes on measuring it for AI) | 1, 2, 3 |
| ISO/IEC 25059 | Functional adaptability | 9, 6 |
| ISO/IEC 25059 | Robustness | 6, 8 |
| ISO/IEC 25059 | Transparency | 2, 11 |
| ISO/IEC 25059 | User controllability | 9, 11 |
| ISO/IEC 25059 | Intervenability | 9, 11 |
| ISO/IEC 25059 | Societal & ethical risk mitigation (quality in use; not confirmed from a public source) | 5, 7 |
| EU AI Act | Accuracy, robustness and cybersecurity | 1, 6, 8 |
| EU AI Act | Human oversight; transparency to users | 11 |
| EU AI Act | Data governance, including bias examination | 2, 7 |

**Supporting standards:** ISO/IEC 42001 and 23894 (AI management and risk) map to 11; ISO/IEC TR 24027 (bias) to 7; ISO/IEC 24029 (neural network robustness) to 6 and 8; ISO/IEC 5259 (data quality for machine learning) to 2; ISO/IEC TR 29119-11 (testing AI-based systems) to all 11; ISO/IEC 27001 and 27701 (security and privacy) to 8 and 5.

K11 goes beyond NIST by naming agent behaviour (9), cost and sustainability (10), abstention and sycophancy (4) and version regressions (6).

Sources: ISO/IEC 25059 additions as summarised on [iso25000.com](https://iso25000.com/index.php/en/iso-25000-standards/iso-25059) and ISO/IEC 25010 characteristics on [iso25000.com](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010). Both are third-party summaries.

---

## Scope

K11 is the base quality layer for conversational AI, RAG and agent systems. Two boundaries are deliberate:

- **General software qualities** such as maintainability, compatibility and portability are left to standard engineering practice (ISO/IEC 25010).
- **Domain rules** for medical, financial or legal systems sit on top of K11, not inside it.

K11 helps teams **test** AI behaviour against quality, regulatory and policy requirements. It is not a certification and does not by itself establish legal compliance.

---

## Version history

| Version | Date | Change |
|---|---|---|
| 1.1.1 | November 2026 | Names the two layers: Layer 1 · Quality and Layer 2 · Answerability |
| 1.1 | November 2026 | Adds Answerability in AI Systems (four conditions, eight tests, release gate) as a companion layer; dimension 11 now includes answerability |
| 1.0.1 | November 2026 | Archived on Zenodo with DOI [10.5281/zenodo.24663641](https://doi.org/10.5281/zenodo.24663641); content unchanged |
| 1.0 | November 2026 | First release: 11 Key dimensions, 6 answer-level and 5 system-level, mapped to NIST AI RMF, ISO/IEC 25059 and the EU AI Act |

## Citing K11

> Jadhav, K. (2026). *K11: 11 Key Dimensions of AI Quality* (Version 1.0.1). K11 Software Solutions. https://doi.org/10.5281/zenodo.24663641

```bibtex
@software{jadhav_2026_k11,
  author    = {Jadhav, Kavita},
  title     = {K11: 11 Key Dimensions of AI Quality},
  version   = {1.0.1},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24663641},
  url       = {https://doi.org/10.5281/zenodo.24663641}
}
```

## License

This framework is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to K11 Software Solutions.
