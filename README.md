# GDPR Expert

Plugin de Claude para la consulta y el análisis del **Reglamento (UE)
2016/679** del Parlamento Europeo y del Consejo, de 27 de abril de 2016
(Reglamento general de protección de datos, RGPD/GDPR). Empaqueta el texto
íntegro de los 99 artículos del Reglamento —dividido en ocho corpus
funcionales por capítulo— y los 173 considerandos de su preámbulo como
apoyo interpretativo, junto con trece skills funcionales para consulta
normativa, aplicabilidad territorial, transferencias internacionales,
búsqueda de jurisprudencia del Tribunal de Justicia de la Unión Europea
(TJUE), normativa conexa, generación de material docente y un formato de
citación unificado para todo el plugin.

Este es un proyecto público, jurisdiccionalmente neutro y sin identidad de
marca: no representa la postura de ningún despacho, asociación o marca
concreta, y está pensado para que cualquier abogado de habla hispana —en
particular de cualquier país de América Latina— pueda entender los
alcances y la aplicabilidad del RGPD, con independencia de su país de
origen.

Las skills se activan automáticamente cuando la solicitud del usuario
coincide con su propósito; no requieren invocación explícita.

## Corpus incluidos

| Archivo | Capítulo(s) del RGPD | Contenido | Artículos |
|---|---|---|---|
| `corpus_disposiciones_generales_gdpr.json` | Cap. I | Objeto, ámbito de aplicación material y territorial, 26 definiciones legales | 4 |
| `corpus_principios_gdpr.json` | Cap. II | Principios del tratamiento, bases de licitud, consentimiento (incluido el de menores), categorías especiales de datos, datos penales | 7 |
| `corpus_derechos_interesado_gdpr.json` | Cap. III | Transparencia, información, acceso, rectificación, supresión, limitación, portabilidad, oposición, decisiones automatizadas | 12 |
| `corpus_responsable_encargado_gdpr.json` | Cap. IV | Obligaciones generales, encargado del tratamiento, seguridad, notificación de violaciones, EIPD, DPD/DPO, códigos de conducta, certificación | 20 |
| `corpus_transferencias_gdpr.json` | Cap. V | Decisiones de adecuación, garantías adecuadas, normas corporativas vinculantes, excepciones | 7 |
| `corpus_autoridades_cooperacion_gdpr.json` | Cap. VI-VII | Autoridades de control, ventanilla única, mecanismo de coherencia, Comité Europeo de Protección de Datos | 26 |
| `corpus_recursos_sanciones_gdpr.json` | Cap. VIII | Reclamación, tutela judicial, representación de interesados, indemnización, multas administrativas | 8 |
| `corpus_tratamientos_especificos_gdpr.json` | Cap. IX-XI | Libertad de expresión, ámbito laboral, archivo e investigación, iglesias, actos delegados, disposiciones finales | 15 |
| `corpus_considerandos_gdpr.json` | Preámbulo | Los 173 considerandos, como apoyo interpretativo del articulado | — |

Total: 99 artículos + 173 considerandos = el Reglamento (UE) 2016/679
completo.

Fuente y fecha de corte: texto en español del RGPD publicado en el Diario
Oficial de la Unión Europea (DO L 119 de 4.5.2016, p. 1-88; versión
consolidada 02016R0679, aplicable desde el 4-5-2016). Antes de invocar
cualquier disposición en un escrito, verificar vigencia en la fuente
oficial:
https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504

El corpus se construyó exclusivamente a partir de la versión en español
publicada en EUR-Lex; no se cotejó frente a otras versiones lingüísticas
del Reglamento (todas igualmente auténticas conforme al Derecho de la
Unión Europea).

## Skills incluidas

1. **marco-general-gdpr** — objeto, ámbito de aplicación material y
   territorial, y las 26 definiciones legales del art. 4 (Cap. I).
2. **principios-tratamiento-gdpr** — principios del tratamiento, bases de
   licitud, consentimiento y categorías especiales de datos (Cap. II).
3. **derechos-interesado-gdpr** — transparencia y los ocho derechos del
   interesado, incluidos el derecho al olvido y la portabilidad (Cap. III).
