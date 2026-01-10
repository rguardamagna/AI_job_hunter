# 🕵️‍♂️ AI Job Hunter / Cazador de Empleos con IA

Built in 9 days so I never have to scroll job boards again – Gemini scores 500+ jobs/day against my CV and only pings me for >85 % matches.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.0_Flash_&_2.5_Pro-4285F4?style=flat&logo=google)
![n8n](https://img.shields.io/badge/n8n-Ready-brightgreen)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248)
![Telegram](https://img.shields.io/badge/Alerts-Telegram-2CA5E0)

## 🇺🇸 English Instructions

### 🚀 Overview
**AI Job Hunter** is an automated ETL pipeline designed to find, analyze, and filter job opportunities using Artificial Intelligence. It scrapes job boards, processes the descriptions with **Google Gemini**, enriches the data, stores it in **MongoDB**, and sends real-time notifications via **Telegram** for the best matches.

### 🏗 Architecture
*   **Orchestrator**: [n8n](https://n8n.io/) (Self-hosted)
*   **AI Brain**: Google Gemini (via API)
*   **Database**: MongoDB Atlas
*   **Notifications**: Telegram Bot
*   **Sources**: Job boards (e.g., Jooble, LinkedIn via API/Scraping)

### ☁️ Infrastructure
This project demonstrates **DevOps** best practices by self-hosting the entire stack:
*   **Cloud Provider**: Hetzner VPS (Ubuntu Linux).
*   **Containerization**: n8n running in a **Docker** container.
*   **Networking**: Configured with a custom domain and SSL termination.

### ✨ Features
*   **Smart Analysis**: Evaluates job descriptions against your specific profile (CV) to calculate a "Fit Score".
*   **Deduplication**: Checks MongoDB to avoid processing or notifying the same job twice.
*   **Data Enrichment**: Extracts tech stack, seniority, and reasoning from the job description.
*   **Instant Alerts**: Sends a formatted HTML message to Telegram only for jobs with a score > 60/100.
*   **Auto-Cover Letter**: Generates a custom cover letter for high-quality matches (>= 70/100) using **Gemini 2.5 Pro**.

### 🛠 Setup & Installation

#### 1. Prerequisites
*   n8n installed and running.
*   A MongoDB Atlas cluster (Free tier M0 is sufficient).
*   A Google Cloud Project with Gemini API enabled.
*   A Telegram Bot (created via @BotFather).

#### 2. Environment Variables
Create a `.env` file or configure these credentials in your n8n Credentials section:
*   `GOOGLE_GEMINI_API_KEY`
*   `MONGODB_CONNECTION_STRING`
*   `TELEGRAM_BOT_TOKEN`
*   `TELEGRAM_CHAT_ID`

#### 3. Import Workflow
1.  Download the `job_hunter_workflow.json` file from this repository.
2.  Open your n8n dashboard.
3.  Go to **Workflows** > **Import from File**.
4.  Select the JSON file.
5.  Activate the workflow!

---

## 🇪🇸 Instrucciones en Español

### 🚀 Descripción General
**AI Job Hunter** es un pipeline ETL automatizado diseñado para buscar, analizar y filtrar oportunidades laborales utilizando Inteligencia Artificial. Recopila ofertas de empleo, procesa las descripciones con **Google Gemini**, enriquece los datos, los almacena en **MongoDB** y envía notificaciones en tiempo real vía **Telegram** para las mejores coincidencias.

### 🏗 Arquitectura
*   **Orquestador**: [n8n](https://n8n.io/) (Self-hosted)
*   **Cerebro IA**: Google Gemini (vía API)
*   **Base de Datos**: MongoDB Atlas
*   **Notificaciones**: Telegram Bot
*   **Fuentes**: Portales de empleo (ej. Jooble, LinkedIn vía API/Scraping)

### ☁️ Infraestructura
Este proyecto demuestra buenas prácticas de **DevOps** mediante el auto-alojamiento (self-hosting) del stack completo:
*   **Proveedor Cloud**: VPS en Hetzner (Ubuntu Linux).
*   **Contenerización**: n8n ejecutándose en un contenedor **Docker**.
*   **Red**: Configurado con dominio personalizado y terminación SSL.

### ✨ Características
*   **Análisis Inteligente**: Evalúa las descripciones de trabajo contra tu perfil específico (CV) para calcular un "Puntaje de Ajuste" (Fit Score).
*   **Deduplicación**: Verifica en MongoDB para evitar procesar o notificar la misma oferta dos veces.
*   **Enriquecimiento de Datos**: Extrae el stack tecnológico, seniority y razonamiento de la descripción.
*   **Alertas Instantáneas**: Envía un mensaje HTML formateado a Telegram solo para ofertas con un puntaje > 60/100.
*   **Auto-Cover Letter**: Genera una carta de presentación personalizada para ofertas de alta calidad (>= 70/100) usando **Gemini 2.5 Pro**.

### 🛠 Configuración e Instalación

#### 1. Requisitos Previos
*   n8n instalado y funcionando.
*   Un clúster de MongoDB Atlas (El nivel gratuito M0 es suficiente).
*   Un Proyecto de Google Cloud con la API de Gemini habilitada.
*   Un Bot de Telegram (creado vía @BotFather).

#### 2. Variables de Entorno
Crea un archivo `.env` o configura estas credenciales en la sección de Credenciales de n8n:
*   `GOOGLE_GEMINI_API_KEY`
*   `MONGODB_CONNECTION_STRING`
*   `TELEGRAM_BOT_TOKEN`
*   `TELEGRAM_CHAT_ID`

#### 3. Importar el Flujo de Trabajo (Workflow)
1.  Descarga el archivo `job_hunter_workflow.json` de este repositorio.
2.  Abre tu panel de control de n8n.
3.  Ve a **Workflows** > **Import from File**.
4.  Selecciona el archivo JSON.
5.  ¡Activa el flujo!
