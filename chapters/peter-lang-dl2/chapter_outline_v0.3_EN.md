# Chapter outline v0.3: proposal fitted to the LIDA series profile

English version of `esquema_capitulo_v0.3.md`. Based on the analysis of the five LIDA (Language in the Digital Age) volumes in `analisis_volumenes_LIDA.md`.

**Title (as entered in the EOI form):** Task Automation in ICALL: An Evidence-Centred Design of CEFR-Anchored xAPI Speaking Metrics
**Keywords (as entered in the EOI form):** evidence-centred design; Experience API (xAPI); Common European Framework of Reference for Languages (CEFR); AI governance; mobile-first language learning
**Scope:** there is no assessment yet. The chapter presents a design of metrics for task automation and the plan to validate it. Assessment is the design the model proposes for its next SAM (successive approximation model) cycle.

## 1. How the chapter fits the series
| What LIDA asks for or shows | How the chapter meets it |
|---|---|
| Readers who are linguists and teachers; a practical tone (vol. 3) | It opens with a teacher's question: what evidence does an automated task leave, and who decides what it means for the learner's level? |
| A "non-technocentric" approach, situated practice and expert mediation (vol. 4) | The AI automates and a person decides. xAPI is the means, not the topic |
| The machine produces and the person remains central (vols. 1, 4 and 5) | This is the chapter's thesis |
| An instrument derived through content analysis, published with a validation plan and no data (vol. 4, ch. 3, PAATS) | Same format: CEFR descriptors → evidence cards → metrics, plus the validation plan |
| Gaps in the series: learning analytics, CEFR, ECD (evidence-centred design), AI governance | The chapter covers all of them |
| Continuity with the DL2 research group (vol. 3) | It cites Ricardo's ch. 9 and Gómez González's ch. 7 |

## 2. Revised abstract (for the EOI, to be approved)
Generative AI voice agents now let learners practise speaking outside the classroom, and they can automate practice tasks that once needed a teacher. For language teachers this raises a practical question: what evidence does an automated task leave, and who decides what it means for the learner's level? This chapter proposes a design that keeps that decision with a person. Following evidence-centred design, a language-acquisition specialist turned 382 CEFR (Common European Framework of Reference for Languages) can-do descriptors into evidence cards. These became a set of CEFR-anchored speaking metrics, published as an xAPI (Experience API) profile of 166 identifiers at w3id.org/mllde, so that each automated task leaves a record that teachers and researchers can inspect outside the app. The chapter presents the design within MLLDE (Mobile Language Learning Design Environment), a mobile-first language learning design model. It shows how the metrics support task automation and sets out the assessment design the model builds on them: an AI agent compares, the engine (deterministic) calculates and a person accepts the level. It closes with a validation plan and with the main limit, pronunciation, which cannot yet be measured against the knowledge base without accent bias.

## 3. Structure (about 7,000 words; adjusted when the editors' limit arrives)
| No. | Section | Content | Precedent or source in the series | Authors | Words |
|---|---|---|---|---|---|
| 1 | Introduction | The teacher's question; the gap; the research questions | Vol. 1, ch. 1 (the person remains central); vol. 4 (non-technocentric framing) | Joint | 650 |
| 2 | From drills to automated tasks | Learning and acquisition; the IPO (input, processing, output) cycle; from CALL (computer-assisted language learning) to ICALL (intelligent CALL); generative AI; the precedent in gamification | Vol. 3, ch. 9 (Ricardo) | Ricardo | 1,100 |
| 3 | Method | Design science research; ECD; deductive content analysis of the descriptors | Vol. 4, ch. 3 (PAATS) | Ana | 700 |
| 4 | From can-do to evidence card to metric | The ECD layers; one descriptor step by step; the 166 identifiers | — | Ana | 1,100 |
| 5 | What is automated and what is not | The four ECD processes: what the AI automates and what stays with a person | — | Ricardo and Ana | 900 |
| 6 | Governance | Human in the loop; EU AI Act (Annex III, point 3; Articles 14, 50 and 5); the harness | Vol. 5, ch. 2 (LLM bias when judging); vol. 5, ch. 1 (tone and emotion) | Joint | 800 |
| 7 | The limit: pronunciation | The ASR (automatic speech recognition) gate; three evidence tiers; accent bias; mobile constraints (short turns, noisy audio) | Vol. 5, ch. 10 (Rallo Fabra); vol. 3, ch. 7 (Gómez González); Kang's work | Ana | 1,000 |
| 8 | Validation plan and limitations | Double coding of a sample of descriptors (kappa); conformance with IEEE 9274.1.1-2023; an illustrative case; limitations stated | Vol. 4, ch. 3 (validation plan) | Joint | 550 |
| 9 | Conclusion: what the design offers teachers | — | — | Joint | 200 |

## 4. What to avoid
- Presenting xAPI as the main topic or explaining it in technical jargon.
- Claiming that learners are assessed or that the metrics are validated.
- Using pilot or LRS (learning record store) data (rule in AGENTS.md).
- Adding elements the model does not have, such as Ricardo's pyramid of game elements.
- The ≠ symbol and URLs in the title.