4. **obligaciones-responsable-encargado-gdpr** — responsabilidad proactiva,
   seguridad, notificación de brechas, EIPD, DPD/DPO, códigos de conducta y
   certificación (Cap. IV).
5. **transferencias-internacionales-gdpr** — decisiones de adecuación,
   cláusulas contractuales tipo, normas corporativas vinculantes y
   excepciones para transferencias a terceros países (Cap. V).
6. **autoridades-cooperacion-gdpr** — autoridades de control, ventanilla
   única, mecanismo de coherencia y el Comité Europeo de Protección de
   Datos (Cap. VI-VII).
7. **recursos-sanciones-gdpr** — reclamación, tutela judicial,
   indemnización y el régimen de multas administrativas del art. 83
   (Cap. VIII).
8. **tratamientos-especificos-gdpr** — libertad de expresión, ámbito
   laboral, archivo e investigación, iglesias, actos delegados y
   disposiciones finales (Cap. IX-XI).
9. **considerandos-gdpr** — localiza y cita los 173 considerandos del
   preámbulo como apoyo interpretativo del articulado, nunca como
   fundamento autónomo.
10. **jurisprudencia-tjue-gdpr** *(siempre en vivo)* — busca y cita
    sentencias del Tribunal de Justicia de la Unión Europea sobre el RGPD.
    Este plugin no empaqueta un corpus jurisprudencial propio.
11. **normativa-conexa-gdpr** *(en vivo)* — Directiva ePrivacy, decisiones
    de adecuación, directrices del CEPD/EDPB, leyes nacionales de
    desarrollo del RGPD y análisis comparado con leyes latinoamericanas de
    protección de datos.
12. **aplicabilidad-latam-gdpr** — analiza si el RGPD aplica
    extraterritorialmente (art. 3) a una organización de cualquier país de
    América Latina, y la consecuencia práctica del representante del art.
    27. Jurisdiccionalmente neutra: no está diseñada para un solo país.
13. **material-docente-gdpr** — genera resúmenes temáticos, casos
    prácticos, reactivos de examen, flashcards y cuadros comparativos para
    la enseñanza del RGPD.
14. **citas-legales-gdpr** — define el formato único y obligatorio de
    citación de artículos, considerandos y jurisprudencia del TJUE que usan
    las demás skills de este plugin, evitando que cada una describa su
    propio formato de forma inconsistente.

## Instalación

Instala este plugin en Claude Code, Claude Cowork o cualquier entorno
compatible con el estándar de plugins de Claude, apuntando al directorio de
este repositorio o al archivo `.plugin` empaquetado.

## Limitaciones

- Los corpus normativos son documentos de trabajo generados a partir del
  texto oficial del RGPD en español; no sustituyen la consulta directa a
  la fuente oficial (https://eur-lex.europa.eu), particularmente ante
  eventuales reformas al Reglamento.
- Este plugin no empaqueta jurisprudencia del TJUE ni las leyes nacionales
  de desarrollo de cada Estado miembro de la Unión Europea o de cada país
  de América Latina: esa información se obtiene mediante búsqueda en vivo
  (`jurisprudencia-tjue-gdpr`, `normativa-conexa-gdpr`) y requiere un
  conector de búsqueda jurídica o acceso web disponible en el entorno;
  degrada de forma controlada si no está disponible.
- Ninguna skill de este plugin constituye asesoría legal definitiva. Todo
  borrador, dictamen o análisis producido requiere revisión de un abogado
  —idealmente habilitado en la jurisdicción concreta del caso— antes de
  usarse con consecuencias legales.
- La skill `aplicabilidad-latam-gdpr` ofrece un marco de análisis general
  aplicable a cualquier país de América Latina; no sustituye el análisis
  casuístico completo de cada caso concreto.

## Autoría

**Joel A. Gómez Treviño**

## Licencia

CC BY-NC-SA 4.0 (con condiciones adicionales de uso no comercial) — ver
`LICENSE.md`. Este proyecto se distribuye deliberadamente sin identidad de
marca propia, con la sola atribución de autoría que exige la licencia.
