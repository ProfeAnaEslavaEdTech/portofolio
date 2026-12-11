# Capítulo Peter Lang (LIDA): requisitos, lo que hay y lo que falta

**EOI enviada por Ana el 11 de diciembre de 2026.** Ana pagó la cuota de ponente del taller. Falta confirmar si la gratuidad cubre también al coautor.
**Título provisional:** Task Automation in ICALL: An Evidence-Centred Design of CEFR-Anchored xAPI Speaking Metrics

**Alcance (Ana, 11 dic. 2026):** todavía no se evalúa. Lo que existe son las IRI y las métricas del perfil xAPI para automatizar las tareas. La evaluación es el diseño que el modelo propone sobre ellas, en su siguiente ciclo SAM. El capítulo no afirma que se evalúe, y el título, el resumen y las palabras clave se ajustaron a ese alcance (aprobados por Ana el 11 dic. 2026).
## 1. Requisitos conocidos

**De la convocatoria (EOI):** escrito en inglés. Original, inédito y sin estar en evaluación en otro sitio. Revisión por pares y aprobación editorial. Gratis para quien pagó la cuota de ponente. Las normas completas llegan solo a quien envía la EOI.

**De la guía de estilo de Peter Lang (British English):**
- Ortografía británica: -ise, -yse, *practise* como verbo.
- Citas: opción 1, notas al pie (humanidades), u opción 2, Harvard autor-fecha (ciencias sociales). Las dos según New Hart's Rules.
- Sin coma serial. Raya corta con espacios ( – ). Comillas simples, y dobles dentro de las simples.
- Sin negrita ni subrayado, salvo para distinguir niveles de subtítulo. Cursiva para el énfasis y los términos clave.
- Números hasta cien en letra. En cifras: porcentajes (*80 per cent*), fechas (*3 December 2026*), medidas, años y números de 100 o más (*2,000*).
- Citas de más de 40 palabras, en bloque sangrado y sin comillas.
- Los símbolos especiales se comunican al editor.
- Las citas en otra lengua llevan traducción al inglés entre corchetes.
- Remite a las Copyright Guidelines de Peter Lang, que no tenemos.

**Volúmenes de LIDA hasta hoy:** 1, traducción económica y traducción automática (obra colectiva, 2024). 2, interacción en videojuegos MOBA (monografía, 2024). 3, *Digital Language Learning: New Approaches and Methods* (obra colectiva, 2025). 4, interfaces digitales y traducción (obra colectiva, 2026). 5, *Transforming Language Learning and Communication Across Multilingual and Digital Contexts* (obra colectiva, 2026). Dos de los cinco son de traducción y dos de aprendizaje de lenguas.
**De la colección LIDA (volumen 5 como modelo):** capítulos con hallazgos empíricos o reflexión crítica, en lingüística aplicada, adquisición de segundas lenguas, pragmática, corpus o discurso. Unas 28 páginas por capítulo con la bibliografía (estimación propia). Incluye «Notes on Contributors», listas de figuras y de tablas.

**Línea temática del taller DL2 en la que se inscribe:** la principal es Assessment, Feedback and Learning Analytics. Ethics, Policy and Responsible AI in Language Education, y AI-Enhanced Language Teaching and Learning, son apoyos. Fuente: web oficial del DL2 (web.ua.es/en/dl2/jornadas-dl2/home.html).
**Plazo de los textos escritos:** 31 de mayo de 2027, según la búsqueda web. Por confirmar con las normas completas.

## 2. Pendiente de las normas completas
- Extensión del capítulo, en palabras o en páginas.
- Plantilla o formato de entrega (Word, estilos).
- Si el capítulo lleva resumen y palabras clave propios.
- Plazos de entrega, de revisión y de la versión final.
- Formato de figuras y tablas (resolución, color o blanco y negro).
- Formularios de copyright y de permisos, y la nota biográfica de cada autor.
- Cuál de las dos opciones de citas exige el volumen.

