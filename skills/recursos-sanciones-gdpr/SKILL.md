---
name: recursos-sanciones-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 77 y 84] del RGPD/GDPR", "cómo se presenta una reclamación
  ante una autoridad de control", "puedo demandar a una empresa por
  violación al RGPD", "quién responde por los daños y perjuicios de un
  tratamiento ilícito de datos personales", "cuánto puede ser una multa
  conforme al RGPD", "qué son los dos niveles de multas administrativas del
  RGPD (10 millones/2% o 20 millones/4%)", "qué factores considera la
  autoridad para calcular una multa", "puede una asociación u organización
  representar a los interesados en una reclamación o demanda", o cuando
  necesite el texto literal de los recursos, la responsabilidad civil y el
  régimen sancionador del Capítulo VIII del RGPD.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Recursos, responsabilidad y sanciones (Cap. VIII RGPD)

Responde dudas sobre el contenido literal del Capítulo VIII (Recursos,
responsabilidad y sanciones, arts. 77-84) del Reglamento (UE) 2016/679,
citando siempre el texto legal exacto contenido en el corpus empaquetado.
No parafrasees el artículo como si fuera la única fuente de verdad sin
antes mostrar o citar su texto íntegro; no inventes montos, factores o vías
de reclamación que no existan en el corpus.

## Función de esta skill dentro del plugin

Este capítulo concentra el interés práctico más inmediato para muchos
usuarios: qué vías tiene un interesado para reclamar (administrativa y
judicial), quién responde civilmente por un tratamiento ilícito, y —el
punto de mayor notoriedad pública del RGPD— el régimen de multas
administrativas del art. 83, con sus dos niveles de cuantía y los once
factores de graduación que la autoridad de control debe ponderar en cada
caso concreto.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/recursos-sanciones-gdpr/references/corpus_recursos_sanciones_gdpr.json`

Estructura: `metadata` y `articulos[]`: 8 registros (arts. 77 a 84), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Art. 77** — derecho a presentar una reclamación ante una autoridad de
  control, en particular la del Estado miembro de residencia habitual,
  lugar de trabajo o lugar de la presunta infracción del interesado.
- **Art. 78** — derecho a la tutela judicial efectiva contra una decisión
  jurídicamente vinculante de una autoridad de control, y contra la
  inactividad de esta ante una reclamación.
- **Art. 79** — derecho a la tutela judicial efectiva contra un responsable
  o encargado del tratamiento, ante los tribunales del Estado miembro del
  establecimiento del responsable/encargado o del de residencia habitual
  del interesado.
- **Art. 80** — representación de los interesados: derecho a mandatar a una
  entidad, organización o asociación sin ánimo de lucro para ejercer en su
  nombre los derechos de los arts. 77, 78 y 79, y a recibir una
  indemnización en su nombre cuando el Derecho del Estado miembro lo prevea
  (acción de representación).
- **Art. 81** — suspensión de procedimientos cuando un tribunal competente
  tenga conocimiento de que se está sustanciando en otro Estado miembro un
  procedimiento relativo al mismo tratamiento.
- **Art. 82** — derecho a indemnización y responsabilidad: toda persona que
  haya sufrido daños y perjuicios materiales o inmateriales como
  consecuencia de una infracción del RGPD tiene derecho a ser indemnizada;
  responsabilidad solidaria entre corresponsables/encargados que hayan
  participado en el tratamiento, con exoneración únicamente si se demuestra
  no ser en modo alguno responsable del hecho que haya causado el daño.
- **Art. 83** — condiciones generales para la imposición de multas
  administrativas: once factores de graduación del apartado 2 (naturaleza,
  gravedad y duración; intencionalidad o negligencia; medidas de
  mitigación; grado de responsabilidad; historial de infracciones;
  cooperación con la autoridad; categorías de datos afectadas; forma en que
  la autoridad tuvo conocimiento; cumplimiento de medidas previas;
  adhesión a códigos de conducta/certificación; y otros factores
  agravantes o atenuantes); dos niveles de cuantía máxima — **hasta 10
  millones de euros o el 2 % del volumen de negocio anual total mundial del
  ejercicio anterior** (apdo. 4, infracciones de obligaciones del
  responsable/encargado, DPO, certificación) y **hasta 20 millones de
  euros o el 4 % de dicho volumen de negocio** (apdo. 5, infracciones de
  principios básicos, derechos de los interesados, transferencias
  internacionales o incumplimiento de un requerimiento de la autoridad),
  aplicándose en cada caso **el importe que resulte más elevado**.
- **Art. 84** — otras sanciones que los Estados miembros pueden establecer
  para infracciones del RGPD no sujetas a multas administrativas del art.
  83, en particular sanciones penales.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Concepto operativo (p. ej. "indemnización", "multa administrativa",
   "acción de representación") buscando coincidencia de texto libre en
   `texto_completo`.
3. Tema general (reclamación administrativa, tutela judicial,
   representación, responsabilidad civil, multas, otras sanciones) usando
   el mapa de contenido anterior.

Si el usuario pide estimar el monto probable de una multa en un caso
concreto, aplica expresamente los once factores del art. 83.2 al caso
descrito y señala en qué nivel de cuantía (2 % o 4 %) encuadraría la
infracción según el artículo sustantivo presuntamente vulnerado, sin
ofrecer una cifra exacta como si fuera un cálculo vinculante — es una
estimación orientativa. Si la infracción concreta corresponde a otro
capítulo del RGPD (p. ej. incumplimiento de un derecho del interesado),
identifica primero el artículo sustantivo infringido usando la skill
correspondiente antes de aplicar el art. 83.

## Apoyo interpretativo

Los considerandos 141 a 152 desarrollan este capítulo: el derecho a
reclamar (considerando 141), la representación de interesados
(considerando 142), la tutela judicial (considerandos 143 y 144), la
responsabilidad y el derecho a indemnización (considerandos 145 a 147), y
las sanciones (considerandos 148 a 152, con el detalle de los criterios de
graduación de la multa en el considerando 148). Cítalos siempre como apoyo
interpretativo del artículo correspondiente, nunca como fundamento
autónomo — usa `considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando el usuario describa un caso concreto de daño o de infracción,
   distingue expresamente entre la vía administrativa (reclamación ante la
   autoridad de control, art. 77), la vía judicial contra la autoridad
   (art. 78) y la vía judicial contra el responsable/encargado (art. 79 y
   82), ya que son remedios distintos y compatibles entre sí.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Las multas efectivamente impuestas por cada autoridad de control, así
  como las directrices del CEPD/EDPB sobre metodología de cálculo, son
  información viva no empaquetada en este corpus — para precedentes o
  jurisprudencia relevante sobre la aplicación del art. 83, usa
  `jurisprudencia-tjue-gdpr`.
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse, y el cálculo estimado de una
  multa no sustituye el análisis de la autoridad de control competente.
