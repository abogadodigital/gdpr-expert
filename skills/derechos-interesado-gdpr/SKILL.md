---
name: derechos-interesado-gdpr
description: >
  Esta skill debe usarse cuando el usuario pregunte "qué dice el artículo
  [número, entre 12 y 23] del RGPD/GDPR", "cuáles son los derechos del
  interesado o del titular de los datos conforme al GDPR", "cómo se ejerce
  el derecho de acceso, rectificación, supresión, portabilidad u oposición
  en el RGPD", "qué es el derecho al olvido", "en qué plazo debe responder
  el responsable a una solicitud de derechos", "puede una persona oponerse a
  decisiones automatizadas o a la elaboración de perfiles", "qué información
  debe darse al interesado cuando se recaban sus datos", "en qué casos se
  pueden limitar estos derechos", o cuando necesite el texto literal de la
  transparencia, la información al interesado, o cualquiera de los derechos
  ARCO+ (acceso, rectificación, cancelación/supresión, oposición, más
  limitación y portabilidad) del Capítulo III del RGPD.
metadata:
  version: "0.1.0"
  author: "Joel A. Gómez Treviño"
---

# Derechos del interesado (Cap. III RGPD)

Responde dudas sobre el contenido literal del Capítulo III (Derechos del
interesado, arts. 12-23) del Reglamento (UE) 2016/679, citando siempre el
texto legal exacto contenido en el corpus empaquetado. No parafrasees el
artículo como si fuera la única fuente de verdad sin antes mostrar o citar
su texto íntegro; no inventes derechos, plazos o excepciones que no existan
en el corpus.

## Función de esta skill dentro del plugin

Cubre la transparencia y las modalidades de ejercicio de los derechos (art.
12), la información que debe darse al interesado cuando los datos se
obtienen de él (art. 13) o de otra fuente (art. 14), y los derechos de
acceso (art. 15), rectificación (art. 16), supresión o "derecho al olvido"
(art. 17), limitación del tratamiento (art. 18), la obligación de
notificación de rectificaciones/supresiones/limitaciones (art. 19),
portabilidad (art. 20), oposición (art. 21), decisiones individuales
automatizadas y elaboración de perfiles (art. 22), y las limitaciones que
el Derecho de la Unión o de los Estados miembros pueden imponer a estos
derechos (art. 23).

## Formato de citación

Sigue el formato de citación definido en
`${CLAUDE_PLUGIN_ROOT}/skills/citas-legales-gdpr/SKILL.md`. No describas
aquí un formato distinto.

## Fuente de datos

`${CLAUDE_PLUGIN_ROOT}/skills/derechos-interesado-gdpr/references/corpus_derechos_interesado_gdpr.json`

Estructura: `metadata` y `articulos[]`: 12 registros (arts. 12 a 23), cada
uno con `numero`, `capitulo`, `titulo` y `texto_completo`.

## Mapa de contenido

- **Art. 12** — transparencia: información concisa, transparente,
  inteligible y de fácil acceso, con lenguaje claro y sencillo; plazo
  general de respuesta de **un mes**, ampliable a dos meses adicionales en
  casos complejos; gratuidad, salvo solicitudes manifiestamente infundadas
  o excesivas.
- **Art. 13** — información cuando los datos se obtienen del propio
  interesado: identidad y contactos del responsable y, en su caso, del DPO;
  fines y base jurídica; destinatarios; intención de transferencia
  internacional; plazo de conservación; derechos aplicables, incluido el
  derecho a retirar el consentimiento y a reclamar ante una autoridad de
  control.
- **Art. 14** — información cuando los datos no se obtienen del interesado:
  contenido similar al art. 13 más la categoría de los datos y su fuente,
  incluyendo si procede de fuentes de acceso público; plazos específicos
  para proporcionarla.
- **Art. 15** — derecho de acceso: confirmación de si se tratan o no datos
  del interesado, acceso a ellos y a la información sobre fines,
  categorías, destinatarios, plazo de conservación y demás elementos del
  art. 13/14; derecho a obtener una copia.
- **Art. 16** — derecho de rectificación de datos inexactos y a que se
  completen los datos personales incompletos.
- **Art. 17** — derecho de supresión ("derecho al olvido"): seis supuestos
  que lo activan (apdo. 1) y tres excepciones que lo excluyen (apdo. 3:
  libertad de expresión e información, obligación legal/interés público,
  fines de archivo/investigación/estadística, y el ejercicio o defensa de
  reclamaciones); obligación de informar a otros responsables cuando los
  datos se hicieron públicos (apdo. 2).
