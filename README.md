# Proyecto Final - Luna Fashion Automation (n8n)

Este repositorio contiene el proyecto final del curso **IA Automation - Ecosistema de Automatización IA Autónomo**, desarrollado con **n8n** y herramientas complementarias.

## 📌 Descripción
El proyecto implementa un flujo de automatización para **Luna Fashion**, integrando procesos internos con APIs externas, manejo de datos y generación de reportes.
Incluye:
- Workflows en formato `.json` listos para importar en n8n.
- Documentación en PDF con la explicación del ecosistema.
- Archivos de soporte (logs, capturas de nodos, outputs).
- Video demo mostrando el funcionamiento del flujo.

## 📊 Dashboard de Control
Para monitorear el rendimiento del sistema y la tasa de errores en tiempo real, se ha configurado un panel de control público.
- Enlace al Dashboard operativo: https://airtable.com

## 📂 Contenido del repositorio
- `README.md` -> este archivo.
- `Proyecto Final Curso IA Automation - Ecosistema de Automatización IA Autónomo - Luna Fashion.pdf` -> documentación completa.
- `WorkFlow Proyecto Final.json` -> flujo exportado de n8n.
- `airtable-output.png`, `flujo-n8n.png`, `error-log.png` -> evidencias gráficas.
- `demo-video.mp4` -> demo comprimida del proyecto (17 MB).

## 🗃️ Estructura de Datos (Airtable)
La solución utiliza una base de datos relacional compuesta por tres tablas principales:
- `Ideas de Contenido` -> Almacena la idea semilla, estados del flujo, outputs de la IA y el registro de error log.
- `Base de Conocimiento Luna Fashion` -> Centraliza el contenido de marca, categorías, slogans y tags para el RAG.
- `Dashboard de Control` -> Registra las métricas de rendimiento, fechas, detalles operativos y costos estimados.

## 🚀 Cómo usar
1. Clonar el repositorio:
```bash
git clone https://github.com
```

