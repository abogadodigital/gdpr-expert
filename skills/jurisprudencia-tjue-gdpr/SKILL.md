---
name: jurisprudencia-tjue-gdpr
description: >
  Esta skill debe usarse cuando el usuario pida "buscar jurisprudencia del
  TJUE sobre el RGPD/GDPR", "qué dijo el Tribunal de Justicia de la Unión
  Europea sobre [tema: transferencias internacionales, derecho al olvido,
  responsabilidad conjunta, cookies, indemnización, multas, elaboración de
  perfiles, etc.]", "hay alguna sentencia relevante sobre el artículo
  [número] del RGPD", "qué es el caso Schrems o el caso Google Spain", "cita
  precedentes del TJUE en materia de protección de datos", o cuando
  necesite localizar y citar sentencias del Tribunal de Justicia de la
  Unión Europea sobre la interpretación del RGPD o de la Directiva
  95/46/CE que precedió. Este plugin no empaqueta un corpus jurisprudencial
  propio: esta skill siempre busca en vivo.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Búsqueda de jurisprudencia del TJUE sobre el RGPD (siempre en vivo)

A diferencia de las demás skills de este plugin, que trabajan contra un
corpus normativo empaquetado y estático, esta skill **no tiene corpus
propio**: toda cita de jurisprudencia proviene de una búsqueda en vivo, ya
que la jurisprudencia del Tribunal de Justicia de la Unión Europea (TJUE)
sobre protección de datos se produce de forma continua y cualquier corpus
estático quedaría desactualizado con rapidez.

## Requisito: conector de búsqueda jurídica o acceso web

Antes de responder, verifica si el entorno actual cuenta con un conector de
búsqueda jurídica o con acceso a búsqueda web. Las fuentes primarias
preferentes, en este orden, son:

1. InfoCuria — Jurisprudencia del Tribunal de Justicia:
   https://curia.europa.eu
2. EUR-Lex, para el texto íntegro de sentencias y su ECLI:
   https://eur-lex.europa.eu
3. El repositorio de jurisprudencia del Comité Europeo de Protección de
   Datos (CEPD/EDPB), que también sistematiza sentencias relevantes del
   TJUE: https://edpb.europa.eu

## Si hay acceso a búsqueda en vivo

1. Identifica el tema o el artículo del RGPD sobre el que el usuario pide
   jurisprudencia.
2. Busca sentencias del TJUE relevantes, priorizando: (a) sentencias que
   interpreten directamente un artículo del RGPD; (b) sentencias sobre la
   Directiva 95/46/CE derogada cuyo criterio siga siendo aplicable por
   continuidad de concepto (frecuente, dado que el RGPD retoma buena parte
   de la Directiva); (c) autos y conclusiones del Abogado General, siempre
   identificados como tales y no como sentencia.
3. Verifica para cada sentencia: número de asunto (formato C-XXX/AA), fecha,
   partes, y el ECLI si está disponible, antes de citarla — nunca fabriques
   estos datos si la búsqueda no los confirma.
4. Presenta los hallazgos siguiendo el formato de
   `${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md` (sección 3).
5. Relaciona cada sentencia con el artículo o los artículos del RGPD que
   interpreta, remitiendo a la skill sustantiva correspondiente
   (`marco-general-gdpr`, `principios-tratamiento-gdpr`,
   `derechos-interesado-gdpr`, `obligaciones-responsable-encargado-gdpr`,
   `transferencias-internacionales-gdpr`, `autoridades-cooperacion-gdpr`,
   `recursos-sanciones-gdpr`, `tratamientos-especificos-gdpr`) para que el
   usuario pueda leer el texto legal íntegro junto con el criterio judicial.

## Casos de referencia conocidos (orientación, no corpus verificado)

Estos nombres de asuntos son ampliamente conocidos en la práctica europea
de protección de datos y pueden orientar la búsqueda, pero **sus datos
concretos (fecha, número de asunto, ECLI) deben verificarse siempre en la
fuente primaria antes de citarlos**, ya que esta lista no es un corpus
integrado ni ha sido verificada dato por dato en esta versión del plugin:

- *Google Spain* (derecho al olvido, aplicable a la relación entre
  motores de búsqueda y el derecho de supresión del art. 17).
- *Schrems I* y *Schrems II* (validez de decisiones de adecuación y de
  mecanismos de transferencia internacional — relevantes para
  `transferencias-internacionales-gdpr`).
- *Wirtschaftsakademie Schleswig-Holstein* (responsabilidad conjunta de
  administradores de páginas de fans en redes sociales — relevante para
  `obligaciones-responsable-encargado-gdpr`, art. 26).
- *Fashion ID* (corresponsabilidad por botones de complementos sociales
  incrustados en sitios web).
- *Planet49* (validez del consentimiento mediante casillas premarcadas —
  relevante para `principios-tratamiento-gdpr`, art. 7).
- *Meta Platforms Ireland* (interés legítimo e interacción entre el RGPD y
  el Derecho de la competencia).

No expandas esta lista de memoria con más asuntos ni completes los datos
faltantes sin verificarlos: usa la búsqueda en vivo para confirmar o
ampliar.

## Si NO hay acceso a búsqueda en vivo (degradación controlada)

Informa al usuario, de forma breve y sin bloquear el resto del plugin, que
esta skill requiere un conector de búsqueda jurídica o acceso web que no
está disponible en este entorno, y ofrece alternativas:

- Sugerir que el usuario realice la búsqueda manualmente en
  https://curia.europa.eu o https://eur-lex.europa.eu.
- Continuar usando el resto de las skills del plugin, que sí trabajan
  contra el corpus normativo empaquetado y no requieren búsqueda en vivo.

No inventes una sentencia ni completes de memoria los datos de un asunto
que no puedas verificar: en materia jurisprudencial, un dato fabricado es
peor que no dar el dato.

## Límites

- Esta skill nunca sustituye la consulta directa de la sentencia íntegra
  en InfoCuria o EUR-Lex antes de citarla en un escrito con consecuencias
  legales.
- La jurisprudencia y las directrices del CEPD/EDPB no son lo mismo:
  aclara siempre si lo que citas es una sentencia judicial (TJUE) o una
  directriz de una autoridad administrativa (CEPD/EDPB), ya que tienen
  distinto valor jurídico.
- No es una opinión legal definitiva; el análisis que produzcas requiere
  revisión de un abogado antes de usarse.
