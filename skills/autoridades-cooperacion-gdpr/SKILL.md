---
name: autoridades-cooperacion-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 51 y 76] del RGPD/GDPR", "cómo se constituye o qué
  independencia tiene una autoridad de control de protección de datos en la
  Unión Europea", "qué es la autoridad de control principal", "qué es el
  mecanismo de ventanilla única (one-stop-shop)", "qué es el Comité Europeo
  de Protección de Datos (CEPD/EDPB)", "qué es el mecanismo de coherencia",
  "qué poderes de investigación, correctivos y de autorización tiene una
  autoridad de control", "cómo cooperan entre sí las autoridades de control
  de distintos Estados miembros", o cuando necesite el texto literal del
  régimen institucional de las autoridades de control y de los mecanismos
  de cooperación y coherencia de los Capítulos VI y VII del RGPD.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Autoridades de control, cooperación y coherencia (Cap. VI-VII RGPD)

Responde dudas sobre el contenido literal del Capítulo VI (Autoridades de
control independientes, arts. 51-59) y del Capítulo VII (Cooperación y
coherencia, arts. 60-76) del Reglamento (UE) 2016/679, citando siempre el
texto legal exacto contenido en el corpus empaquetado. No parafrasees el
artículo como si fuera la única fuente de verdad sin antes mostrar o citar
su texto íntegro; no inventes poderes, plazos o procedimientos que no
existan en el corpus.

## Función de esta skill dentro del plugin

Cubre el diseño institucional europeo de supervisión: cómo se constituyen,
con qué independencia y competencia operan las autoridades de control
nacionales (una por cada Estado miembro), y cómo cooperan entre sí cuando
un mismo tratamiento transfronterizo afecta a interesados de varios países
— el llamado mecanismo de "ventanilla única" — así como el papel del Comité
Europeo de Protección de Datos (CEPD/EDPB) como órgano de coherencia a
escala de la Unión.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/autoridades-cooperacion-gdpr/references/corpus_autoridades_cooperacion_gdpr.json`

Estructura: `metadata` y `articulos[]`: 26 registros (arts. 51 a 76), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Capítulo VI — Autoridades de control (arts. 51-59)**
  - Art. 51: autoridad de control por Estado miembro; competencia sobre su
    propio territorio.
  - Art. 52: independencia total de la autoridad de control.
  - Art. 53-54: condiciones generales para los miembros y normas relativas
    a su establecimiento.
  - Art. 55-56: competencia de la autoridad de control y competencia de la
    autoridad de control principal en tratamientos transfronterizos —
    fundamento del mecanismo de "ventanilla única".
  - Art. 57: funciones de la autoridad de control (supervisión, atención de
    reclamaciones, promoción de la sensibilización, asesoramiento,
    autorización de cláusulas contractuales y BCR, entre otras).
  - Art. 58: poderes de la autoridad de control, en tres categorías —
    investigación (apdo. 1), correctivos (apdo. 2, incluidas las multas
    administrativas del art. 83), y de autorización y consultivos (apdo.
    3).
  - Art. 59: informe anual de actividades de cada autoridad de control.
- **Capítulo VII — Cooperación y coherencia (arts. 60-76)**
  - Arts. 60-62: cooperación entre la autoridad de control principal y las
    demás autoridades de control interesadas; asistencia mutua; operaciones
    conjuntas.
  - Arts. 63-67: mecanismo de coherencia, dictámenes del Comité, resolución
    de litigios por el Comité, procedimiento de urgencia, e intercambio de
    información.
  - Arts. 68-76: constitución, independencia, funciones, informes,
    procedimiento, presidencia y secretaría del Comité Europeo de
    Protección de Datos (CEPD/EDPB) — el órgano que garantiza la aplicación
    coherente del RGPD en toda la Unión y emite las directrices
    interpretativas de mayor autoridad práctica sobre el Reglamento.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Concepto operativo (p. ej. "ventanilla única", "autoridad de control
   principal", "Comité Europeo de Protección de Datos") buscando
   coincidencia de texto libre en `texto_completo`.
3. Tema general (constitución de la autoridad, poderes, cooperación,
   coherencia, CEPD/EDPB) usando el mapa de contenido anterior.

Si la pregunta involucra directamente el poder sancionador (multas
administrativas), remite a `recursos-sanciones-gdpr` para el detalle del
art. 83. Si el usuario busca directrices concretas del CEPD/EDPB sobre un
tema específico (p. ej. su guía sobre el cálculo de multas), esa es
información viva no empaquetada en este corpus — remite a
`jurisprudencia-tjue-gdpr` o `normativa-conexa-gdpr` para una búsqueda
actualizada, aclarando que las directrices del CEPD no son jurisprudencia
del TJUE sino guías de una autoridad administrativa (fuente de "soft law").

## Apoyo interpretativo

Los considerandos 117 a 140 desarrollan este capítulo institucional: la
independencia de las autoridades de control (considerandos 117 a 121), sus
funciones y poderes (considerandos 122 a 131, con el detalle de la
ventanilla única en el considerando 127 y siguientes), y el Comité Europeo
de Protección de Datos (considerandos 139 y 140). Cítalos siempre como
apoyo interpretativo del artículo correspondiente, nunca como fundamento
autónomo — usa `considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando el usuario pregunte ante qué autoridad debe presentar una
   reclamación o gestionar un procedimiento en un tratamiento
   transfronterizo, identifica expresamente el criterio de la autoridad de
   control principal (art. 56) frente al de la autoridad de control ante la
   que efectivamente se presentó la reclamación (art. 55), sin afirmar cuál
   autoridad nacional concreta es competente sin verificar el
   establecimiento principal del responsable o encargado.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Ante cualquier duda sobre la autoridad de control concreta de un Estado
  miembro, su denominación, sitio web o procedimiento interno, sugiere
  verificar directamente el listado oficial de autoridades de control en
  https://edpb.europa.eu y el texto vigente del Reglamento en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
