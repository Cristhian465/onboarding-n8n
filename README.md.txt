# 🚀 Orquestador de Onboarding Empresarial

![Arquitectura: Orientada a Eventos (EDA)](https://img.shields.io/badge/Arquitectura-Event--Driven-blue)
![Orquestador: n8n](https://img.shields.io/badge/Orquestador-n8n-FF6D5A?logo=n8n)
![Frontend: React + TS](https://img.shields.io/badge/Frontend-React_TS-61DAFB?logo=react)
![Base de Datos: PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql)
![Despliegue: Docker Compose](https://img.shields.io/badge/Deploy-Docker_Compose-2496ED?logo=docker)

Sistema de orquestación *self-hosted* diseñado para automatizar y gestionar el ciclo de vida completo de la incorporación de nuevos empleados (Onboarding). Actúa como middleware transaccional entre una interfaz de usuario en React y múltiples servicios de TI, garantizando paralelismo, tolerancia a fallos y retorno de estados en tiempo real.

---

## 🏗 Arquitectura y Flujos de Trabajo (Workflows)

El núcleo del sistema está construido sobre **n8n** y se divide en 4 flujos principales interdependientes:

1. **WF1 - Validación y Entrada:** Recepción asíncrona de datos desde el frontend, sanitización, registro en PostgreSQL y despliegue del loader en la UI.
2. **WF2 - Aprovisionamiento (Fan-Out):** Ejecución paralela de 5 tracks técnicos con actualización de interfaz vía WebSockets:
   * 📧 **Mailcow:** Creación de correo corporativo.
   * 💬 **Mattermost:** Creación de cuenta y asignación a canales.
   * 🦊 **GitLab:** Asignación a repositorios (Solo Ingeniería).
   * ☁️ **Nextcloud:** Creación de carpeta personal vía WebDAV.
   * 📋 **Plane.so:** Creación de tablero y checklist de inducción.
3. **WF3 - Human-in-the-Loop y Cierre:** Consolidación de procesos, pausa transaccional para aprobación manual de TI, envío de credenciales por SMTP y anuncio de bienvenida.
4. **WF4 - Monitoreo de SLAs:** Cronjob en segundo plano para auditoría de tiempos. Escala alertas progresivas (Email → Mattermost → Telegram + UI Dashboard) si las tareas de onboarding vencen su fecha límite.

---

## 📋 Requisitos Previos

Para desplegar este proyecto en producción, necesitarás:

* **Servidor VPS:** Recomendado Debian 12/13 (mínimo 4 vCPU, 8GB RAM).
* **Docker y Docker Compose:** Instalados en el servidor anfitrión.
* **Dominio apuntado al VPS:** Registros A/AAAA configurados para los webhooks y la UI.
* **Credenciales de API:** Tokens de acceso (API Keys) de Mailcow, Mattermost, GitLab, Nextcloud, Plane.so y un bot de Telegram.

---

## ⚙️ Instalación y Despliegue

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/tu-organizacion/onboarding-orquestador.git](https://github.com/tu-organizacion/onboarding-orquestador.git)
   cd onboarding-orquestador
   ```

2. **Configurar las variables de entorno:**
   Copia el archivo de ejemplo y configura tus secretos:
   ```bash
   cp .env.example .env
   nano .env
   ```

3. **Asegurar la red y levantar los contenedores:**
   Levanta la base de datos PostgreSQL, Nginx y el motor n8n mediante Docker Compose:
   ```bash
   docker-compose up -d
   ```

4. **Instalar dependencias del Frontend (React):**
   ```bash
   cd frontend
   npm install
   npm run build
   ```

5. **Configuración de SSL (Nginx + Let's Encrypt):**
   Asegúrate de que el firewall permita tráfico en el puerto 80 y 443, luego genera los certificados:
   ```bash
   certbot --nginx -d tu-dominio.com
   ```

---

## 🔐 Variables de Entorno (`.env`)

El archivo `.env` debe ubicarse en la raíz del proyecto. **No incluyas este archivo en el control de versiones.**

```env
# PostgreSQL Base de Datos
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=secure_password
POSTGRES_DB=onboarding_db

# n8n Configuración
N8N_ENCRYPTION_KEY=your_encryption_key
N8N_HOST=n8n.tu-dominio.com
WEBHOOK_URL=[https://n8n.tu-dominio.com/](https://n8n.tu-dominio.com/)

# Credenciales de Servicios de Terceros
MAILCOW_API_KEY=your_mailcow_key
MATTERMOST_BOT_TOKEN=your_mattermost_token
GITLAB_PAT=your_gitlab_personal_access_token
NEXTCLOUD_APP_PASSWORD=your_nextcloud_password
PLANE_API_KEY=your_plane_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
```

---

## 🗄️ Estructura de la Base de Datos

El sistema utiliza un modelo relacional estricto en PostgreSQL para auditoría y persistencia:
* `departments`: Catálogo de áreas organizacionales.
* `employees`: Identidad y metadata de los trabajadores.
* `onboarding_jobs`: Control del ciclo de vida global de la solicitud y SLAs.
* `provisioning_tasks`: Trazabilidad técnica individual (estado, payload, errores) por cada servicio externo (Mailcow, Plane, etc.).

---

## 🚀 Uso del Sistema

1. **Inicio del Proceso:** El área de Recursos Humanos accede a la interfaz en React, ingresa los datos del nuevo empleado y envía la solicitud.
2. **Monitoreo en Tiempo Real:** La interfaz cambia a un *Dashboard de Aprovisionamiento*, donde los WebSockets actualizan el estado de cada plataforma (Spinners → Checks Verdes).
3. **Aprobación TI (Human-in-the-Loop):** Una vez que todas las plataformas están en verde, el sistema se pausa. El administrador de TI revisa los logs y presiona **"Aprobar y Finalizar"**.
4. **Cierre:** El sistema despacha las credenciales al usuario y lo anuncia en Mattermost de forma automatizada.

---

## 🛡️ Seguridad
* Las contraseñas temporales generadas se cifran mediante algoritmos hash antes de guardarse.
* La API de n8n está protegida y aislada por Nginx.
* Implementación de Fail2ban recomendada en el host anfitrión para evitar ataques de fuerza bruta.