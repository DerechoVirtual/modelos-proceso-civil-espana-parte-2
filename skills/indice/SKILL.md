---
name: indice
description: "Índice de los 37 formularios (parte 2 de 8) de escritos procesales civiles (demanda, contestación, prueba, vista, recusación, encabezamientos). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Escritos procesales civiles: índice de formularios (parte 2 de 8)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-proceso-civil-espana-parte-2:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 2 de 8** de «Escritos del proceso civil (LO 1/2025) · España». Aquí están: Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-proceso-civil-espana` (Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte)); `modelos-proceso-civil-espana-parte-3` (Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-4` (Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-5` (Solicitudes y expedientes (parte), Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-6` (Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-7` (Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte)); `modelos-proceso-civil-espana-parte-8` (Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Recursos e impugnaciones (8)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 894 | Impugnación del valor probatorio de documento público presentado por vía telemática | 2013 | `impugnacion-valor-probatorio-documento-publico-894` |
| 896 | Impugnación de la resolución que reconoce la justicia gratuita, ante el órgano judicial | 2013 | `impugnacion-resolucion-reconoce-justicia-gratuita-ante-896` |
| 968 | Impugnar el valor probatorio de un documento público | 2013 | `impugnar-valor-probatorio-documento-publico-968` |
| 979 | Impugnación de documentos presentados fuera del momento inicial | 2013 | `impugnacion-documentos-presentados-fuera-momento-inicial-979` |
| 983 | Oponerse a preguntas del interrogatorio | 2013 | `oponerse-preguntas-interrogatorio-983` |
| 1001 | Impugnar copias reprográficas | 2013 | `impugnar-copias-reprograficas-1001` |
| 1009 | Impugnación de documento privado | 2013 | `impugnacion-documento-privado-1009` |
| 1118 | Impugnar una traducción privada | 2013 | `impugnar-traduccion-privada-1118` |

## Contestaciones, oposiciones y alegaciones (29)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 1 | Alegaciones del demandante a las excepciones procesales de la contestación (juicio verbal) | 2026 | `alegaciones-demandante-excepciones-procesales-1` |
| 3 | Alegaciones sobre la prueba propuesta e impugnación de la cuantía (juicio verbal) | 2026 | `alegaciones-sobre-prueba-propuesta-e-impugnacion-cuantia-3` |
| 96 | Contestación y reconvención alegando compensación judicial | 2022 | `contestacion-reconvencion-alegando-compensacion-judicial-96` |
| 169 | Contestación a demanda verbal con allanamiento parcial | 2021 | `contestacion-demanda-verbal-allanamiento-parcial-169` |
| 341 | Oposición del deudor con reconvención | 2019 | `oposicion-deudor-reconvencion-341` |
| 403 | Alegaciones ante el Tribunal de Instancia contra la denegación de justicia gratuita | 2019 | `alegaciones-ante-tribunal-instancia-contra-denegacion-403` |
| 481 | Contestación a la demanda de nulidad por simulación | 2017 | `contestacion-demanda-nulidad-simulacion-481` |
| 496 | Oposición de los interesados | 2017 | `oposicion-interesados-496` |
| 524 | Contestación oponiendo prescripción de la acción | 2016 | `contestacion-oponiendo-prescripcion-accion-524` |
| 527 | Contestación oponiendo litispendencia | 2016 | `contestacion-oponiendo-litispendencia-527` |
| 575 | Oposición a la apreciación de oficio de falta de competencia objetiva | 2016 | `oposicion-apreciacion-oficio-falta-competencia-objetiva-575` |
| 616 | Alegaciones del demandante frente a la objeción de que la cantidad reclamada es incorrecta | 2015 | `alegaciones-demandante-frente-objecion-cantidad-616` |
| 703 | Alegaciones del solicitante: su incomparecencia obedeció a justa causa | 2015 | `alegaciones-solicitante-incomparecencia-obedecio-justa-703` |
| 710 | Alegaciones de los interesados | 2015 | `alegaciones-interesados-710` |
| 715 | Contestar la reconvención en juicio verbal | 2015 | `contestar-reconvencion-juicio-verbal-715` |
| 721 | Contestación a la demanda verbal con solicitud de vista | 2015 | `contestacion-demanda-verbal-solicitud-vista-721` |
| 740 | Alegaciones del solicitante frente a la posible falta de competencia objetiva del Juez | 2015 | `alegaciones-solicitante-frente-posible-falta-competencia-740` |
| 761 | Alegaciones del solicitante sobre la falta de competencia territorial del juez | 2015 | `alegaciones-solicitante-sobre-falta-competencia-761` |
| 764 | Oposición de los interesados con paso a contencioso (plazo para cumplir una obligación) | 2015 | `oposicion-interesados-paso-contencioso-plazo-cumplir-764` |
| 765 | Alegaciones del solicitante sobre la falta de competencia territorial del LAJ | 2015 | `alegaciones-solicitante-sobre-falta-competencia-765` |
| 770 | Alegaciones del solicitante sobre la falta de competencia objetiva del LAJ | 2015 | `alegaciones-solicitante-sobre-falta-competencia-objetiva-770` |
| 784 | Alegaciones del interesado sobre actuaciones posteriores a la comparecencia | 2015 | `alegaciones-interesado-sobre-actuaciones-posteriores-784` |
| 834 | Oposición del interesado a las operaciones divisorias | 2013 | `oposicion-interesado-operaciones-divisorias-834` |
| 929 | Oposición del demandante en la audiencia previa a la excepción de inadecuación de procedimiento | 2013 | `oposicion-demandante-audiencia-previa-excepcion-929` |
| 956 | Contestación a la impugnación de sentencia | 2013 | `contestacion-impugnacion-sentencia-956` |
| 958 | Contestar a la demanda en juicio verbal | 2013 | `contestar-demanda-juicio-verbal-958` |
| 985 | Contestar a la reconvención implícita por compensación o nulidad: modelo general | 2013 | `contestar-reconvencion-implicita-compensacion-nulidad-985` |
| 988 | Reconvención por otrosí | 2013 | `reconvencion-otrosi-988` |
| 989 | Alegaciones sobre acumulación de acciones en la audiencia previa | 2013 | `alegaciones-sobre-acumulacion-acciones-audiencia-previa-989` |
