# Esquema del capítulo — Peter Lang, 1st DL2 International Workshop

> Sustituido por `esquema_capitulo_v0.2.md` el 11 de diciembre de 2026: los autores eligen seguir el hilo de la charla DL2.

**Título provisional:** Measure ≠ Decide: Auditable CEFR-Anchored Speaking Assessment with xAPI and a Human in the Loop
**Palabras clave enviadas en la EOI (el formulario pide de 3 a 5):** speaking assessment; AI governance; human in the loop; Common European Framework of Reference for Languages (CEFR); mobile-first language learning. Sustituyen a las seis de `EOI_Peter_Lang_DL2.md`, que se queda como se recibió.
**Autores:** Ana Eslava-Graterol y Ricardo Casañ-Pitarch (UPV, Universitat Politècnica de València)
**Volumen:** obra colectiva en la colección LIDA (Language in the Digital Age) de Peter Lang. El texto tiene que ser original e inédito, y no puede estar en evaluación en otra parte. Pasa revisión por pares y aprobación editorial.
**Lector de la colección:** lingüistas y profesionales, principiantes y avanzados (ISSN 2940-9306; editores: José Ramón Calvo-Ferrer, Jose Belda-Medina, Frederic Chaume Varela y Kristi Jauregi-Ondarra). Por eso el capítulo explica xAPI, LRS y el motor (determinista) en palabras llanas desde su primera aparición, y deja el detalle técnico para las tablas.
**Lengua del capítulo:** inglés británico, según las *Style Guidelines – British English* de Peter Lang (en esta carpeta).
**Citas:** opción 2 de la guía, Harvard autor-fecha (New Hart's Rules), propia de las ciencias sociales.
**Extensión de trabajo:** unas 7.000 palabras sin bibliografía. La guía de estilo no fija la extensión: la cifra es provisional y se reajusta en proporción cuando llegue la del editor.

**Normas de la guía que cambian el texto:** ortografía británica (-ise, -yse, *practise* como verbo, *behaviour*); sin coma serial; raya corta con espacios ( – ); comillas simples; sin negrita ni subrayado; números hasta cien en letra salvo porcentajes (*80 per cent*), fechas y medidas; *per cent* en dos palabras. El símbolo ≠ del título es un carácter especial: hay que avisar al editor al entregar.

Estado: propuesta para aprobación. No se redacta hasta que Ana la apruebe.

**Aportación de cada autor:** Ricardo Casañ-Pitarch, la automatización de tareas con IA. Ana Eslava-Graterol, las métricas y el perfil xAPI. En el capítulo, la automatización aparece como límite: qué automatiza la IA (la práctica y la comparación con la base) y qué no automatiza nunca (la decisión del nivel). El arnés y el recorrido can-do → sentencia xAPI ya los presenta el póster de CILiDi 2027, así que aquí no se repiten.
Reparto propuesto: Ricardo lleva las secciones 2 y 7. Ana lleva las 3, 4 y 6. La 1, la 5 y la 8 son conjuntas.

---

## 1. Introduction: who decides the level? (≈ 700 palabras)
La práctica oral con agentes de voz de IA (inteligencia artificial) fuera del aula y la pregunta de gobernanza: quién decide el nivel y con qué prueba. Tesis: separar medir de decidir. Mapa del capítulo.
**Fuentes:** charla DL2 del 3 dic. 2026 (pestaña «La charla» de `tk-coachai-mllde.html`); Kang, Bae y Miao (2025) para situar la evaluación oral automática.

## 2. Measure ≠ Decide: three roles, one decision (≈ 1.100)
La IA compara la transcripción con la base y localiza los descriptores. El motor (determinista) calcula la banda de 0 a 10 con reglas publicadas. Una persona revisa el panel y acepta el nivel. Por qué el rol lo fija el código y no los parámetros del modelo (principio de invariancia de rol). Una sesión no fija el nivel: la decisión es acumulativa.
**Fuentes:** registro de IRI (identificadores internacionalizados de recursos) v0.8.3, changelog v0.8 (Measure ≠ Decide acumulativo, banda global ×5 + analíticas ×2, pool 130 sin pronunciación / 150 con ella); registro de agentes (`governance/html/registro-agentes.html`, con enlace a cada ficha y a `#tk-coach-engine`).

## 3. The evidence base: CEFR descriptors as evidence cards (≈ 800)
Cómo una especialista en adquisición de lenguas convierte 382 descriptores del MCER (Marco Común Europeo de Referencia para las Lenguas) en fichas de evidencia: 115 de gramática, 96 de vocabulario, 100 de expresión oral y 71 de mediación (suman 382). Qué cuenta como «descriptor objetivo localizado». Breve: el paso can-do → IRI → sentencia ya es el núcleo del póster de CILiDi y aquí solo se remite a él.
**Fuentes:** `tk-coachai-mllde.html` (inventario v0.7.2); Volumen complementario del MCER (Consejo de Europa, 2020).

## 4. An auditable decision: rebuilding the band from the LRS (≈ 1.000)
Cada paso queda en sentencias xAPI (Experience API) bajo el perfil registrado en w3id.org/mllde. Ejemplo ilustrativo (sin datos reales de alumnos) de cómo se reconstruye una decisión desde el LRS (learning record store, almacén de registros de aprendizaje): plantilla `completed-measurement`, plantilla `progressed-level` y la extensión `ext/level-decision` (decisionActor, status, reviewTrigger).
**Fuentes:** perfil `mllde-xapi-profile_v0.8.3.jsonld` y su registro (sección statementTemplates); registro w3id, PR #7352 aceptado el 1 dic. 2026 (commit `af39e0a`).

## 5. Governance: holding the decision with a person (≈ 1.000)
La puerta humana: se avisa a una persona solo con el 80 % de los descriptores, 80 h de interacción efectiva y todos los criterios. Aceptar el nivel no es un examen ni da título. La resolución del conflicto cuando el alumno discrepa. Registro que no se borra hacia atrás y la excepción del RGPD (Reglamento General de Protección de Datos), art. 17. Las normas de la Ley de IA por turno (art. 50 y art. 5) quedan en el póster: aquí la gobernanza es la del derecho a decidir.
**Fuentes:** normas de gobernanza MLLDE (`governance/` en mllde-xapi); registro v0.8.3, política de protección de datos (v0.8).

## 6. The limit: pronunciation (≈ 1.600)
6.1 Inteligibilidad, comprensibilidad y acento no son lo mismo: un acento fuerte puede ser muy inteligible. Kang, Thomson y Moran (2018, 2020); Kang (2010).
6.2 La confianza del ASR (automatic speech recognition, reconocimiento automático del habla) es una puerta, nunca una puntuación. Umbral 0,70 sobre la mediana de los turnos de voz del alumno. Por debajo, la sesión no lleva banda y abre un incidente. Solo se aplica a turnos de voz (`ext/input-channel`).
6.3 Tres niveles de evidencia del perfil: Tier 1, lo que se comprueba hoy. Tier 2, instrumentado: las 10 métricas acústicas definidas como extensiones xAPI. Tier 3, control fonema a fonema, pendiente de la GOP (goodness of pronunciation). Kang y Johnson (2018); Kang, Johnson y Kermad (2022); Shekar et al. (2023).
6.4 El sesgo de acento, en personas y en IA: Kang y Rubin (2009); Kang y Hirschi (2025); Bae y Kang (2026, en prensa).
6.5 Qué debe cumplirse antes de que la pronunciación entre en la banda (pool de 130 a 150). Vigilar el sesgo en el uso: incidentes de baja confianza del ASR por lengua materna en el LRS.
**Fuentes:** registro v0.8.3 (`evidenceTiers`, `acousticMetrics`, `ext/input-channel`, plantilla `completed-measurement`); base Okim Kang (archivo 2).

## 7. Discussion: what the model does next (≈ 600)
Los cuatro huecos que MLLDE ocupa frente a la literatura (cualquier lengua del MCER y diálogo, registro abierto de rasgos, capa pedagógica, vigilancia del sesgo en el uso). Los ciclos SAM (successive approximation model, modelo de aproximaciones sucesivas) como parte del modelo, no como «fases posteriores». Límites del capítulo.

## 8. Conclusion (≈ 300)

---

## Fuentes de la propia colección LIDA (volumen 5)
Amengual-Pizarro, M., Calvo-Benzies, Y. J. y Jacob, K. (eds) (2026). *Transforming Language Learning and Communication Across Multilingual and Digital Contexts*. Language in the Digital Age, 5. Berlin: Peter Lang. doi:10.3726/b23446. [Comprobada: ficha del editor]
- Cap. 10: Rallo Fabra, L., ‘Transforming Pronunciation Research and Practice in a Digital World’. Para la sección 6. [Parcial: faltan páginas y lectura]
- Cap. 2: Almela, Á. y Ferre Fuertes, F. J., ‘Exploring Truth Bias in Generative AI for Deceit Detection: Evidence from English and Spanish’. Sesgo sistemático de los LLM al juzgar, para las secciones 2 y 5. [Parcial: faltan páginas y lectura]

Referencia de extensión: el volumen tiene 406 páginas y 13 capítulos, unas 28 por capítulo con la bibliografía incluida. Es una estimación, no la norma del editor.

**Total aproximado:** 7.100 palabras.
