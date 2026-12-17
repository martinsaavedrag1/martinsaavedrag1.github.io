---
layout: default
title: Lost Fortune Included — LFI & PHP Wrappers
---

# Lost Fortune Included — Análisis de LFI y Wrappers en PHP

## Contexto y objetivo
Escenario web (`VILLAGE ARCHIVE TERMINAL v2.3`) en la sala *Overflow The Jackpot* de TryHackMe, donde el parámetro `?doc=` controla la entrega de documentos (`.pdf` y `.png`).

## Análisis técnico
- Se observó el comportamiento base frente a archivos válidos (`village_schedule.pdf`, `important.png`), archivos inexistentes (respuesta vacía) y rutas sin extensión permitida (`403`).
- Al inspeccionar el código de `index.php` mediante `php://filter/convert.base64-encode/resource=...`, se identificó cómo se construía la ruta y cómo el chequeo de extensión solo aplicaba cuando no había `://`.

## Hallazgo y remediación
- **Causa raíz:** Falta de normalización y validación estricta de rutas/esquemas antes de invocar `readfile()`, permitiendo que un wrapper como `php://filter` eludiera la comprobación de extensión.
- **Corrección defensiva:** Rechazar esquemas de flujo (`://`), resolver la ruta real con `realpath()` y verificar que permanezca dentro del directorio base autorizado antes de leer el archivo.