## 3. Lo que tenemos
- La línea común: el póster «Task Automation with an AI Voice Agent in ICALL: A CEFR-Anchored xAPI Profile at w3id.org/mllde» y la charla DL2 del 3 de diciembre de 2026.
- El modelo publicado: el perfil xAPI v0.8.3 y el registro de IRI (166 identificadores, w3id.org/mllde registrado el 1 de diciembre de 2026), el inventario de 382 descriptores con su ficha de evidencia, las normas de gobernanza y el registro de agentes.
- La base de Okim Kang para la pronunciación, con su estado de comprobación.
- Dos capítulos citables de LIDA vol. 5: Rallo Fabra (cap. 10) y Almela y Ferre Fuertes (cap. 2).
- El resumen, el título y las palabras clave de la EOI.

## 4. Lo que falta
1. **Método.** El capítulo es una propuesta de diseño, no un estudio empírico con alumnos. El método elegido es la ciencia del diseño (design science research) con el evidence-centred design (ECD), y así lo anuncia el título. Faltan sus fuentes comprobadas. Sin esta sección, un revisor de LIDA preguntará dónde está la investigación.
2. **Preguntas de investigación,** explícitas en la introducción.
3. **Revisión de la literatura** más allá de Kang: ICALL y agentes conversacionales, HITL (human in the loop) con una fuente académica y no solo IBM Think, xAPI en el aprendizaje de lenguas, y la evaluación automática del habla. Todas las referencias, comprobadas en el registro del editor.
4. **Evidencia que sostenga el modelo sin publicar resultados de auditoría,** que no son públicos. Opciones: un caso ilustrativo con datos sintéticos (una sesión y un descriptor), la reconstrucción de una banda paso a paso, o la conformidad del perfil con la norma IEEE 9274.1.1-2023.
5. **Permisos de figuras.** Las capturas de TK CoachAI (Talketika) necesitan permiso del propietario de la app. Las figuras propias (diagramas del modelo) no.
6. **Fuentes débiles de la charla, por sustituir o reforzar:** Symons (1988) para el ciclo IPO; Krashen (1982), citado reconociendo la crítica; Stryker (2025).
7. **Decisión sobre la inteligibilidad:** el mínimo de 4 en `ext/level-decision` frente a «la pronunciación no entra en la banda».
8. **Comprobar fuentes en estado Parcial:** Cai et al. (2025); Kang 2012 frente a 2013; Rallo Fabra (páginas y lectura).
9. **Nota biográfica** de cada autor.

## 5. Estructura propuesta: capítulo de investigación de diseño
| N.º | Sección | Contenido | Palabras |
|---|---|---|---|
| 1 | Introduction | Problema (actividad frente a logro), hueco, preguntas de investigación, mapa | 700 |
| 2 | Theoretical framework | Aprendizaje y adquisición; ciclo IPO; del CALL al ICALL; la IA generativa como sistema comunicativo; automatización de tareas | 1.300 |
| 3 | Method | Investigación basada en el diseño; qué se diseñó, con qué fuentes y cómo se valida; alcance (sin datos de alumnos) | 600 |
| 4 | The MLLDE model | Persona en el loop al principio y al final; la IA compara, el motor (determinista) calcula y una persona acepta el nivel | 1.200 |
| 5 | From a CEFR can-do to an auditable record | Recorrido can-do → LRS; 166 identificadores; caso ilustrativo de una banda reconstruida | 1.300 |
| 6 | Governance | Seis normas; el arnés | 800 |
| 7 | The limit: pronunciation | Puerta del ASR, tres niveles de evidencia, sesgo de acento, qué falta | 1.200 |
| 8 | Discussion and conclusions | Respuesta a las preguntas; límites; lo que hará el modelo en los ciclos SAM | 700 |
| | References | Harvard (si se confirma) | — |
| | Total | | 7.800 |
