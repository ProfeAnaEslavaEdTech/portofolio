# Esquema del capítulo v0.3: propuesta ajustada al perfil de LIDA

> Sustituido por `chapter_outline_v0.4_EN.md` el 11 de diciembre de 2026.

Sustituye a la v0.2 si Ana y Ricardo la aprueban. Parte del análisis de los cinco volúmenes (`analisis_volumenes_LIDA.md`).

**Título (en el formulario de la EOI):** Task Automation in ICALL: An Evidence-Centred Design of CEFR-Anchored xAPI Speaking Metrics
**Palabras clave (en el formulario de la EOI):** evidence-centred design; Experience API (xAPI); Common European Framework of Reference for Languages (CEFR); AI governance; mobile-first language learning
**Alcance:** todavía no se evalúa. El capítulo presenta un diseño de métricas para automatizar tareas y el plan para validarlo. La evaluación es el diseño que el modelo propone en su siguiente ciclo SAM.

## 1. Cómo encaja en el perfil de la serie
| Lo que pide o muestra LIDA | Cómo lo cumple el capítulo |
|---|---|
| Lectores lingüistas y docentes; tono práctico (vol. 3) | Arranca con la pregunta de quien enseña: qué evidencia deja una tarea automatizada y quién decide qué significa para el nivel |
| Enfoque «no tecnocéntrico», práctica situada, mediación experta (vol. 4) | La IA automatiza y la persona decide. xAPI es el medio, no el tema |
| La máquina produce y la persona sigue siendo central (vols. 1, 4 y 5) | Es la tesis del capítulo |
| Instrumento derivado por análisis de contenido con plan de validación, publicado sin datos (vol. 4, cap. 3, PAATS) | Mismo formato: descriptores del MCER → fichas de evidencia → métricas, más el plan de validación |
| Huecos de la serie: analítica de aprendizaje, MCER, ECD, gobernanza de la IA | El capítulo los cubre todos |
| Continuidad con el grupo DL2 (vol. 3) | Cita el cap. 9 de Ricardo y el cap. 7 de Gómez González |

## 2. Resumen ajustado (para la EOI, pendiente de aprobación)
Generative AI voice agents now let learners practise speaking outside the classroom, and they can automate practice tasks that once needed a teacher. For language teachers this raises a practical question: what evidence does an automated task leave, and who decides what it means for the learner's level? This chapter proposes a design that keeps that decision with a person. Following evidence-centred design, a language-acquisition specialist turned 382 CEFR (Common European Framework of Reference for Languages) can-do descriptors into evidence cards. These became a set of CEFR-anchored speaking metrics, published as an xAPI (Experience API) profile of 166 identifiers at w3id.org/mllde, so that each automated task leaves a record that teachers and researchers can inspect outside the app. The chapter presents the design within MLLDE (Mobile Language Learning Design Environment), a mobile-first language learning design model. It shows how the metrics support task automation and sets out the assessment design the model builds on them: an AI agent compares, the engine (deterministic) calculates and a person accepts the level. It closes with a validation plan and with the main limit, pronunciation, which cannot yet be measured against the knowledge base without accent bias.

## 3. Estructura (unas 7.000 palabras; se ajusta cuando llegue la norma)
| N.º | Sección | Contenido | Precedente o fuente en la serie | Autoría | Palabras |
|---|---|---|---|---|---|
| 1 | Introduction | La pregunta del docente; el hueco; las preguntas de investigación | Vol. 1, cap. 1 (la persona sigue siendo central); vol. 4 (marco no tecnocéntrico) | Conjunta | 650 |
| 2 | From drills to automated tasks | Aprendizaje y adquisición; ciclo IPO; del CALL al ICALL; IA generativa; antecedente en la gamificación | Vol. 3, cap. 9 (Ricardo) | Ricardo | 1.100 |
| 3 | Method | Ciencia del diseño; ECD; análisis de contenido deductivo de los descriptores | Vol. 4, cap. 3 (PAATS) | Ana | 700 |
| 4 | From can-do to evidence card to metric | Capas del ECD; un descriptor paso a paso; los 166 identificadores | — | Ana | 1.100 |
| 5 | What is automated and what is not | Los cuatro procesos del ECD: qué automatiza la IA y qué queda en manos de una persona | — | Ricardo y Ana | 900 |
| 6 | Governance | Persona en el loop; Ley de IA (anexo III, punto 3; arts. 14, 50 y 5); el arnés | Vol. 5, cap. 2 (sesgo de los LLM al juzgar); vol. 5, cap. 1 (tono y emoción) | Conjunta | 800 |
| 7 | The limit: pronunciation | Puerta del ASR; tres niveles de evidencia; sesgo de acento; restricciones del móvil (turnos cortos, ruido) | Vol. 5, cap. 10 (Rallo Fabra); vol. 3, cap. 7 (Gómez González); base de Kang | Ana | 1.000 |
| 8 | Validation plan and limitations | Doble codificación de una muestra de descriptores (kappa); conformidad con IEEE 9274.1.1-2023; caso ilustrativo; límites declarados | Vol. 4, cap. 3 (plan de validación) | Conjunta | 550 |
| 9 | Conclusion: what the design offers teachers | — | — | Conjunta | 200 |

## 4. Lo que hay que evitar
- Presentar xAPI como tema central o explicarlo con jerga técnica.
- Afirmar que se evalúa o que las métricas están validadas.
- Usar datos del piloto o del LRS (regla de AGENTS.md).
- Meter en el modelo elementos que no tiene, como la pirámide de Ricardo.
- El símbolo ≠ y las URL en el título.
