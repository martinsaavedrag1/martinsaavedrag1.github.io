---
layout: default
title: Casino Heist — Forensics & PyInstaller Analysis
---

# Casino Heist (Task 4) — Análisis Forense de PCAP y Binario PyInstaller

## Contexto y objetivo
Análisis forense de `stolen_jackpot.pcapng` y del binario `stealer` en la sala *Overflow The Jackpot* de TryHackMe para reconstruir la exfiltración hacia `172.20.0.3:4444` y los parámetros de cifrado.

## Análisis técnico
- Mediante `tshark` se revisaron estadísticas de protocolos y conversaciones TCP, ubicando la transferencia HTTP de ~20 MB y las sesiones hacia `172.20.0.3:4444` asociadas a `flag.jackpot`.
- De los objetos HTTP extraídos se aisló `stealer` (ELF x86-64 empaquetado con PyInstaller), se extrajo su sección `pydata` y se inspeccionó el *bytecode* descomprimido/desensamblado para identificar `AES.MODE_CBC`, `KEY`, `IV`, `HOST` y `PORT`.

## Hallazgo y remediación
- **Causa raíz:** Exfiltración de archivos (`*.jackpot`) por un binario empaquetado que contenía parámetros criptográficos fijos en su *bytecode*.
- **Defensa:** Monitorear tráfico saliente anómalo hacia puertos no estándar (`4444`), proteger archivos sensibles con permisos estrictos y evitar claves/IVs estáticos en código.
