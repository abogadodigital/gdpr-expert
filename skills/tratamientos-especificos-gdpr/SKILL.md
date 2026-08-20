---
name: tratamientos-especificos-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 85 y 99] del RGPD/GDPR", "cómo concilia el RGPD la
  protección de datos con la libertad de expresión y de información", "qué
  dice el RGPD sobre el acceso público a documentos oficiales", "qué dice el
  RGPD sobre el número nacional de identificación", "aplica el RGPD a la
  relación laboral", "qué reglas especiales hay para fines de archivo de
  interés público, investigación científica/histórica o fines
  estadísticos", "puede una iglesia u organización religiosa tener normas
  propias de protección de datos", "cómo se relaciona el RGPD con acuerdos
  internacionales previos de los Estados miembros", "cuándo entró en vigor
  el RGPD y qué deroga", o cuando necesite el texto literal de las
  situaciones específicas de tratamiento, los actos delegados/de ejecución
  y las disposiciones finales de los Capítulos IX, X y XI del RGPD.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Situaciones específicas de tratamiento y disposiciones finales (Cap. IX-XI RGPD)

Responde dudas sobre el contenido literal del Capítulo IX (Disposiciones
relativas a situaciones específicas de tratamiento, arts. 85-91), el
Capítulo X (Actos delegados y actos de ejecución, arts. 92-93) y el
Capítulo XI (Disposiciones finales, arts. 94-99) del Reglamento (UE)
2016/679, citando siempre el texto legal exacto contenido en el corpus
empaquetado. No parafrasees el artículo como si fuera la única fuente de
verdad sin antes mostrar o citar su texto íntegro; no inventes excepciones
sectoriales que no existan en el corpus.

## Función de esta skill dentro del plugin

Agrupa tres bloques heterogéneos del RGPD: (i) los regímenes especiales que
el propio Reglamento delega a los Estados miembros para ponderar la
protección de datos frente a otros intereses o sectores (libertad de
expresión, acceso público, identificación nacional, empleo, archivo e
investigación, secreto profesional, iglesias); (ii) el mecanismo técnico
por el cual la Comisión Europea puede adoptar actos delegados y actos de
ejecución conforme al RGPD; y (iii) las disposiciones finales que fijan la
relación del RGPD con acuerdos internacionales previos, su evaluación
periódica, la derogación de la Directiva 95/46/CE y su entrada en vigor y
aplicabilidad.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/tratamientos-especificos-gdpr/references/corpus_tratamientos_especificos_gdpr.json`

Estructura: `metadata` y `articulos[]`: 15 registros (arts. 85 a 99), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Capítulo IX — Situaciones específicas (arts. 85-91)**
  - Art. 85: tratamiento y libertad de expresión e información, incluido el
    tratamiento con fines periodísticos o de expresión académica, artística
    o literaria — los Estados miembros deben conciliar por ley este derecho
    con el derecho a la protección de datos.
  - Art. 86: tratamiento y acceso público a documentos oficiales.
  - Art. 87: tratamiento del número nacional de identificación.
  - Art. 88: tratamiento en el ámbito laboral — los Estados miembros pueden
    establecer, por ley o convenio colectivo, normas más específicas para
    garantizar la protección de los derechos de los trabajadores.
  - Art. 89: garantías y excepciones aplicables al tratamiento con fines de
    archivo de interés público, fines de investigación científica o
    histórica, o fines estadísticos (minimización, seudonimización cuando
    sea posible, y posibles excepciones legislativas a ciertos derechos del
    interesado en la medida en que sean necesarias para esos fines).
  - Art. 90: obligaciones de secreto profesional aplicables a organismos o
    autoridades de control frente a datos amparados por un secreto
    profesional reconocido (p. ej. médico o de abogacía).
  - Art. 91: normas de protección de datos vigentes de iglesias y
    asociaciones religiosas, que pueden mantenerse si se ajustan al RGPD y
    quedan bajo la supervisión de una autoridad de control independiente.
- **Capítulo X — Actos delegados y de ejecución (arts. 92-93)**
  - Art. 92: ejercicio de la delegación a la Comisión Europea.
  - Art. 93: procedimiento de comité que asiste a la Comisión.
- **Capítulo XI — Disposiciones finales (arts. 94-99)**
  - Art. 94: derogación de la Directiva 95/46/CE; las referencias a la
    directiva derogada se entenderán hechas al RGPD.
  - Art. 95: relación con la Directiva 2002/58/CE (Directiva sobre la
    privacidad y las comunicaciones electrónicas / "ePrivacy") — el RGPD no
    impone obligaciones adicionales a las personas físicas o jurídicas en
    relación con el tratamiento ya sujeto a obligaciones específicas con el
    mismo objetivo en esa Directiva.
  - Art. 96: relación con acuerdos internacionales celebrados previamente
    por los Estados miembros.
  - Art. 97: informes de evaluación periódica de la Comisión Europea sobre
    la aplicación del RGPD.
  - Art. 98: revisión de otros actos jurídicos de la Unión en materia de
    protección de datos.
  - Art. 99: entrada en vigor (veinte días después de su publicación) y
    **aplicabilidad a partir del 25 de mayo de 2018**.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Sector o situación concreta (p. ej. "periodismo", "ámbito laboral",
   "investigación científica", "iglesias") buscando coincidencia de texto
   libre en `texto_completo`.
3. Tema general (libertad de expresión, ámbito laboral, archivo e
   investigación, disposiciones finales) usando el mapa de contenido
   anterior.

Muchos de estos artículos (85, 87, 88, 89, 91) remiten expresamente al
desarrollo por ley nacional de cada Estado miembro: cuando el usuario
pregunte por el régimen concreto de un país de la Unión Europea en estas
materias, aclara que el RGPD solo fija el marco habilitante y que la
regulación específica está en la ley nacional de ese Estado miembro — usa
`normativa-conexa-gdpr` para orientar sobre dónde verificarla, sin
inventar el contenido de esa ley nacional.

## Apoyo interpretativo

Los considerandos 153 a 173 desarrollan estas situaciones específicas: la
libertad de expresión y de información (considerando 153), el acceso
público a documentos (considerando 154), el ámbito laboral (considerando
155), el archivo y la investigación (considerandos 156 a 163), el secreto
profesional (considerando 164), las iglesias (considerando 165), y las
disposiciones finales (considerandos 166 a 173, incluida la relación con la
Directiva ePrivacy en el considerando 173). Cítalos siempre como apoyo
interpretativo del artículo correspondiente, nunca como fundamento
autónomo — usa `considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando la pregunta dependa del desarrollo normativo nacional de un
   Estado miembro concreto, dilo expresamente y no completes ese vacío con
   una suposición.

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Varios de estos artículos son normas habilitantes que remiten a leyes
  nacionales de los Estados miembros — verifica siempre la ley nacional
  aplicable antes de dar por sentado un régimen concreto, y consulta el
  texto vigente del Reglamento en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
