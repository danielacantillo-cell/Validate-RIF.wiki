
---

# Validate RIF
> **Solución Integral de Validación, Extracción y Automatización Fiscal**  

Bienvenido a la central de documentación del ecosistema **RIF Automation**. Este proyecto combina Inteligencia Artificial, Scraping de alta disponibilidad y orquestación de flujos para transformar procesos fiscales manuales en flujos de trabajo autónomos y seguros.

---

## 🗺️ Mapa de Documentación
Haz clic en los enlaces para navegar por las secciones:

| 🏗️ **Arquitectura y Core** | 📊 **Datos y Flujos** | 🛠️ **Manuales y Ops** |
| :--- | :--- | :--- |
| 📘 [[Documentación Técnica  RIF  Validator API]] | 🗄️ [[Documentación Técnica de la Base de Datos]] | 📖 [[Manual de Usuario]] |
| 🛡️ [[Seguridad y Hardening]] | 🔄 [[Automatización: Workflows de n8n]] | 💾 [[Operaciones: Runbook de Backup y Recuperación]] |

---

## 🚀 Pilares del Sistema
Este ecosistema se basa en tres pilares fundamentales para garantizar la eficiencia operativa:

*   ⚡ **Validación Inteligente:** Algoritmos matemáticos (Módulo 11) que filtran errores antes de procesar, ahorrando recursos de servidor.
*   🤖 **Inteligencia Artificial:** Implementación de **Mistral OCR** para la resolución de captchas del SENIAT con una tasa de éxito superior al 95%.
*   🛡️ **Privacidad por Diseño:** Persistencia temporal de datos (24h) y aislamiento de infraestructura mediante Docker.

---

## ⚙️ Stack Tecnológico
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![n8n](https://img.shields.io/badge/n8n-FF6C5C?style=for-the-badge&logo=n8n&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Mistral AI](https://img.shields.io/badge/Mistral%20AI-orange?style=for-the-badge)

---

## 📈 Flujo General de Procesamiento
```mermaid
graph LR
    A[📥 Ingesta Datos] --> B{🔍 Validar RIF}
    B -- Invalido --> C[❌ Reportar Error]
    B -- Valido --> D[🤖 OCR Mistral]
    D --> E[🌐 Scraping SENIAT]
    E --> F[💾 DB Temporal]
    F --> G[📤 Salida n8n]
```

---

## 🆘 Mantenimiento Crítico
Si eres administrador del sistema, recuerda el protocolo semanal:
1.  **Monitoreo:** Opción 3 en el `gestionar_n8n.bat` para revisar saturación de memoria.
2.  **Respaldo:** Opción 5 en el `gestionar_n8n.bat` (Seguir el [[Operaciones: Runbook de Backup y Recuperación]]).
3.  **Seguridad:** Revisar que las API Keys no hayan sido expuestas (Ver [[Seguridad y Hardening]]).

---

