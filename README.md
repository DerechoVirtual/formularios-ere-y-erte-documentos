# Despido colectivo y ERTE — Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

> Plugin `formularios-ere-y-erte-documentos` · **35 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para los procedimientos colectivos: despido colectivo y ERTE por causas económicas, técnicas, organizativas o de producción y por fuerza mayor, comisión negociadora, periodo de consultas y actas, comunicaciones a la autoridad laboral, Mecanismo RED y demandas contra el despido colectivo.

Esta parte reúne: **Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-ere-y-erte-documentos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-ere-y-erte-documentos
/plugin install formularios-ere-y-erte-documentos@formularios-ere-y-erte-documentos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-ere-y-erte-documentos`.

## Otras partes de esta colección

Los formularios de «Despido colectivo y ERTE» están repartidos en varios plugins. Instala los que necesites:

- [formularios-ere-y-erte](https://github.com/DerechoVirtual/formularios-ere-y-erte): Demandas y solicitudes y Escritos de trámite

## Formularios

Este plugin trae 35 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-ere-y-erte-documentos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
