---
name: indice
description: "Índice de los 35 formularios de Despido colectivo y ERTE — Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Despido colectivo y ERTE — Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos: índice de formularios

> Plugin `formularios-ere-y-erte-documentos` · 35 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los procedimientos colectivos: despido colectivo y ERTE por causas económicas, técnicas, organizativas o de producción y por fuerza mayor, comisión negociadora, periodo de consultas y actas, comunicaciones a la autoridad laboral, Mecanismo RED y demandas contra el despido colectivo.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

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

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-ere-y-erte-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-ere-y-erte`: Demandas y solicitudes y Escritos de trámite

### Contratos, pactos y cláusulas (3)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0599 | Acuerdo con los representantes que cierra el periodo de consultas de un ERTE por causas ETOP | `acuerdo-representantes-cierra-periodo-consultas-erte-lab-0599` |
| LAB-0607 | Acuerdo de la empresa y los representantes en el periodo de consultas del despido colectivo | `acuerdo-empresa-representantes-periodo-consultas-lab-0607` |
| LAB-0612 | Acuerdo que designa al socio trabajador de cooperativa que causa baja por causas ETOP o fuerza mayor | `acuerdo-designa-socio-trabajador-cooperativa-causa-lab-0612` |
### Estatutos, actas, certificaciones y escrituras (11)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0561 | Acta de consultas del despido colectivo | `acta-consultas-despido-colectivo-lab-0561` |
| LAB-0569 | Acta en que la plantilla sin representantes elige la comisión negociadora del despido colectivo | `acta-plantilla-sin-representantes-elige-comision-lab-0569` |
| LAB-0572 | Acta del periodo de consultas de un ERTE de reducción de jornada o suspensión de contratos | `acta-periodo-consultas-erte-reduccion-jornada-lab-0572` |
| LAB-0584 | Acta de apertura del periodo de consultas en el despido colectivo | `acta-apertura-periodo-consultas-despido-colectivo-lab-0584` |
| LAB-0586 | Acta del calendario de reuniones del periodo de consultas en el despido colectivo | `acta-calendario-reuniones-periodo-consultas-despido-lab-0586` |
| LAB-0588 | Certificado de que la empresa no está obligada a auditar sus cuentas, para el periodo de consultas | `certificado-empresa-no-esta-obligada-auditar-cuentas-lab-0588` |
| LAB-0594 | Acta final del periodo de consultas de un ERTE por causas ETOP | `acta-final-periodo-consultas-erte-causas-etop-lab-0594` |
| LAB-0609 | Acta final sin acuerdo de las consultas de un ERTE de reducción de jornada o suspensión | `acta-final-sin-acuerdo-consultas-erte-reduccion-lab-0609` |
| LAB-0610 | Acta que cierra sin acuerdo el periodo de consultas del despido colectivo | `acta-cierra-sin-acuerdo-periodo-consultas-despido-lab-0610` |
| LAB-0611 | Acta que cierra con acuerdo el periodo de consultas del despido colectivo | `acta-cierra-acuerdo-periodo-consultas-despido-colectivo-lab-0611` |
| LAB-0613 | Acta de reunión de consultas en un ERTE de suspensión de contratos o reducción de jornada | `acta-reunion-consultas-erte-suspension-contratos-lab-0613` |
### Comunicaciones, requerimientos y cartas (21)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0565 | Aviso de la empresa a los representantes legales de que va a iniciar un despido colectivo | `aviso-empresa-representantes-legales-va-iniciar-lab-0565` |
| LAB-0566 | Aviso de la empresa a los trabajadores sin representantes de que va a iniciar un despido colectivo | `aviso-empresa-trabajadores-sin-representantes-va-lab-0566` |
| LAB-0570 | Comunicación de la empresa que abre el periodo de consultas del despido colectivo | `comunicacion-empresa-abre-periodo-consultas-despido-lab-0570` |
| LAB-0573 | Comunicación electrónica al SEPE de los datos del ERTE una vez terminada su tramitación | `comunicacion-electronica-sepe-datos-erte-vez-terminada-lab-0573` |
| LAB-0574 | Aviso de la empresa a los representantes de que va a iniciar un ERTE de reducción o suspensión | `aviso-empresa-representantes-va-iniciar-erte-reduccion-lab-0574` |
| LAB-0575 | Aviso fehaciente a los trabajadores sin representantes de un ERTE por causas ETOP | `aviso-fehaciente-trabajadores-sin-representantes-erte-lab-0575` |
| LAB-0587 | Comunicación a la autoridad laboral del inicio del periodo de consultas del despido colectivo | `comunicacion-autoridad-laboral-inicio-periodo-lab-0587` |
| LAB-0592 | Comunicación a la autoridad laboral del inicio de consultas de un ERTE por causas ETOP | `comunicacion-autoridad-laboral-inicio-consultas-erte-lab-0592` |
| LAB-0593 | Comunicación a la autoridad laboral del fin de las consultas con acuerdo en un ERTE por causas ETOP | `comunicacion-autoridad-laboral-fin-consultas-acuerdo-lab-0593` |
| LAB-0596 | Comunicación a la autoridad laboral de la decisión final sin acuerdo en un ERTE por causas ETOP | `comunicacion-autoridad-laboral-decision-final-sin-lab-0596` |
| LAB-0597 | Solicitud a la autoridad laboral para que constate la fuerza mayor temporal en un ERTE | `solicitud-autoridad-laboral-constate-fuerza-mayor-lab-0597` |
| LAB-0598 | Comunicación a los representantes de la solicitud de ERTE por fuerza mayor temporal | `comunicacion-representantes-solicitud-erte-fuerza-lab-0598` |
| LAB-0600 | Solicitud de la empresa a la autoridad laboral para extinguir contratos por fuerza mayor | `solicitud-empresa-autoridad-laboral-extinguir-lab-0600` |
| LAB-0601 | Comunicación a los representantes de la solicitud de extinción de contratos por fuerza mayor | `comunicacion-representantes-solicitud-extincion-lab-0601` |
| LAB-0602 | Carta individual de despido a cada trabajador afectado por el despido colectivo | `carta-individual-despido-cada-trabajador-afectado-lab-0602` |
| LAB-0604 | Comunicación a los representantes de la decisión final y las condiciones del despido colectivo | `comunicacion-representantes-decision-final-condiciones-lab-0604` |
| LAB-0605 | Comunicación de la empresa a los representantes de la apertura de consultas del despido colectivo | `comunicacion-empresa-representantes-apertura-consultas-lab-0605` |
| LAB-0606 | Comunicación a la autoridad laboral del acuerdo alcanzado en las consultas del despido colectivo | `comunicacion-autoridad-laboral-acuerdo-alcanzado-lab-0606` |
| LAB-0608 | Comunicación a la autoridad laboral de la decisión final y las condiciones del despido colectivo | `comunicacion-autoridad-laboral-decision-final-lab-0608` |
| LAB-0614 | Comunicación de la empresa a la autoridad laboral de la apertura de consultas del despido colectivo | `comunicacion-empresa-autoridad-laboral-apertura-lab-0614` |
| LAB-0615 | Comunicación a la autoridad laboral del resultado de las consultas del despido colectivo | `comunicacion-autoridad-laboral-resultado-consultas-lab-0615` |
