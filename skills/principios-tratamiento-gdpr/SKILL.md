---
name: principios-tratamiento-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 5 y 11] del RGPD/GDPR", "cuáles son los principios del
  tratamiento de datos personales", "qué es la licitud del tratamiento",
  "cuáles son las bases jurídicas o bases de licitud del art. 6", "cuándo es
  válido el consentimiento en el RGPD", "qué edad necesitan los menores para
  dar consentimiento conforme al GDPR", "qué son los datos sensibles o
  categorías especiales de datos personales", "puedo tratar datos de salud,
  origen étnico, orientación sexual, datos biométricos o afiliación
  sindical", "qué dice el RGPD sobre datos de condenas e infracciones
  penales", o cuando necesite el texto literal de los principios relativos
  al tratamiento, la licitud, el consentimiento (incluido el de menores) o
  las categorías especiales de datos del RGPD.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Principios relativos al tratamiento y bases de licitud (Cap. II RGPD)

Responde dudas sobre el contenido literal del Capítulo II (Principios,
arts. 5-11) del Reglamento (UE) 2016/679, citando siempre el texto legal
exacto contenido en el corpus empaquetado. No parafrasees el artículo como
si fuera la única fuente de verdad sin antes mostrar o citar su texto
íntegro; no inventes bases de licitud, principios o excepciones que no
existan en el corpus.

## Función de esta skill dentro del plugin

Este capítulo es el núcleo sustantivo del RGPD: fija los seis principios
que rigen todo tratamiento (art. 5), las seis bases jurídicas que legitiman
un tratamiento (art. 6), las condiciones para que el consentimiento sea
válido (art. 7), la edad de consentimiento digital de los menores (art. 8),
el régimen reforzado —y en principio prohibitivo— de las categorías
especiales de datos personales (art. 9), el tratamiento de datos relativos
a condenas e infracciones penales (art. 10), y el supuesto de tratamiento
que no requiere identificación (art. 11).

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/principios-tratamiento-gdpr/references/corpus_principios_gdpr.json`

Estructura: `metadata` y `articulos[]`: 7 registros (arts. 5 a 11), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Art. 5** — los seis principios: licitud, lealtad y transparencia;
  limitación de la finalidad; minimización de datos; exactitud; limitación
  del plazo de conservación; e integridad y confidencialidad. El apartado 2
  añade el principio de responsabilidad proactiva (*accountability*): el
  responsable debe poder demostrar el cumplimiento de los demás principios.
- **Art. 6** — las seis bases de licitud: consentimiento, ejecución de un
  contrato, cumplimiento de una obligación legal, protección de intereses
  vitales, cumplimiento de una misión de interés público, e interés
  legítimo del responsable o de un tercero (con la ponderación frente a los
  intereses del interesado que exige el propio artículo).
- **Art. 7** — condiciones para el consentimiento: carga de la prueba del
  responsable, requisito de que la solicitud sea clara y diferenciada de
  otros asuntos, derecho a retirarlo en cualquier momento con la misma
  facilidad con que se otorgó, y evaluación de si fue prestado libremente.
- **Art. 8** — condiciones aplicables al consentimiento de los menores en
  servicios de la sociedad de la información: edad de 16 años como regla
  general, con la posibilidad de que los Estados miembros la reduzcan hasta
  los 13 años; por debajo de esa edad, el consentimiento debe darlo o
  autorizarlo el titular de la patria potestad o tutela.
- **Art. 9** — categorías especiales de datos personales (origen étnico o
  racial, opiniones políticas, convicciones religiosas o filosóficas,
  afiliación sindical, datos genéticos, datos biométricos dirigidos a
  identificar de manera unívoca, datos relativos a la salud, y datos
  relativos a la vida u orientación sexual): prohibición general de
  tratamiento (apdo. 1) y las diez excepciones tasadas del apartado 2
  (consentimiento explícito, obligaciones de Derecho laboral y seguridad
  social, intereses vitales, entidades sin fin de lucro, datos manifestados
  públicamente por el interesado, reclamaciones judiciales, interés público
  esencial, fines de medicina preventiva/asistencia sanitaria, interés
  público en el ámbito de la salud pública, y fines de archivo/investigación
  /estadística).
- **Art. 10** — tratamiento de datos relativos a condenas e infracciones
  penales: solo bajo control de una autoridad pública o cuando lo autorice
  el Derecho de la Unión o de un Estado miembro con garantías adecuadas.
- **Art. 11** — tratamiento que no requiere identificación: si el
  responsable puede demostrar que no está en condiciones de identificar al
  interesado, no está obligado a conservar, obtener o tratar información
  adicional para identificarlo con el único fin de cumplir el RGPD.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Nombre del principio o de la base de licitud (p. ej. "minimización",
   "interés legítimo") buscando coincidencia de texto libre en
   `texto_completo`.
3. Tema general (principios, bases de licitud, consentimiento, menores,
   datos sensibles, datos penales) usando el mapa de contenido anterior.

Si la pregunta involucra la definición de un término del art. 4 (p. ej. qué
es "consentimiento"), remite primero a `marco-general-gdpr` para la
definición y complementa aquí con el régimen sustantivo. Si involucra el
ejercicio de un derecho del interesado, remite a `derechos-interesado-gdpr`.
Si involucra la carga de demostrar cumplimiento mediante medidas técnicas y
organizativas, remite a `obligaciones-responsable-encargado-gdpr`.

## Apoyo interpretativo

Los considerandos 39 a 56 desarrollan los principios y las bases de
licitud, incluyendo el detalle de la ponderación del interés legítimo
(considerando 47) y las condiciones del consentimiento (considerandos 32,
42 y 43) y de los menores (considerando 38). Los considerandos 51 a 56
desarrollan las categorías especiales de datos. Cítalos siempre como apoyo
interpretativo del artículo correspondiente, nunca como fundamento
autónomo — usa `considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando el usuario describa un caso concreto (p. ej. "¿puedo tratar estos
   datos con base en el interés legítimo?"), aplica expresamente la prueba
   de ponderación del art. 6.1.f y el considerando 47, y señala los
   elementos fácticos que el usuario debería documentar para sustentar esa
   base de licitud, sin sustituir su propio juicio profesional.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Ante cualquier duda sobre modificaciones posteriores o sobre el desarrollo
  normativo nacional de un Estado miembro de la UE (p. ej. la edad de
  consentimiento digital efectivamente adoptada, que varía entre 13 y 16
  años según el país), sugiere verificar el texto vigente en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
  y la ley nacional de desarrollo correspondiente (ver `normativa-conexa-gdpr`).
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
