# K11 Layer 2 · Answerability in AI Systems

**A system is answerable when, for each consequential effect, the right information reaches a named party who has the authority and the duty to respond, and something follows if they do not.**

The [11 Key Dimensions](README.md) measure whether an AI system works and produce the evidence. Answerability asks the next question: **if the system is wrong, who is required to correct it, with what information, and with what power?** A system can be fully explainable and still leave nobody obligated to respond when it causes harm. That is the *answerability gap*.

| | Layer 1 · Quality (11 Key Dimensions) | Layer 2 · Answerability |
|---|---|---|
| Question | Does it work, and can we prove it? | If it's wrong, who must respond, and can they? |
| Unit | The AI system | The whole arrangement: system, people, authority, appeals, repair |
| Form | Dimensions you measure | Eight tests, each with a red line that blocks release |
| Scope | Any AI system | Consequential systems |

**Measure, then answer:** K11 produces the evidence; answerability decides whether that evidence reaches someone who must act on it.

---

## The four conditions

All four must hold together. They are non-compensatory: strength in one cannot make up for the absence of another.

| # | Condition | Meaning | Fails when |
|---|---|---|---|
| 1 | **Informational sufficiency** | The information needed to explain what happened exists and can be reached in time to matter | Records exist but cannot be assembled when a response is needed |
| 2 | **Located obligation** | A duty to respond rests on a named party, rather than on an office, a committee or a process, and is assigned before harm, not after | Responsibility is only "assigned" during an incident inquiry |
| 3 | **Effective authority** | That party has the competence, independence, time and power to act, including to halt, restrict or withdraw the system | The party can only rubber-stamp, or can see the problem but cannot act |
| 4 | **Enforceable consequence** | Some forum can require a response and impose a consequence for not giving one | The organization holds every document and can still decline to act |

The governing artefact is an **answerability statement**: a document with one clause per test. A clause that cannot be completed is itself the finding.

---

## The eight tests

Each test asks a question in plain language and carries a **red line**: a finding that blocks consequential deployment on the terms proposed, whatever the other tests show.

| # | Test | Governing question | Red line | K11 evidence |
|---|---|---|---|---|
| 1 | **Purpose and legitimate use** | Is there a human need this system addresses, under lawful authority, by proportionate means, within uses supported by evidence? | No legitimate purpose can be stated without reference to the technology itself | 5 |
| 2 | **Human authority and nondelegable judgment** | Does consequential judgment remain with people who have competence, independence, power to intervene and a duty to answer? | Consequential action with no identified party holding both stop authority and a duty to use it | 9, 11 |
| 3 | **Evidence proportional to consequence** | Does the strength of evidence rise with consequence, uncertainty, exposure, vulnerability and difficulty of repair? | The evidence plan cannot state what would count as disconfirmation | 1–8, 11 |
| 4 | **Affected persons** | Have the people who bear the consequences been identified, consulted and treated as a source of evidence rather than of complaint? | A vulnerable population is affected, with no route by which its experience can change the system | 7 |
| 5 | **Limits and causal traceability** | Can data, objectives, model behaviour, human decisions and downstream consequences be reconstructed, and are the system's boundaries enforced? | A consequential decision cannot be reconstructed after the fact | 4, 11 |
| 6 | **Contestability and remedy** | Can an affected person challenge the action, get meaningful review, correct the record and receive remedy? | No accessible route to human review by a party with authority to reverse the action | 11 |
| 7 | **Institutional memory and learning** | Do incidents, near misses, overrides and affected people's experience survive staff and product changes as lasting correction? | A previously fixed harm recurs with no regression control in place | 6, 9, 11 |
| 8 | **Repair** | When consequences exceed legitimate authority, does the institution restore what it can, and change or relinquish the system? | The stated withdrawal conditions are met, and the system is not withdrawn | 11 |

The last column shows which K11 dimensions supply the evidence a test examines. K11 measures; the test decides whether that evidence is enough and whether someone must act on it.

---

## The gate

There is no score and no averaging. Findings lead to one of four outcomes:

| Finding | Outcome |
|---|---|
| No red lines | **Proceed**, with any findings tracked as time-bound fixes against a named owner |
| Red line on tests 3, 4, 5, 6 or 7 | **Restrict**: reduced scope or volume, or a suspended class of action, enforced and time-bound while the failure is fixed |
| Red line on test 1 (purpose), 2 (authority) or 8 (repair) | **Block or withdraw**: restriction cannot cure these, because narrowing a system does not create a legitimate purpose, a party with stop authority, or a withdrawal |

## When to apply the tests

1. **Concept review:** before development commits resources
2. **Procurement:** when a system is bought, answerability must be secured in the contract (evidence access, audit rights, notice of model changes, remedy obligations); it cannot be added afterwards
3. **Release**
4. **Material change:** model replacement, threshold changes, expansion to new populations
5. **Incident**

## Scope and limits

- **For consequential systems only:** those that materially affect a person's rights, resources, safety, health, employment, education, liberty or access to essential services, or that act in the world with limited reversibility. Applying the full gate to low-stakes drafting tools would be disproportionate.
- **Not yet validated:** the framework is analytically derived and practitioner-informed. It has not been tested against checklist-based assurance, and inter-rater reliability has not been measured.
- **Weaker** for open-weight models deployed by parties with no relationship to the developer, for systems crossing jurisdictions with incompatible remedy regimes, and where the deploying institution is itself the source of harm.
- **Builds on** established accountability theory. What is new is the conjunction of the four conditions, the eight tests and the non-compensatory gate.

---

## Source

Developed in full in:

> Jadhav, K. A. (2026). *Karmic Intelligence in the Algorithmic Age: How Artificial Intelligence, Algorithms, and Attention Shape Human Consciousness* (Answerable Systems, Book 1). Vedantic Psychology Research Press. eBook ISBN 979-8-9973995-2-8. [Author page](https://www.amazon.com/author/kavita-arjun-jadhav)

A formal paper, *The Answerable Systems Framework*, is in preparation.

Licensed under [CC BY 4.0](LICENSE), like the rest of this repository.
