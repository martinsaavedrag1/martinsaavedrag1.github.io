---
layout: default
title: Fresh Powder — Detection-as-Code (Sigma & Splunk)
---

# Fresh Powder (Task 5) — Ajuste de Reglas Sigma y Splunk SPL

## Contexto y objetivo
Desafío de *Detection-as-Code* en la sala *Overflow The Jackpot* de TryHackMe, enfocado en corregir y validar reglas Sigma convertidas a Splunk SPL (PRs #1 a #5) a partir del reporte del incidente y las rutinas legítimas del entorno.

## Análisis técnico
- Se contrastaron las reglas iniciales de cada PR contra los indicadores del incidente y las excepciones documentadas en `docs/environment-routines.md` (rangos/cuentas legítimos, `EventID 5145` con `RelativeTargetName` frente a `ShareName`, `EventID 7045` y `ServiceFileName` en *workstations* frente a servidores, y comandos/herramientas de archivo).
- Cada regla se verificó mediante los controles de sintaxis, conversión a SPL, validación contra el entorno y pruebas de evasión antes de aprobar y fusionar.

## Hallazgo y remediación
- **Causa raíz:** Filtros invertidos o demasiado amplios, campos incorrectos en los eventos de Windows y ausencia de exclusiones acotadas para tareas administrativas legítimas.
- **Defensa:** Validar reglas de detección contra telemetría real y rutinas normales del entorno para reducir falsos positivos y falsos negativos sin perder cobertura.
