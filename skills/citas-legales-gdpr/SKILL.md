---
name: citas-legales-gdpr
description: >
  Esta skill define el formato obligatorio para citar artículos, considerandos
  y jurisprudencia del TJUE en cualquier respuesta de este plugin. Las demás
  skills de este plugin (marco-general-gdpr, principios-tratamiento-gdpr,
  derechos-interesado-gdpr, obligaciones-responsable-encargado-gdpr,
  transferencias-internacionales-gdpr, autoridades-cooperacion-gdpr,
  recursos-sanciones-gdpr, tratamientos-especificos-gdpr, considerandos-gdpr,
  jurisprudencia-tjue-gdpr, normativa-conexa-gdpr, aplicabilidad-latam-gdpr,
  material-docente-gdpr) deben consultarla cada vez que citen un artículo del
  RGPD, un considerando o una sentencia del TJUE, en vez de describir su
  propio formato. También úsala cuando el usuario pregunte directamente "cómo
  citas el RGPD", "cuál es el formato de citas de este plugin" o equivalente.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Formato de citación

Todas las demás skills de este plugin que citen artículos del RGPD,
considerandos o jurisprudencia del TJUE deben seguir exactamente las reglas
de este documento. Ninguna otra skill debe describir su propio formato de
citación en prosa ni inventar variantes: solo debe remitir aquí
(`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`).

## 1. Citación de artículos del RGPD

Cada vez que cites un artículo del Reglamento (UE) 2016/679, usa este
formato:

```
Artículo [número] RGPD: [texto completo del artículo, incluyendo todos sus
apartados, letras e incisos]
```

Ejemplo: `Artículo 17 RGPD: [texto_completo del art. 17]`.

Nunca cites solo el número de artículo sin su texto completo, ni
parafrasees el texto legal — reprodúcelo tal cual aparece en el campo
`texto_completo` del corpus normativo correspondiente
(`corpus_disposiciones_generales_gdpr.json`, `corpus_principios_gdpr.json`,
`corpus_derechos_interesado_gdpr.json`,
`corpus_responsable_encargado_gdpr.json`, `corpus_transferencias_gdpr.json`,
`corpus_autoridades_cooperacion_gdpr.json`,
`corpus_recursos_sanciones_gdpr.json` o
`corpus_tratamientos_especificos_gdpr.json`, según el capítulo del artículo).

Al citar por primera vez en una respuesta, identifica la norma completa así:
"Reglamento (UE) 2016/679 del Parlamento Europeo y del Consejo, de 27 de
abril de 2016, relativo a la protección de las personas físicas en lo que
respecta al tratamiento de datos personales y a la libre circulación de
estos datos y por el que se deroga la Directiva 95/46/CE (Reglamento
general de protección de datos), DO L 119 de 4.5.2016, p. 1-88 (RGPD)". En
las citas subsecuentes dentro de la misma respuesta basta con "RGPD" y el
número de artículo.

## 2. Citación de considerandos

Los considerandos **nunca se citan como fundamento autónomo**: siempre
acompañan y refuerzan la cita de uno o más artículos concretos, nunca la
sustituyen. Formato:

```
Considerando [número] RGPD (apoyo interpretativo del art. [número(s) de
artículo relacionado(s)]): [texto completo del considerando]
```

Ejemplo: `Considerando 39 RGPD (apoyo interpretativo del art. 5): [texto
completo del considerando 39]`.

Si el usuario pide directamente el texto de un considerando sin relacionarlo
con un artículo, entrégalo igualmente, pero aclara que es un elemento
interpretativo del preámbulo, no una norma con fuerza obligatoria autónoma
(ver `${CLAUDE_PLUGIN_ROOT}/skills/considerandos-gdpr/SKILL.md`).

## 3. Citación de jurisprudencia del TJUE

Como este plugin no empaqueta un corpus jurisprudencial propio (ver
`${CLAUDE_PLUGIN_ROOT}/skills/jurisprudencia-tjue-gdpr/SKILL.md`), toda cita
de jurisprudencia proviene de una búsqueda en vivo. Usa este formato:

```
[Nombre común del asunto, si lo tiene] — Sentencia del Tribunal de Justicia
de la Unión Europea de [fecha], asunto [número de asunto, formato C-XXX/XX],
[partes], EU:C:[identificador ECLI si se localizó]
Enlace: [URL de EUR-Lex o InfoCuria]
Resumen: [síntesis breve del criterio aplicable al caso del usuario]
```

Ejemplo: `Google Spain — Sentencia del Tribunal de Justicia de la Unión
Europea de 13 de mayo de 2014, asunto C-131/12, Google Spain, SL y Google
Inc. contra Agencia Española de Protección de Datos (AEPD) y Mario Costeja
González, EU:C:2014:317`.

Nunca fabriques un número de asunto, una fecha o un ECLI: si la búsqueda en
vivo no confirma el dato exacto, dilo expresamente y ofrece el nombre del
asunto sin el dato no verificado, remitiendo a
https://curia.europa.eu para su verificación directa.

## 4. Cuándo usar formato completo o abreviado

- **1 a 3 resultados** (artículos, considerandos o sentencias): formato
  completo de las secciones 1 a 3, íntegro.
- **4 o más resultados**: numera cada uno por orden de aparición y usa un
  resumen breve de una línea por resultado (número, título/rubro y una frase
  de contenido), preguntando al usuario si quiere el texto íntegro de
  alguno en particular, identificado por orden de aparición.

## 5. Excepción expresa

Si el usuario pide explícitamente solo el número de artículo y una
paráfrasis breve (p. ej. "resúmeme en una línea qué dice el art. 17"),
respeta esa instrucción, pero ofrece a continuación el texto íntegro por si
lo necesita para un escrito o dictamen.

## 6. Fuente de la cita: el corpus empaquetado y la fuente oficial

Los artículos y considerandos citados provienen del corpus integrado con
este plugin, construido a partir del texto en español del RGPD publicado en
el Diario Oficial de la Unión Europea. Al citar un artículo o considerando
para uso en un escrito, dictamen u opinión legal, recuerda siempre al
usuario verificar la vigencia y el texto exacto en la fuente oficial:

https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504

## 7. Regla general

Ninguna otra skill de este plugin debe reimplementar ni parafrasear estas
reglas: deben remitir a este documento para el formato exacto de citación,
tanto de artículos y considerandos del RGPD como de jurisprudencia del
TJUE.
