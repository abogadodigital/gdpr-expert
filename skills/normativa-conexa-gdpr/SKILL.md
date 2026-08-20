---
name: normativa-conexa-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte sobre normativa
  distinta del articulado del RGPD que sea necesaria para completar un
  análisis — por ejemplo, "qué dice la Directiva ePrivacy sobre cookies",
  "qué ley nacional desarrolla el RGPD en [país de la Unión Europea]", "qué
  países tienen decisión de adecuación vigente de la Comisión Europea",
  "cuál es la ley de protección de datos de [país latinoamericano] y en qué
  se parece o diferencia del RGPD", "hay una reforma reciente al RGPD o a
  su desarrollo", o "busca en internet" / "verifica en la fuente oficial"
  cualquier aspecto normativo conexo al RGPD que no esté cubierto por el
  corpus empaquetado de artículos y considerandos de este plugin.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Normativa conexa al RGPD (búsqueda en vivo)

El RGPD no opera de forma aislada: se relaciona con otras normas de la
Unión Europea y con las leyes nacionales de protección de datos de más de
veinte países de América Latina, que en muchos casos han tomado el RGPD
como referencia de diseño. Esta skill cubre ese entorno normativo conexo,
que **no está empaquetado como corpus estático** en este plugin y por lo
tanto requiere búsqueda en vivo.

## Ámbitos que cubre esta skill

1. **Derecho de la Unión Europea relacionado con el RGPD:**
   - Directiva 2002/58/CE (Directiva sobre la privacidad y las
     comunicaciones electrónicas, "ePrivacy"), y su eventual sustitución
     por un Reglamento ePrivacy — regula cookies, comunicaciones
     electrónicas no solicitadas y confidencialidad de las comunicaciones,
     de forma complementaria al RGPD (art. 95 RGPD).
   - Decisiones de adecuación vigentes de la Comisión Europea conforme al
     art. 45 RGPD — la lista cambia con el tiempo y debe verificarse en
     vivo; a la fecha de corte de este plugin, en América Latina contaban
     con decisión de adecuación Argentina y Uruguay, sujeto a
     confirmación.
   - Directrices del Comité Europeo de Protección de Datos (CEPD/EDPB),
     que interpretan el RGPD con autoridad práctica aunque no sean
     jurisprudencia (para jurisprudencia del TJUE, usa
     `jurisprudencia-tjue-gdpr`).
2. **Leyes nacionales de desarrollo del RGPD** en cada Estado miembro de la
   Unión Europea (p. ej. la LOPDGDD en España), a las que remiten
   expresamente varios artículos del RGPD (arts. 8, 23, 37, 85 a 91, entre
   otros).
3. **Leyes de protección de datos de países de América Latina**, para
   análisis comparado con el RGPD a solicitud del usuario — por ejemplo, la
   Ley Federal de Protección de Datos Personales en Posesión de los
   Particulares de México (para la que existe un plugin dedicado,
   `data-privacy-law-expert-mx`), la LGPD de Brasil, la Ley 25.326 y su
   reforma en Argentina, entre otras.

## Cómo operar

1. Verifica si el entorno actual cuenta con un conector de búsqueda
   normativa o con acceso a búsqueda web.
2. Si lo hay, busca la fuente oficial correspondiente:
   - Derecho de la Unión Europea: https://eur-lex.europa.eu
   - Directrices del CEPD/EDPB: https://edpb.europa.eu
   - Decisiones de adecuación: https://commission.europa.eu (Comisión
     Europea, Dirección General de Justicia) o el listado en EUR-Lex.
   - Leyes nacionales latinoamericanas: el diario o boletín oficial del
     país correspondiente.
3. Presenta los hallazgos con su cita completa y enlace oficial, aclarando
   siempre que se trata de una fuente distinta del corpus empaquetado del
   RGPD (articulado y considerandos), y —cuando sea relevante— citando
   también el artículo del RGPD con el que se relaciona, usando el formato
   de `${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`.
4. Si el usuario pide un análisis comparado entre el RGPD y una ley
   latinoamericana concreta, estructura la comparación por institución
   jurídica (bases de licitud, derechos del interesado, transferencias
   internacionales, autoridad de control, sanciones) y señala expresamente
   las diferencias de umbral, plazo o alcance — no asumas equivalencia
   automática entre figuras con nombre similar en distintos ordenamientos
   (p. ej. "interés legítimo" no siempre se regula igual).

## Si NO hay acceso a búsqueda en vivo (degradación controlada)

Informa al usuario, de forma breve y sin bloquear el resto del plugin, que
esta skill requiere un conector de búsqueda normativa o acceso web que no
está disponible en este entorno, y ofrece alternativas:

- Sugerir que el usuario consulte directamente EUR-Lex, el sitio del
  CEPD/EDPB o el diario oficial del país latinoamericano correspondiente.
- Continuar usando el resto de las skills del plugin, que sí trabajan
  contra el corpus normativo empaquetado del RGPD y no requieren búsqueda
  en vivo.

No completes de memoria el contenido de una ley nacional o de una decisión
de adecuación sin verificarla: en materia de vigencia normativa, un dato
desactualizado o inventado puede inducir a error grave al usuario.

## Relación con otras skills de este plugin

- Si la pregunta es si el RGPD mismo aplica a una organización
  latinoamericana (no sobre normativa conexa), remite a
  `aplicabilidad-latam-gdpr`.
- Si la pregunta es sobre jurisprudencia del TJUE, remite a
  `jurisprudencia-tjue-gdpr`.
- Si la pregunta es sobre el texto del propio RGPD (articulado o
  considerandos), remite a la skill sustantiva correspondiente del
  corpus empaquetado.

## Límites

- Esta skill tiene un nivel de verificación distinto al resto del plugin,
  porque no opera contra un corpus empaquetado fijo, sino contra búsqueda
  en vivo.
- No es una opinión legal definitiva; el análisis comparado que produzcas
  requiere revisión de un abogado habilitado en cada jurisdicción concreta
  antes de usarse con consecuencias legales.
