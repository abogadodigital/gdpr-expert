---
name: aplicabilidad-latam-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "aplica el RGPD/GDPR a
  mi cliente o a mi empresa en [cualquier país de América Latina]", "cuándo
  un abogado latinoamericano debe preocuparse por el RGPD", "mi cliente
  vende a consumidores europeos, ¿debe cumplir el RGPD", "qué es el
  representante en la Unión Europea del art. 27", "necesito nombrar un
  representante en la UE", "qué pasa si mi empresa latinoamericana recibe
  datos personales de una empresa europea como encargado del tratamiento",
  "el RGPD me obliga aunque no tenga oficina en Europa", o en general
  cuando necesite analizar si el Reglamento (UE) 2016/679 resulta aplicable
  a los hechos de un caso concreto de un cliente o cliente potencial
  situado en cualquier país de América Latina. Esta skill es
  jurisdiccionalmente neutra: no está diseñada para un solo país
  latinoamericano, sino para cualquiera.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Aplicabilidad extraterritorial del RGPD a organizaciones de América Latina

Analiza si el Reglamento (UE) 2016/679 resulta aplicable a una
organización, empresa o profesional situado en cualquier país de América
Latina, con base exclusivamente en el texto del propio RGPD. Esta skill no
asume la perspectiva de ningún país latinoamericano en particular: aplica
el mismo análisis territorial con independencia de si el usuario es de
México, Argentina, Colombia, Chile, Perú, Brasil o cualquier otro país de
la región.

## Por qué esta skill es necesaria

El error más frecuente de un abogado latinoamericano que no litiga
habitualmente en la Unión Europea es asumir que el RGPD "no le aplica" por
no operar dentro de la Unión. Eso es falso en un número significativo de
casos: el art. 3 RGPD tiene alcance extraterritorial expreso, y su
desconocimiento puede dejar a un cliente expuesto a las sanciones del art.
83 sin que su abogado lo haya advertido a tiempo.

## Marco de análisis (basado en el art. 3 RGPD)

Aplica, en este orden, las tres hipótesis del art. 3 (texto íntegro
disponible en `marco-general-gdpr`, corpus
`corpus_disposiciones_generales_gdpr.json`):

1. **Establecimiento en la Unión (art. 3.1).** ¿La organización
   latinoamericana tiene un establecimiento en algún Estado miembro de la
   Unión Europea (filial, sucursal, oficina, incluso una persona con
   actividad estable)? Si sí, el RGPD aplica a todo el tratamiento
   realizado en el contexto de las actividades de ese establecimiento,
   **independientemente de si el tratamiento en sí ocurre dentro o fuera de
   la Unión**. Esta hipótesis suele pasarse por alto: no exige que el
   tratamiento de datos ocurra en Europa, solo que esté vinculado a las
   actividades de un establecimiento europeo.
2. **Oferta de bienes o servicios, o control de comportamiento, dirigidos a
   interesados en la Unión (art. 3.2), sin establecimiento en la Unión.**
   Esta es la hipótesis extraterritorial propiamente dicha y la más
   relevante para la mayoría de las organizaciones latinoamericanas. Se
   activa si concurren dos elementos:
   - **Interesados que residan en la Unión Europea** (no exige
     nacionalidad europea, ni que el interesado esté físicamente en la
     Unión en el momento del tratamiento — el criterio relevante es la
     residencia).
   - Y, además, alguno de estos dos supuestos:
     - **a) Oferta de bienes o servicios** a esos interesados,
       "independientemente de si a estos se les requiere su pago" (así lo
       dice expresamente el art. 3.2.a) — un servicio gratuito (p. ej. una
       app, un boletín, un curso en línea) puede activar igualmente el
       RGPD. Indicios relevantes para valorar si hay "oferta dirigida" a la
       Unión (criterio desarrollado por el CEPD/EDPB, no exhaustivo en el
       propio artículo): uso de una lengua o moneda de un Estado miembro
       distinta de la del país de origen del responsable, mención expresa
       de clientes o usuarios de la Unión, envíos a direcciones de la
       Unión, uso de un dominio de nivel superior de un Estado miembro
       (p. ej. ".de", ".fr", ".es"), publicidad dirigida específicamente a
       audiencias de la Unión.
     - **b) Control del comportamiento** de esos interesados, "en la medida
       en que este tenga lugar en la Unión" (art. 3.2.b) — típicamente
       mediante rastreo, elaboración de perfiles, cookies de seguimiento o
       analítica de comportamiento en línea aplicada a usuarios ubicados en
       la Unión, con el propósito de tomar decisiones sobre ellos o de
       analizar/predecir sus preferencias, comportamientos o actitudes.
   - La mera **accesibilidad** de un sitio web o app desde la Unión Europea,
     sin ninguno de los indicios anteriores de oferta dirigida o de
     control del comportamiento, **no basta por sí sola** para activar el
     RGPD — este es el matiz que con más frecuencia se pasa por alto en
     sentido contrario (sobreestimar la aplicabilidad).