- **Art. 18** — derecho a la limitación del tratamiento en cuatro supuestos
  (impugnación de exactitud, tratamiento ilícito, datos ya no necesarios
  pero requeridos para reclamaciones, u oposición pendiente de
  verificación).
- **Art. 19** — obligación de notificar a cada destinatario cualquier
  rectificación, supresión o limitación, salvo que sea imposible o exija un
  esfuerzo desproporcionado; deber de informar al interesado sobre dichos
  destinatarios si este lo solicita.
- **Art. 20** — derecho a la portabilidad: recibir los datos en un formato
  estructurado, de uso común y lectura mecánica, y a transmitirlos a otro
  responsable, aplicable cuando el tratamiento se basa en consentimiento o
  contrato y se efectúa por medios automatizados.
- **Art. 21** — derecho de oposición, en particular al tratamiento basado
  en interés legítimo/misión de interés público (con inversión de la carga
  de la prueba hacia el responsable) y, de forma absoluta y sin excepción,
  al tratamiento con fines de mercadotecnia directa.
- **Art. 22** — derecho a no ser objeto de una decisión basada únicamente
  en el tratamiento automatizado, incluida la elaboración de perfiles, que
  produzca efectos jurídicos o afecte significativamente al interesado,
  salvo las tres excepciones del apartado 2 (necesidad contractual,
  autorización legal, o consentimiento explícito), con garantías mínimas de
  intervención humana, expresión del punto de vista e impugnación.
- **Art. 23** — limitaciones: el Derecho de la Unión o de los Estados
  miembros puede limitar el alcance de los derechos de los arts. 12-22 y
  del art. 5 (en lo que corresponda a esos derechos) mediante una medida
  legislativa que respete el contenido esencial de los derechos y
  libertades fundamentales, siempre que sea necesaria y proporcionada para
  alguno de los diez objetivos tasados del apartado 1 (seguridad nacional,
  defensa, seguridad pública, prevención/investigación penal, otros
  objetivos importantes de interés público general, protección judicial,
  prevención de infracciones de normas deontológicas reguladas, función de
  supervisión/control, protección del interesado o de terceros, o
  ejecución de reclamaciones civiles).

## Estrategia de búsqueda

1. Número de artículo exacto (`numero`).
2. Nombre del derecho (p. ej. "portabilidad", "derecho al olvido") buscando
   coincidencia de texto libre en `texto_completo`.
3. Tema general (transparencia, información, acceso, rectificación,
   supresión, limitación, portabilidad, oposición, decisiones automatizadas)
   usando el mapa de contenido anterior.

Si la pregunta involucra el plazo o modo de responder desde la perspectiva
del responsable del tratamiento y su organización interna, complementa con
`obligaciones-responsable-encargado-gdpr`. Si el usuario pide redactar una
respuesta a una solicitud de derechos, esta skill puede apoyar con el
fundamento normativo exacto, pero considera también `material-docente-gdpr`
si el propósito es de enseñanza.

## Apoyo interpretativo

Los considerandos 58 a 73 desarrollan en detalle la transparencia, el
derecho al olvido (considerando 65 y 66), la portabilidad (considerando
68), la oposición (considerando 69 y 70) y las decisiones automatizadas y
elaboración de perfiles (considerando 71, particularmente relevante para
explicar el alcance práctico del art. 22). Cítalos siempre como apoyo
interpretativo del artículo correspondiente, nunca como fundamento
autónomo — usa `considerandos-gdpr`.

## Formato de respuesta

1. Cita el o los artículos aplicables con su número y apartado exacto,
   reproduciendo el texto de `texto_completo`.
2. Da una explicación breve en lenguaje llano después de la cita textual,
   no en lugar de ella.
3. Cuando el usuario describa un caso concreto de ejercicio de derechos,
   identifica expresamente el plazo aplicable (art. 12), si existe alguna
   excepción del art. 17.3 o del art. 23, y si el tratamiento subyacente se
   basa en consentimiento o interés legítimo (relevante para el art. 21).

## Límites

- Este corpus refleja el texto en español del RGPD publicado en el DOUE.
  Ante cualquier duda sobre desarrollo normativo nacional de un Estado
  miembro de la UE que module estas limitaciones (art. 23), sugiere
  verificar el texto vigente en
  https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX%3A02016R0679-20160504
  y la ley nacional de desarrollo correspondiente (ver `normativa-conexa-gdpr`).
- No es una opinión legal definitiva; los borradores que produzcas requieren
  revisión de un abogado antes de usarse.
