---
layout: default
title: B1t Recovery — XOR & Known-Plaintext Analysis
---

# B1t Recovery (Task 2) — Análisis de Cifrado XOR Repetitivo

## Contexto y objetivo
Desafío de criptografía (Task 2) en la sala *Overflow The Jackpot* de TryHackMe, enfocado en analizar `challenge.py` y `encrypted.bin` para recuperar una clave XOR corta repetitiva.

## Análisis técnico
- A partir de `challenge.py` se identificó el uso de cifrado XOR con una clave de 4 bytes sobre el contenido cifrado en `encrypted.bin`.
- Aplicando un ataque de texto conocido (*known-plaintext*) sobre los primeros bytes esperados del formato de la flag, se recuperó la clave de 4 bytes y se descifró el contenido.

## Hallazgo y remediación
- **Causa raíz:** Reutilización de una clave simétrica corta de 4 bytes mediante operación XOR cíclica, vulnerable a análisis de texto conocido.
- **Defensa:** Emplear primitivas criptográficas autenticadas modernas (como AES-GCM o ChaCha20-Poly1305) con claves de longitud adecuada y *nonces* únicos.
