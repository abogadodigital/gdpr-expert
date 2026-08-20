---
name: transferencias-internacionales-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 44 y 50] del RGPD/GDPR", "puedo transferir datos personales
  desde la Unión Europea a [país de América Latina o cualquier tercer
  país]", "qué es una decisión de adecuación", "qué son las cláusulas
  contractuales tipo o cláusulas contractuales estándar (SCC)", "qué son las
  normas corporativas vinculantes (BCR)", "qué pasó con el Privacy Shield o
  con Schrems II", "cómo se transfieren datos a un país sin decisión de
  adecuación", "cuáles son las excepciones para situaciones específicas de
  transferencia internacional", o cuando necesite el texto literal del
  régimen de transferencias de datos personales a terceros países u
  organizaciones internacionales del Capítulo V del RGPD. Para el análisis
  de si un país latinoamericano concreto cuenta con decisión de adecuación
  vigente, complementa con `normativa-conexa-gdpr` (verificación en vivo,
  ya que la lista de decisiones de adecuación cambia con el tiempo).
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Transferencias internacionales de datos personales (Cap. V RGPD)

Responde dudas sobre el contenido literal del Capítulo V (Transferencias de
datos personales a terceros países u organizaciones internacionales, arts.
44-50) del Reglamento (UE) 2016/679, citando siempre el texto legal exacto
contenido en el corpus empaquetado. No parafrasees el artículo como si
fuera la única fuente de verdad sin antes mostrar o citar su texto íntegro;
no inventes mecanismos de transferencia ni excepciones que no existan en el
corpus.

## Función de esta skill dentro del plugin

Este capítulo es central para cualquier abogado latinoamericano cuyo
cliente reciba datos personales desde la Unión Europea (p. ej. como
encargado del tratamiento de una empresa europea, o como responsable que
ofrece servicios a residentes de la UE): regula bajo qué condiciones puede
salir un dato personal del territorio de la Unión hacia un tercer país —
como cualquier país de América Latina— sin menoscabar el nivel de
protección garantizado en la Unión.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/transferencias-internacionales-gdpr/references/corpus_transferencias_gdpr.json`

Estructura: `metadata` y `articulos[]`: 7 registros (arts. 44 a 50), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Art. 44** — principio general de las transferencias: cualquier
  transferencia, incluidas las transferencias ulteriores, solo puede
  efectuarse si se cumplen las condiciones de este capítulo, de forma que
  no se menoscabe el nivel de protección garantizado por el RGPD.
- **Art. 45** — transferencias basadas en una decisión de adecuación de la
  Comisión Europea: la Comisión puede declarar que un tercer país, un
  territorio, uno o varios sectores específicos, o una organización
  internacional garantizan un nivel de protección adecuado; en ese caso, la
  transferencia no necesita autorización específica adicional. El
  apartado 2 fija los elementos que la Comisión debe valorar (Estado de
  Derecho, autoridad de control independiente, compromisos
  internacionales), y el apartado 3 exige revisión periódica al menos cada
  cuatro años.
- **Art. 46** — transferencias mediante garantías adecuadas, a falta de
  decisión de adecuación: instrumento jurídicamente vinculante y exigible
  entre autoridades públicas, normas corporativas vinculantes (art. 47),
  **cláusulas tipo de protección de datos adoptadas por la Comisión**
  (cláusulas contractuales estándar o SCC), cláusulas tipo adoptadas por
  una autoridad de control, código de conducta aprobado, o mecanismo de
  certificación aprobado, entre otros.
- **Art. 47** — normas corporativas vinculantes (BCR): requisitos mínimos
  que deben aprobar las autoridades de control competentes conforme al
  mecanismo de coherencia, para transferencias intragrupo.
- **Art. 48** — transferencias o comunicaciones no autorizadas por el
  Derecho de la Unión: una resolución de un tribunal o autoridad
  administrativa de un tercer país que exija transferir datos solo es
  reconocible o ejecutable si se basa en un acuerdo internacional vigente
  entre el tercer país y la Unión o un Estado miembro.
- **Art. 49** — excepciones para situaciones específicas: consentimiento
  explícito informado del riesgo, necesidad para la ejecución de un
  contrato, motivos importantes de interés público, ejercicio o defensa de
  reclamaciones, protección de intereses vitales, o —de forma
  excepcional y no repetitiva, y solo tras ponderar los intereses del
  responsable frente a los del interesado— el interés legítimo imperioso
  del responsable (último párrafo del apartado 1).
- **Art. 50** — cooperación internacional para la protección de datos
  personales: la Comisión y las autoridades de control deben adoptar
  medidas para desarrollar mecanismos de cooperación internacional.

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Mecanismo concreto (p. ej. "cláusulas contractuales tipo", "normas
   corporativas vinculantes", "decisión de adecuación") buscando
   coincidencia de texto libre en `texto_completo`.
3. Tema general (principio general, adecuación, garantías adecuadas, BCR,
   excepciones) usando el mapa de contenido anterior.

Si el usuario pregunta si un país latinoamericano concreto tiene decisión
de adecuación vigente conforme al art. 45, esta skill no puede responderlo
con el corpus estático (la lista cambia con el tiempo y a la fecha de corte
de este plugin solo Argentina y Uruguay contaban con decisión de adecuación
en América Latina, sujeto a verificación) — remite a `normativa-conexa-gdpr`
para una verificación en vivo antes de afirmarlo. Si la pregunta es más
amplia, sobre si el RGPD aplica al cliente latinoamericano en primer lugar,
remite a `aplicabilidad-latam-gdpr`.

## Apoyo interpretativo

Los considerandos 101 a 116 desarrollan extensamente este capítulo: la
lógica general de las transferencias (considerando 101), los acuerdos
internacionales (considerando 102), la decisión de adecuación y sus
criterios (considerandos 103 a 107), las garantías adecuadas y cláusulas
tipo (considerando 108 y 109), las normas corporativas vinculantes
(considerando 110), y las excepciones para situaciones específicas
(considerandos 111 a 114, con el detalle del interés legítimo imperioso en
el considerando 113). Cítalos siempre como apoyo interpretativo del
artículo correspondiente, nunca como fundamento autónomo — usa
`considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando el usuario describa un flujo de datos concreto desde la UE hacia
   un tercer país, identifica primero si existe decisión de adecuación
   (remitiendo a verificación en vivo si es necesario), y si no la hay,
   analiza qué garantía adecuada del art. 46 es más razonable en el caso
   concreto, y solo en última instancia si alguna excepción del art. 49
   podría aplicar (recordando su carácter excepcional y no repetitivo).

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE. La
  lista de países con decisión de adecuación cambia con el tiempo y **no**
  está incluida como corpus estático — verifica siempre la lista vigente en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
  o mediante `normativa-conexa-gdpr`, y ten presente que decisiones previas
  pueden ser invalidadas por el TJUE (como ocurrió con el Privacy Shield en
  el asunto Schrems II) — para jurisprudencia relevante usa
  `jurisprudencia-tjue-gdpr`.
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
