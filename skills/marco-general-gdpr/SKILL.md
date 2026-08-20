---
name: marco-general-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 1 y 4] del RGPD/GDPR", "qué significa [término]" conforme al
  Reglamento (datos personales, tratamiento, responsable, encargado,
  interesado, consentimiento, elaboración de perfiles, seudonimización,
  violación de la seguridad, establecimiento principal, representante,
  autoridad de control, tratamiento transfronterizo, etc.), "a qué se aplica
  el RGPD", "cuál es el ámbito de aplicación material o territorial del
  GDPR", "el RGPD aplica a una empresa fuera de la Unión Europea", "qué es el
  Reglamento general de protección de datos", o cuando necesite el texto
  literal del objeto, el ámbito de aplicación material y territorial, o las
  26 definiciones legales del art. 4 del RGPD, y la pregunta no encaje
  claramente en principios de tratamiento (principios-tratamiento-gdpr),
  derechos del interesado (derechos-interesado-gdpr) u obligaciones del
  responsable/encargado (obligaciones-responsable-encargado-gdpr). Para el
  análisis específico de si el RGPD aplica a una empresa u organización de
  América Latina, usa preferentemente aplicabilidad-latam-gdpr.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Consulta del marco general del RGPD (objeto, ámbito de aplicación y definiciones)

Responde dudas sobre el contenido literal del Capítulo I (Disposiciones
generales, arts. 1-4) del Reglamento (UE) 2016/679, citando siempre el texto
legal exacto contenido en el corpus empaquetado. No parafrasees el artículo
como si fuera la única fuente de verdad sin antes mostrar o citar su texto
íntegro; no inventes artículos, apartados o definiciones que no existan en
el corpus.

## Función de esta skill dentro del plugin

Esta es la skill de entrada general: cubre el objeto del Reglamento (art.
1), su ámbito de aplicación material (art. 2, con las cuatro exclusiones de
su apartado 2), su ámbito de aplicación territorial (art. 3, incluida la
aplicación extraterritorial), y el catálogo completo de 26 definiciones
legales del artículo 4 — insumo transversal para el resto del plugin, ya
que casi todas las demás skills asumen conocidas estas definiciones.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/marco-general-gdpr/references/corpus_disposiciones_generales_gdpr.json`

Estructura: `metadata` (título completo de la norma, fuente DOUE, fechas de
publicación y aplicabilidad, enlace de verificación oficial en EUR-Lex, y
`nota_alcance_geografico` que explica que el RGPD es Derecho de la Unión
Europea y no forma parte del ordenamiento interno de ningún país
latinoamericano) y `articulos[]`: 4 registros (arts. 1 a 4), cada uno con
`numero`, `capitulo`, `titulo` y `texto_completo` (usar siempre este último
para citar textualmente; ya incluye la numeración de apartados y letras tal
como aparece en el Reglamento).

## Mapa de contenido

- **Art. 1** — objeto del Reglamento: normas relativas a la protección de
  las personas físicas en el tratamiento de datos personales y a la libre
  circulación de dichos datos; protección de los derechos y libertades
  fundamentales, en particular el derecho a la protección de datos.
- **Art. 2** — ámbito de aplicación material: se aplica al tratamiento total
  o parcialmente automatizado y al tratamiento no automatizado contenido en
  un fichero; el apartado 2 excluye expresamente cuatro supuestos (actividad
  fuera del Derecho de la Unión, política exterior/seguridad común,
  actividades personales o domésticas, y actividades de las autoridades
  competentes en materia penal).
- **Art. 3** — ámbito de aplicación territorial: aplica a responsables o
  encargados establecidos en la Unión (apdo. 1), y —de forma
  extraterritorial— a responsables o encargados NO establecidos en la Unión
  cuando ofrezcan bienes/servicios a interesados en la Unión o controlen su
  comportamiento (apdo. 2), y a responsables establecidos en un lugar donde
  el Derecho de un Estado miembro sea aplicable por Derecho internacional
  público (apdo. 3). Este apartado 2 es el fundamento de la aplicación del
  RGPD a empresas latinoamericanas sin establecimiento en la UE — para un
  análisis dedicado, usa `aplicabilidad-latam-gdpr`.
- **Art. 4** — 26 definiciones legales (numeradas 1 a 26 en el propio
  artículo): datos personales, tratamiento, limitación del tratamiento,
  elaboración de perfiles, seudonimización, fichero, responsable del
  tratamiento, encargado del tratamiento, destinatario, tercero,
  consentimiento del interesado, violación de la seguridad de los datos
  personales, datos genéticos, datos biométricos, datos relativos a la
  salud, establecimiento principal, representante, empresa, grupo
  empresarial, normas corporativas vinculantes, autoridad de control,
  autoridad de control interesada, tratamiento transfronterizo, objeción
  pertinente y motivada, servicio de la sociedad de la información, y
  organización internacional.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Término a definir, buscando en la lista numerada del art. 4 dentro de
   `texto_completo` (coincidencia de texto libre sobre el nombre de la
   definición y su contenido).
3. Tema general (ámbito material, ámbito territorial, definiciones) usando
   el mapa de contenido anterior.

Si la pregunta involucra un principio de tratamiento o la base de licitud,
remite a `principios-tratamiento-gdpr`. Si involucra un derecho concreto del
interesado, remite a `derechos-interesado-gdpr`. Si involucra obligaciones
del responsable o encargado (seguridad, DPO, EIPD), remite a
`obligaciones-responsable-encargado-gdpr`. Si involucra transferencias
internacionales, remite a `transferencias-internacionales-gdpr`. Si el
usuario pregunta si el RGPD aplica a una empresa u organización concreta de
América Latina, remite a `aplicabilidad-latam-gdpr` para el análisis
completo del art. 3 aplicado a ese caso.

## Apoyo interpretativo

Cuando sea útil para responder con mayor precisión (por ejemplo, sobre el
alcance del "control del comportamiento" del art. 3.2.b, o sobre el
significado práctico de una definición del art. 4), puedes apoyarte en los
considerandos relacionados usando `considerandos-gdpr` — en particular los
considerandos 1 a 37, que desarrollan el objeto, el ámbito de aplicación y
varias de las definiciones. Cita siempre el considerando como apoyo
interpretativo del artículo, nunca como fundamento autónomo.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y, si es relevante, el
   apartado o la fracción exacta de la definición, reproduciendo el texto de
   `texto_completo` entre comillas o en bloque de cita.
2. Da una explicación breve en lenguaje llano de lo que dice el artículo,
   después de la cita textual, no en lugar de ella.
3. Si el usuario pide fundamento para un escrito o dictamen, usa el formato
   de `citas-legales-gdpr`.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE
  (versión consolidada 02016R0679, aplicable desde el 4-5-2016). Ante
  cualquier duda sobre otra versión lingüística o sobre modificaciones
  posteriores, sugiere verificar el texto vigente en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse, y deben contrastarse con la
  legislación nacional aplicable en la jurisdicción concreta del usuario.
