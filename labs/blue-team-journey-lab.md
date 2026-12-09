---
layout: default
title: Laboratorio Blue Team - Recorrido en Sistemas, Redes y Deteccion
---

# Laboratorio Blue Team: De Sistemas y Redes a la Deteccion Activa

Este laboratorio sintetiza mi trayectoria practica en administracion de sistemas, soporte operativo, redes y ciberdefensa aplicada, integrando entornos virtualizados en Linux Mint (VirtualBox) con analisis de logs y deteccion de amenazas.

## 1. Base Operativa: Sistemas, Redes y Soporte
- **Administracion y entornos:** Despliegue y mantenimiento de sistemas Windows y GNU/Linux (Linux Mint, Ubuntu y Kali Linux), gestion de usuarios, permisos y respaldo de informacion.
- **Redes y perimetro:** Diagnostico TCP/IP, DNS, segmentacion, filtrado de trafico y comprension del flujo de paquetes antes de escribir o ajustar reglas de deteccion.
- **Criterio de soporte y continuidad:** Priorizacion de incidentes, documentacion de procedimientos y automatizacion de tareas repetitivas para reducir errores operativos.

## 2. Arquitectura del Laboratorio Virtualizado
- **Hipervisor y nodos:** Oracle VirtualBox sobre Linux Mint, con maquinas virtuales dedicadas a telemetria, endpoints Linux y simulacion de trafico/ataques.
- **Recoleccion y correlacion:** Centralizacion de eventos de autenticacion, sistema y red para detectar intentos de fuerza bruta, cambios sospechosos o actividad anomala.
- **Reglas e inspeccion de trafico:** Contraste entre alertas basadas en firmas/patrones de red (enfoque Snort IDS) y correlacion de eventos/indicadores en registros (enfoque SIEM / Splunk y Wazuh).

## 3. Escenarios Practicos y Deteccion
1. **Exposicion web y abuso de servicios internos (enfoque SSRF):** Revisar como una peticion maliciosa puede alcanzar recursos internos y que controles de red y validacion de destinos limitan el impacto.
2. **Analisis de logs y correlacion de incidentes (enfoque CVE-2024-27198 / SIEM):** Rastrear indicadores, cadenas de eventos y actividad post-explotacion en registros centralizados.
3. **Inspeccion de trafico y respuesta en red (enfoque Snort):** Validar reglas de deteccion contra trafico en vivo y verificar que las alertas sean precisas sin ruido excesivo.

## 4. Aprendizajes y Proximos Pasos
- Conectar los fundamentos de redes, sistemas operativos y gestion de servicios con el analisis defensivo en el marco de la Licenciatura en Ciberdefensa (UNDEF).
- Expandir el laboratorio hacia mayor telemetria de host, playbooks de triaje mas claros y documentacion reproducible en GitHub.
