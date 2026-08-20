---
name: material-docente-gdpr
description: >
  Esta skill debe usarse cuando el usuario pida "crear material de clase
  sobre el RGPD/GDPR", "hazme un resumen temático para estudiantes sobre
  protección de datos en la Unión Europea", "genera reactivos de examen
  sobre el RGPD", "arma un caso práctico para la clase de protección de
  datos comparada", "prepara flashcards sobre los principios o los derechos
  del RGPD", "diseña una actividad sobre transferencias internacionales o
  sobre el art. 3 del RGPD", "haz un cuadro comparativo entre el RGPD y
  [ley de un país latinoamericano]", o de cualquier otra forma necesite
  material didáctico para un curso de derecho, taller, diplomado o
  capacitación corporativa, con base en el Reglamento (UE) 2016/679
  empaquetado con este plugin.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Material docente sobre el RGPD

Genera material didáctico sobre el Reglamento (UE) 2016/679 con base en el
corpus normativo empaquetado con este plugin (articulado y considerandos),
adaptado al nivel y al formato que pida el usuario (grado, posgrado,
diplomado, capacitación corporativa, taller para no abogados).

## Función de esta skill dentro del plugin

A diferencia de las demás skills, que responden consultas normativas
puntuales, esta skill produce contenido pedagógico extenso: resúmenes
temáticos, casos prácticos, reactivos de examen (opción múltiple,
verdadero/falso, respuesta abierta), flashcards, cuadros comparativos y
guías de estudio, siempre anclados en el texto exacto del corpus
empaquetado — nunca en generalidades no verificadas sobre "lo que dice el
RGPD".

## Formato de citación

Cuando el material incluya una cita textual de un artículo o considerando,
sigue el formato de
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. En reactivos de
examen o flashcards, puedes usar una versión abreviada de la cita (solo
"Artículo [número] RGPD"), siempre que el texto completo esté disponible en
el material de referencia que acompañe el reactivo.

## Fuentes de datos

Los ocho corpus normativos por capítulo (uno por cada skill sustantiva de
este plugin: `marco-general-gdpr`, `principios-tratamiento-gdpr`,
`derechos-interesado-gdpr`, `obligaciones-responsable-encargado-gdpr`,
`transferencias-internacionales-gdpr`, `autoridades-cooperacion-gdpr`,
`recursos-sanciones-gdpr`, `tratamientos-especificos-gdpr`) y el corpus de
considerandos (`considerandos-gdpr`). Antes de generar material sobre un
tema, localiza primero el o los artículos aplicables usando la skill
sustantiva correspondiente, para asegurar que el contenido docente refleje
el texto legal exacto.

## Tipos de material que puede producir esta skill

- **Resumen temático**: síntesis de un capítulo o instituto jurídico (p.
  ej. "los seis principios del art. 5", "el régimen de transferencias
  internacionales"), con citas textuales de respaldo.
- **Caso práctico**: hechos hipotéticos que activen uno o varios artículos
  concretos, con preguntas guiadas y, si el usuario lo pide, una propuesta
  de solución fundamentada artículo por artículo.
- **Reactivos de examen**: opción múltiple, verdadero/falso o respuesta
  abierta, siempre con la cita del artículo que sustenta la respuesta
  correcta, para que el material sea auditable.
- **Flashcards**: pares pregunta/respuesta breves (p. ej. "¿Cuál es el
  plazo general de respuesta a una solicitud de derechos?" → "Un mes, art.
  12.3 RGPD, ampliable a dos meses adicionales").
- **Cuadros comparativos**: entre capítulos del RGPD, o entre el RGPD y una
  ley latinoamericana concreta (usando `normativa-conexa-gdpr` para la
  fuente de la ley comparada, sin inventar su contenido), por institución
  jurídica (bases de licitud, derechos, transferencias, autoridad,
  sanciones).
- **Guías de estudio y mapas conceptuales** en texto o markdown, organizados
  por capítulo del RGPD.

## Formato de respuesta

1. Pregunta o infiere el nivel del público (grado, posgrado, capacitación
   corporativa) y el formato deseado, si no son evidentes del contexto.
2. Antes de redactar, localiza los artículos relevantes usando la skill
   sustantiva correspondiente y cita su texto exacto como base.
3. Produce el material solicitado, distinguiendo siempre en el contenido
   docente entre el texto legal (articulado, citado literalmente) y su
   explicación pedagógica (en lenguaje llano, claramente diferenciada).
4. Si el material incluye considerandos como apoyo interpretativo,
   recuerda su naturaleza no vinculante conforme a
   `considerandos-gdpr`.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Antes de usar el material en un curso o evaluación con validez
  académica, verifica la vigencia del texto en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
- El material docente producido por esta skill no constituye asesoría
  legal ni una posición doctrinal definitiva del autor del plugin; es un
  insumo de apoyo a la enseñanza que el profesor debe revisar y adaptar.
