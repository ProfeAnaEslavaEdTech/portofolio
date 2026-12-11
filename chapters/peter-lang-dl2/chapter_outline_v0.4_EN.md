# Chapter outline v0.4

Replaces v0.3. Title and keywords as sent in the EOI on 11 December 2026. Abstract written in plain English at about B2 level, checked against the *editor* and *paper-editorial-review* criteria. Still to be approved by Ana and Ricardo.

**Title:** Task Automation in ICALL: An Evidence-Centred Design of CEFR-Anchored xAPI Speaking Metrics
**Authors:** Ana Eslava-Graterol and Ricardo Casañ-Pitarch, Universitat Politècnica de València (UPV)
**Keywords:** evidence-centred design; Experience API (xAPI); Common European Framework of Reference for Languages (CEFR); AI governance; mobile-first language learning
**Series:** Language in the Digital Age (LIDA), Peter Lang. British English; Harvard references (to be confirmed with the full guidelines).
**Length:** about 7,000 words without references, adjusted when the editors' limit arrives.
**Scope:** no learners are assessed yet. The chapter presents a design of metrics for task automation, the assessment design the model proposes on top of them and a plan to validate them.

## Abstract
AI voice agents can now hold an open conversation with a learner, and this makes it possible to automate speaking practice outside the classroom. It also raises a question that matters to every language teacher: when a task runs without a teacher, what evidence does it leave, and who decides what that evidence says about the learner's level? In this chapter we propose a design that answers both questions. Using evidence-centred design, we turned 382 can-do descriptors from the CEFR (Common European Framework of Reference for Languages) into evidence cards and then into speaking metrics, which the system records as xAPI (Experience API) statements. Teachers and researchers can read these records outside the app. We place the design within MLLDE (Mobile Language Learning Design Environment), a model for mobile-first language learning, and show how the metrics support task automation. In the assessment design that the model proposes, the AI compares what the learner says with the descriptors, the engine (deterministic), a program that always applies the same published rules, calculates a band, and a person accepts the level. We end with a plan to validate the metrics and with their main limit: pronunciation cannot yet be measured against the knowledge base without accent bias.

## Research questions
- **RQ1.** How can CEFR can-do descriptors become evidence that an automated speaking task records in a way anyone can audit? → answered in section 4.
- **RQ2.** Which parts of an automated speaking task can the AI carry out, and which must stay with a person? → answered in sections 5 and 6.
- **RQ3.** What evidence is still missing before pronunciation can enter the band without accent bias? → answered in section 7.

## Sections
| No. | Heading | Purpose and main points | Sources | Authors | Words |
|---|---|---|---|---|---|
| 1 | Introduction: when the tutor is an AI | The teacher's question. Apps show activity (minutes, streaks, points), not what the learner can do. The gap in the literature and in the series. The three research questions and the chapter map. | Council of Europe (2020); Gallego-Hernández (2024, LIDA 1, ch. 1) on the human at the centre; Vargas-Sierra and Monteagudo Medina (2026, LIDA 4) on a non-technocentric view | Joint | 650 |
| 2 | From drills to automated tasks | Learning and acquisition; the IPO (input, processing, output) cycle; from CALL (computer-assisted language learning) with closed options to ICALL (intelligent CALL) in natural language; generative AI as a communicative system; what a task is and how AI can now run one. | Krashen (1982), cited with its critiques; Gass (1997); Swain and Schmidt (to check); Casañ Pitarch (2024, LIDA 3, ch. 9) | Ricardo | 1,100 |
| 3 | Method | Design science research as the frame. Evidence-centred design for the descriptor work. Deductive content analysis of the 382 descriptors. What is designed, what is not claimed, and why there are no learner data. | Peffers et al. (2007); Mislevy, Steinberg and Almond (2003); Calvo-Ferrer and Muñoz-Villena (2026, LIDA 4, ch. 3) as a precedent | Ana | 700 |
| 4 | From can-do to evidence card to metric | The ECD layers in MLLDE: domain, student, evidence and task models. One descriptor step by step (en.spk.b1.give-reasons). How a metric is recorded as an xAPI statement and kept in an LRS (learning record store). Answers RQ1. | xAPI profile v0.8.3 and IRI registry; IEEE 9274.1.1-2023 | Ana | 1,100 |
| 5 | What is automated and what is not | The four processes of an assessment system: activity selection, presentation, response processing and summary scoring. The AI automates the first three in practice. Summary scoring is the proposed design. The level decision stays with a person. Answers RQ2. | Almond, Steinberg and Mislevy (2002, to check); poster and talk | Ricardo and Ana | 900 |
| 6 | Governance: who holds the decision | Human in the loop. EU AI Act: Annex III, point 3 (education, high risk), Article 14 (human oversight), Article 50 (transparency) and Article 5 (no emotion recognition in education). The harness that keeps each agent in its role. Answers RQ2. | Regulation (EU) 2024/1689 (application dates to check); Almela and Ferre Fuertes (2026, LIDA 5, ch. 2); Giménez-Moreno (2026, LIDA 5, ch. 1) | Joint | 800 |
| 7 | The limit: pronunciation | ASR (automatic speech recognition) confidence as a gate, not a score. The three evidence tiers. Accent bias in people and in AI. Mobile constraints: short turns and noisy audio. Answers RQ3. | Kang's work (verified entries only); Rallo Fabra (2026, LIDA 5, ch. 10); Gómez González (2024, LIDA 3, ch. 7) | Ana | 1,000 |
| 8 | Validation plan and limitations | Double coding of a sample of descriptors with an agreement index (kappa). Conformance with IEEE 9274.1.1-2023. An illustrative case with synthetic data. Argument-based validity for the level decision. Stated limitations. | Kane (2013, to check); Calvo-Ferrer and Muñoz-Villena (2026) | Joint | 550 |
| 9 | Conclusion: what the design offers teachers | Answers to the three questions in plain terms. What a teacher gains: evidence they can read, and a decision that stays theirs. | — | Joint | 200 |
| | **Total** | | | | **7,000** |

## Still to decide or check
- Whether Ricardo does the double coding (section 8 reports a result or only a plan).
- References marked "to check", and Ricardo's chapter pages.
- The intelligibility floor in `ext/level-decision` against "pronunciation does not enter the band" (section 7).
- Reference style and word limit, from the full guidelines.
