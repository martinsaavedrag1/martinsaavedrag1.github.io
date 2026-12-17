---
layout: default
title: Agent P — Entorno y Auditoría de Arquitectura
---

# Agent P (Task 6) — Relevamiento de Entorno y Arquitectura

## Contexto y objetivo
Relevamiento técnico del entorno del escenario *Agent P* (`10.64.162.63`) en la sala *Overflow The Jackpot* de TryHackMe, documentando servicios, usuarios, grupos y permisos observados.

## Análisis técnico
- Se mapearon los servicios y procesos del sistema: aplicación web en el puerto `80` (`www-data`), panel interno en `127.0.0.1:8700` ejecutándose como `vanessa`, y componentes de C2/monitoreo (`evilinc-c2`, `evilinc-heartbeat`, `evilinc-implant`) ejecutándose como `root`.
- Se verificaron permisos de archivos y grupos en `/etc/evilinc` (`panel.conf` para `vanessa:evilinc` con `640`, `pepper` para `root:root` con `600`, y `norm` y `vanessa` miembros del grupo `evilinc`).

## Hallazgo y remediación
- **Causa raíz:** Separación de roles y límites de acceso entre componentes web, panel interno y servicios privilegiados que requiere auditoría cuidadosa de permisos y entradas.
- **Defensa:** Aplicar principio de menor privilegio, aislar servicios internos en `127.0.0.1`, restringir archivos de configuración/secretos (`600`/`640`) y validar estrictamente entradas serializadas.