3. **Lugar donde el Derecho de un Estado miembro es aplicable por Derecho
   internacional público (art. 3.3).** Hipótesis residual, poco frecuente
   en la práctica de un despacho latinoamericano (típicamente embajadas,
   consulados o buques/aeronaves bajo pabellón de un Estado miembro).

## Consecuencia práctica más relevante: el representante del art. 27

Si el análisis anterior concluye que el RGPD aplica bajo la hipótesis 2
(sin establecimiento en la Unión), la organización latinoamericana está
en principio obligada, conforme al **art. 27 RGPD** (texto íntegro en
`obligaciones-responsable-encargado-gdpr`, corpus
`corpus_responsable_encargado_gdpr.json`), a designar por escrito un
**representante establecido en uno de los Estados miembros** donde estén
los interesados afectados, salvo que el tratamiento sea ocasional, no
incluya un tratamiento a gran escala de categorías especiales de datos o de
datos de condenas/infracciones penales, y no entrañe probablemente un
riesgo para los derechos y libertades de las personas físicas (excepción
del art. 27.2.a). Explica siempre esta obligación cuando el análisis del
art. 3.2 resulte positivo, ya que suele ser el primer paso de cumplimiento
concreto y accionable para el cliente.

## Cómo estructurar la respuesta

1. Pide o identifica los hechos relevantes: ¿la organización tiene
   presencia física, filial o personal en algún Estado miembro? ¿A quién
   dirige sus bienes o servicios? ¿Hay indicios de oferta dirigida a la
   Unión? ¿Realiza seguimiento o elaboración de perfiles de usuarios
   ubicados en la Unión?
2. Aplica expresamente las tres hipótesis del art. 3, en el orden anterior,
   citando el texto exacto de cada apartado (usa `marco-general-gdpr` para
   el texto íntegro y el formato de `citas-legales-gdpr`).
3. Concluye si el RGPD aplica o no, y bajo qué hipótesis concretamente.
4. Si aplica, señala la obligación de representante (art. 27) y remite a
   `obligaciones-responsable-encargado-gdpr` para el resto de las
   obligaciones sustantivas (seguridad, registro de actividades, DPO si
   corresponde), a `transferencias-internacionales-gdpr` si además hay
   flujos de datos entre la organización latinoamericana y la Unión, y a
   `recursos-sanciones-gdpr` para la exposición sancionadora.
5. Si el cliente además está sujeto a la ley de protección de datos de su
   propio país (lo habitual), aclara que ambos regímenes —el nacional y el
   RGPD, si aplica— operan de forma acumulativa, no sustitutiva; para el
   régimen nacional mexicano existe el plugin dedicado
   `data-privacy-law-expert-mx`, y para el de otros países de la región
   remite a `normativa-conexa-gdpr`.

## Apoyo interpretativo

Los considerandos 22 a 25 desarrollan específicamente el ámbito de
aplicación territorial del art. 3, incluidos los criterios de "oferta
dirigida" (considerando 23) y de "control del comportamiento"
(considerando 24). Cítalos siempre como apoyo interpretativo del art. 3,
nunca como fundamento autónomo — usa `considerandos-gdpr`.

## Límites

- Este análisis se basa exclusivamente en el texto del RGPD y en los
  criterios interpretativos oficiales conocidos (considerandos, y
  directrices del CEPD/EDPB si están disponibles vía
  `normativa-conexa-gdpr`); no sustituye un análisis casuístico completo, que
  típicamente requiere revisar el sitio web, las políticas de privacidad,
  los términos de servicio y el modelo de negocio real de la organización.
- No es una opinión legal definitiva; la conclusión sobre aplicabilidad del
  RGPD a un caso concreto debe ser validada por un abogado antes de
  comunicarse al cliente como definitiva, y —si el caso lo amerita— por un
  abogado habilitado en algún Estado miembro de la Unión Europea.
