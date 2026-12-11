# Esquema del capítulo v0.2 — Peter Lang, colección LIDA

Sustituye a la v0.1. Sigue la línea coordinada de los dos autores: la charla DL2 (`DL2_2026_EN.pptx`) y el póster «Task Automation with an AI Voice Agent in ICALL: A CEFR-Anchored xAPI Profile at w3id.org/mllde» (`posters/cilidi-2027/`), que no se presenta en ningún congreso. Su título es el nombre de la línea común de Ricardo y Ana y se conserva tal cual.

**Título provisional:** Task Automation in ICALL: An Evidence-Centred Design of CEFR-Anchored xAPI Speaking Metrics
**Alcance (Ana, 11 dic. 2026):** todavía no se evalúa. Lo que existe son las IRI y las métricas del perfil xAPI para automatizar las tareas. La evaluación es el diseño que el modelo propone sobre ellas, en su siguiente ciclo SAM. El capítulo no afirma que se evalúe, y el título, el resumen y las palabras clave se ajustaron a ese alcance (aprobados por Ana el 11 dic. 2026).
**Marco metodológico:** investigación en ciencia del diseño (design science research), con el evidence-centred design (ECD) para el paso de los descriptores a las fichas de evidencia, y evaluación ex ante del artefacto. Las referencias están por comprobar.
**Sin el símbolo ≠ en el título ni en el texto:** los buscadores no lo leen (decisión de los autores, 11 dic. 2026). El título de la charla del 3 de diciembre se queda como se dio.
**Palabras clave (EOI):** evidence-centred design; Experience API (xAPI); Common European Framework of Reference for Languages (CEFR); AI governance; mobile-first language learning
**Autores:** Ana Eslava-Graterol y Ricardo Casañ-Pitarch, Universitat Politècnica de València (UPV)
**Aportación de cada autor:** Ricardo, la automatización de tareas con IA. Ana, las métricas y el perfil xAPI.
**Volumen:** obra colectiva en la colección LIDA (Language in the Digital Age) de Peter Lang. El texto tiene que ser original e inédito, y no puede estar en evaluación en otra parte. Pasa revisión por pares.
**Lector:** lingüistas y profesionales. xAPI, LRS (learning record store) y el motor (determinista) se explican en palabras llanas la primera vez que aparecen. Las IRI y las sentencias van en tablas.
**Estilo:** Peter Lang, British English. Las citas, en Harvard (opción 2), pendiente de que Ana lo confirme.
**Extensión de trabajo:** unas 7.500 palabras sin la bibliografía. Es provisional hasta que llegue la norma del editor.

Estado: propuesta para aprobación. No se redacta hasta que Ana la apruebe.

---

## 1. Introduction: when the tutor is an AI (≈ 700) · conjunta
Diapositivas 3 a 5. Las apps muestran actividad (minutos, rachas, puntos), no logro. Hace falta saber qué puede hacer el alumno, con una evidencia comprobable y anclada en el MCER. La pregunta del capítulo: cómo adaptar la práctica a cada alumno sin que la IA decida por él.
**Fuentes:** Council of Europe (2020).

## 2. Theoretical framework: from drills to automated tasks (≈ 1.500) · Ricardo
Diapositivas 7 a 11.
2.1 Aprendizaje frente a adquisición: los ejercicios cerrados frente a las tareas (Krashen 1982).
2.2 El ciclo IPO (input, processing, output): entrada, procesamiento y producción (Gass 1997).
2.3 Del CALL (computer-assisted language learning, aprendizaje de lenguas asistido por ordenador) de opciones cerradas al ICALL (intelligent CALL) en lenguaje natural.
2.4 La IA generativa como sistema comunicativo.
2.5 Una tarea real, automatizada: la IA prepara la misión, el agente de voz conversa y llegan los ejercicios de refuerzo. La IA genera la tarea y una persona decide el nivel.
**Fuentes:** Krashen (1982); Gass (1997); para reforzar, Swain (output) y Schmidt (noticing), por comprobar.

## 3. The MLLDE model: open, but governed (≈ 1.300) · conjunta
Diapositivas 12 a 14. La persona en el loop al principio (la especialista diseña la base, las fichas de evidencia y los guardarraíles) y al final (la IA compara, el motor (determinista) calcula y una persona acepta el nivel). Un turno completo, paso a paso.
**Fuentes:** definición de HITL (human in the loop, persona en el bucle); registro de agentes; registro v0.8.3 (medir no es decidir, de forma acumulativa).

## 4. From a CEFR can-do to an auditable record (≈ 1.400) · Ana
Diapositivas 15 a 17. El recorrido can-do → identificador → IRI → sentencia xAPI → LRS. Un descriptor paso a paso (en.spk.b1.give-reasons). Los 166 identificadores bajo w3id.org/mllde y las tres plantillas: adapted, completed-measurement y progressed-level. Cómo se reconstruye una decisión desde el LRS.
**Fuentes:** perfil v0.8.3 (166 IRI: 164 en el registro más 2 del perfil, comprobado); IEEE 9274.1.1-2023; w3id, PR #7352.

## 5. Governance norms (≈ 900) · conjunta
Diapositiva 18. Las seis normas: transparencia (art. 50 de la Ley de IA), sin emociones (art. 5), privacidad, estabilidad, el arnés y la persona en el loop.
**Fuentes:** Reglamento (UE) 2024/1689; Almela y Ferre Fuertes (LIDA vol. 5) sobre el sesgo de los LLM al juzgar.

## 6. The limit: pronunciation (≈ 1.200) · Ana · no estaba en la charla
La confianza del ASR (automatic speech recognition, reconocimiento automático del habla) es una puerta de 0,70, no una puntuación. Tres niveles de evidencia. Las 10 métricas acústicas, ya definidas como extensiones xAPI. El sesgo de acento. Qué falta para que la pronunciación entre en la banda.
**Fuentes:** base de Okim Kang; Rallo Fabra (LIDA vol. 5, cap. 10); registro v0.8.3.

## 7. Conclusions (≈ 500) · conjunta
Diapositiva 20. La aportación (automatización de tareas sujeta por un arnés) y la propuesta (métricas xAPI ancladas en el MCER para la transparencia, la trazabilidad y la gobernanza).

**Total aproximado:** 7.500 palabras.
