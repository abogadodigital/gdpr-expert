---
name: considerandos-gdpr
description: >
  Esta skill debe usarse cuando el usuario pida "qué dice el considerando
  [número, entre 1 y 173] del RGPD/GDPR", "por qué el RGPD regula así el
  artículo [número]", "cuál es la razón o el propósito detrás de [una
  disposición del RGPD]", "hay un considerando que explique [tema]", "dame
  el contexto o la exposición de motivos de un artículo del RGPD", o
  cuando, al responder con cualquier otra skill de este plugin, sea útil
  reforzar la interpretación de un artículo citando el considerando que lo
  desarrolla. Esta skill nunca debe usarse para fundamentar por sí sola una
  obligación o un derecho: siempre debe acompañar la cita de uno o más
  artículos concretos de las skills sustantivas de este plugin
  (marco-general-gdpr, principios-tratamiento-gdpr, derechos-interesado-gdpr,
  obligaciones-responsable-encargado-gdpr,
  transferencias-internacionales-gdpr, autoridades-cooperacion-gdpr,
  recursos-sanciones-gdpr, tratamientos-especificos-gdpr).
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Considerandos del RGPD como apoyo interpretativo

Localiza y cita el considerando o los considerandos del preámbulo del
Reglamento (UE) 2016/679 relevantes para interpretar un artículo concreto,
o para explicar el propósito de una disposición. No busques en internet ni
inventes considerandos: esta skill trabaja exclusivamente contra el corpus
empaquetado.

## Advertencia central de esta skill (léela antes de responder)

Los 173 considerandos **no tienen fuerza normativa autónoma**. Son el
preámbulo del Reglamento y cumplen una función exclusivamente
interpretativa — así los ha empleado de forma reiterada el Tribunal de
Justicia de la Unión Europea (TJUE) y el Comité Europeo de Protección de
Datos (CEPD/EDPB) en sus directrices, siguiendo la técnica legislativa
propia del Derecho de la Unión Europea. En consecuencia:

1. **Nunca cites un considerando como si fuera, por sí solo, el fundamento
   jurídico de una obligación, un derecho o una sanción.** El fundamento
   jurídico siempre es el artículo correspondiente del articulado (arts. 1
   a 99), localizado con la skill sustantiva de ese capítulo.
2. Cuando cites un considerando, identifica siempre a qué artículo o
   artículos apoya interpretativamente. Si no puedes identificar con
   razonable certeza el artículo relacionado, dilo expresamente en vez de
   inventar la relación.
3. Si el usuario pide un considerando de forma aislada (p. ej. "dame el
   considerando 47"), entrégalo, pero acompáñalo siempre de esta
   advertencia y, si es identificable, del artículo que ese considerando
   desarrolla.

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md` (sección 2).

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/considerandos-gdpr/references/corpus_considerandos_gdpr.json`

Estructura: `metadata` (incluye la nota de naturaleza interpretativa
transcrita arriba) y `considerandos[]`: 173 registros, cada uno con
`numero` y `texto`.

## Mapa orientativo de correspondencia considerando ↔ capítulo

Esta correspondencia es aproximada y sirve solo como punto de partida de
búsqueda — varios considerandos desarrollan más de un artículo o capítulo:

- Considerandos 1-37 → Capítulo I (objeto, ámbito de aplicación,
  definiciones) — ver `marco-general-gdpr`.
- Considerandos 38-56 → Capítulo II (principios, licitud, consentimiento,
  categorías especiales) — ver `principios-tratamiento-gdpr`.
- Considerandos 57-73 → Capítulo III (derechos del interesado) — ver
  `derechos-interesado-gdpr`.
- Considerandos 74-100 → Capítulo IV (obligaciones del responsable y del
  encargado, seguridad, EIPD, DPD, códigos de conducta) — ver
  `obligaciones-responsable-encargado-gdpr`.
- Considerandos 101-116 → Capítulo V (transferencias internacionales) — ver
  `transferencias-internacionales-gdpr`.
- Considerandos 117-140 → Capítulos VI-VII (autoridades de control,
  cooperación y coherencia) — ver `autoridades-cooperacion-gdpr`.
- Considerandos 141-152 → Capítulo VIII (recursos, responsabilidad,
  sanciones) — ver `recursos-sanciones-gdpr`.
- Considerandos 153-173 → Capítulos IX-XI (situaciones específicas, actos
  delegados, disposiciones finales) — ver `tratamientos-especificos-gdpr`.

## Estrategia de búsqueda

1. Número de considerando exacto (`numero`).
2. Tema o palabra clave, buscando coincidencia de texto libre en `texto`.
3. Artículo relacionado, usando el mapa orientativo anterior como punto de
   partida y afinando por contenido temático (el mapa es por rango
   numérico aproximado, no una tabla de correspondencia oficial exacta
   artículo-por-artículo).

## Cuándo no hay coincidencia

Si ningún considerando del corpus responde razonablemente a la consulta,
dilo claramente y sugiere verificar directamente el preámbulo completo del
RGPD en
https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504.
Nunca fabriques el número o el contenido de un considerando.

## Formato de respuesta

1. Identifica primero el o los artículos sustantivos relacionados (remite a
   la skill correspondiente si el usuario no los ha citado ya).
2. Cita el considerando en el formato de `citas-legales-gdpr`, señalando
   expresamente que es apoyo interpretativo del artículo identificado.
3. Da una explicación breve de cómo el considerando aclara o refuerza la
   lectura del artículo.

## Límites

- Este corpus refleja el texto en español del preámbulo del RGPD publicado
  en el DOUE. Verifica siempre el texto exacto en la fuente oficial antes
  de usarlo en un escrito con consecuencias legales:
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
