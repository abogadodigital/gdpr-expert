---
name: obligaciones-responsable-encargado-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 24 y 43] del RGPD/GDPR", "qué obligaciones tiene el
  responsable o el encargado del tratamiento", "qué debe contener un
  contrato o encargo de tratamiento con un proveedor", "necesito un
  delegado de protección de datos / DPO / DPD", "cuándo es obligatoria una
  evaluación de impacto (EIPD/DPIA)", "cómo se notifica una violación de
  seguridad o brecha de datos personales a la autoridad y a los afectados",
  "qué es el registro de actividades de tratamiento", "qué son los códigos
  de conducta o la certificación en materia de protección de datos",
  "necesito nombrar un representante en la Unión Europea", "qué medidas de
  seguridad exige el RGPD", o cuando necesite el texto literal de las
  obligaciones del responsable y del encargado del tratamiento conforme al
  Capítulo IV del RGPD.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Obligaciones del responsable y del encargado del tratamiento (Cap. IV RGPD)

Responde dudas sobre el contenido literal del Capítulo IV (Responsable del
tratamiento y encargado del tratamiento, arts. 24-43) del Reglamento (UE)
2016/679, citando siempre el texto legal exacto contenido en el corpus
empaquetado. No parafrasees el artículo como si fuera la única fuente de
verdad sin antes mostrar o citar su texto íntegro; no inventes
obligaciones, plazos o requisitos que no existan en el corpus.

## Función de esta skill dentro del plugin

Este es el capítulo más extenso del RGPD (20 artículos) y cubre, en cinco
secciones temáticas, las obligaciones generales de cumplimiento
(responsabilidad proactiva, protección de datos desde el diseño y por
defecto, corresponsabilidad, encargado del tratamiento, tratamiento bajo
autoridad del responsable/encargado, registro de actividades, cooperación
con la autoridad de control), la seguridad de los datos personales (medidas
técnicas y organizativas, notificación de violaciones de seguridad a la
autoridad y, cuando proceda, a los interesados), la evaluación de impacto y
la consulta previa a la autoridad de control, el delegado de protección de
datos (DPD/DPO), y los códigos de conducta y la certificación.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/obligaciones-responsable-encargado-gdpr/references/corpus_responsable_encargado_gdpr.json`

Estructura: `metadata` y `articulos[]`: 20 registros (arts. 24 a 43), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Sección 1 — Obligaciones generales (arts. 24-31)**
  - Art. 24: responsabilidad proactiva del responsable, incluida la
    obligación de poder demostrar el cumplimiento.
  - Art. 25: protección de datos desde el diseño y por defecto
    (*privacy by design / by default*).
  - Art. 26: corresponsables del tratamiento y reparto de obligaciones.
  - Art. 27: representante de responsables o encargados no establecidos en
    la Unión (clave para empresas latinoamericanas sujetas al art. 3.2 —
    ver `aplicabilidad-latam-gdpr`).
  - Art. 28: encargado del tratamiento — requisitos del contrato de
    encargo, incluido el contenido mínimo obligatorio del apartado 3.
  - Art. 29: tratamiento bajo la autoridad del responsable o del encargado.
  - Art. 30: registro de actividades de tratamiento, con la excepción para
    organizaciones de menos de 250 empleados del apartado 5 (matizada por
    los supuestos que igualmente lo hacen exigible).
  - Art. 31: cooperación con la autoridad de control.
- **Sección 2 — Seguridad de los datos personales (arts. 32-34)**
  - Art. 32: medidas técnicas y organizativas apropiadas (seudonimización,
    cifrado, confidencialidad, integridad, disponibilidad, resiliencia,
    capacidad de restauración, procedimiento de verificación periódica).
  - Art. 33: notificación de una violación de la seguridad a la autoridad
    de control, en principio dentro de las **72 horas** siguientes a tener
    constancia de ella.
  - Art. 34: comunicación de una violación de la seguridad al interesado,
    cuando sea probable que entrañe un alto riesgo para sus derechos y
    libertades.
- **Sección 3 — Evaluación de impacto y consulta previa (arts. 35-36)**
  - Art. 35: evaluación de impacto relativa a la protección de datos
    (EIPD/DPIA), obligatoria cuando el tratamiento entrañe un alto riesgo,
    con ejemplos no exhaustivos en el apartado 3.
  - Art. 36: consulta previa a la autoridad de control cuando la EIPD
    muestre que el tratamiento entrañaría un alto riesgo si el responsable
    no adopta medidas para mitigarlo.
- **Sección 4 — Delegado de protección de datos (arts. 37-39)**
  - Art. 37: designación del DPD/DPO — obligatoria para autoridades u
    organismos públicos, o cuando la actividad principal implique
    observación habitual y sistemática a gran escala, o tratamiento a gran
    escala de categorías especiales de datos o de datos de condenas
    penales.
  - Art. 38: posición del DPD (independencia funcional, recursos,
    prohibición de instrucciones sobre el ejercicio de sus funciones).
  - Art. 39: funciones del DPD (informar y asesorar, supervisar el
    cumplimiento, cooperar con la autoridad de control, actuar como punto
    de contacto).
- **Sección 5 — Códigos de conducta y certificación (arts. 40-43)**
  - Art. 40: elaboración de códigos de conducta por asociaciones y otros
    organismos.
  - Art. 41: supervisión de los códigos de conducta aprobados.
  - Art. 42: mecanismos de certificación, sellos y marcas de protección de
    datos.
  - Art. 43: organismos de certificación y su acreditación.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Concepto operativo (p. ej. "DPO", "brecha de seguridad", "encargo de
   tratamiento", "EIPD") buscando coincidencia de texto libre en
   `texto_completo`.
3. Tema general por sección (obligaciones generales, seguridad, evaluación
   de impacto, DPD, códigos de conducta/certificación) usando el mapa de
   contenido anterior.

Si el usuario necesita redactar una cláusula o un contrato de encargo de
tratamiento con base en el art. 28, esta skill provee el fundamento
normativo exacto y el contenido mínimo obligatorio del apartado 3; el
resultado sigue siendo un borrador que debe revisar un abogado. Si la
pregunta involucra sanciones por incumplir estas obligaciones, remite a
`recursos-sanciones-gdpr`. Si involucra transferencias internacionales
dentro de un grupo empresarial (normas corporativas vinculantes), remite a
`transferencias-internacionales-gdpr`.

## Apoyo interpretativo

Los considerandos 74 a 100 desarrollan la responsabilidad proactiva
(considerando 74), la protección de datos desde el diseño (considerando
78), el contrato de encargo (considerando 81), el registro de actividades
(considerando 82), la seguridad (considerandos 83 a 88, con criterios sobre
el plazo de las 72 horas), la EIPD (considerandos 84, 89 a 96) y el DPD
(considerandos 97). Cítalos siempre como apoyo interpretativo del artículo
correspondiente, nunca como fundamento autónomo — usa `considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando el usuario describa un tratamiento concreto y pregunte si
   requiere EIPD, DPD, o notificación de una violación de seguridad,
   aplica expresamente los criterios del artículo correspondiente (alto
   riesgo, gran escala, observación sistemática, plazo de 72 horas) y
   señala qué elementos fácticos debería documentar para sustentar su
   decisión, sin sustituir su propio juicio profesional.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Ante cualquier duda sobre el desarrollo normativo nacional de un Estado
  miembro (p. ej. umbrales adicionales para el registro de actividades o
  requisitos específicos del DPO), sugiere verificar el texto vigente en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
  y la ley nacional de desarrollo correspondiente (ver `normativa-conexa-gdpr`).
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
