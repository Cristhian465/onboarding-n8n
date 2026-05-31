# ESPECIFICACIÓN TÉCNICA Y DE ARQUITECTURA: Orquestador de Onboarding Empresarial

## 1. Visión General del Sistema
Sistema de orquestación de infraestructura alojado en un entorno *self-hosted* (VPS Debian). Actúa como middleware transaccional entre una interfaz de usuario cliente y múltiples servicios de TI, garantizando tolerancia a fallos, ejecución paralela, pausas de aprobación manual y retorno de estados al cliente en tiempo real.

## 2. Stack Tecnológico y Entorno
* **Frontend:** React con TypeScript.
* **Orquestador Backend:** n8n (configurado con Docker).
* **Base de Datos Principal:** PostgreSQL (esquema relacional: `employees`, `onboarding_jobs`, `provisioning_tasks`).
* **Comunicación Bidireccional:** Webhooks (REST POST) para entrada y WebSockets / Server-Sent Events para el *UI Push* en tiempo real.
* **Integraciones de Terceros:** Mailcow (SMTP/API), Mattermost (API), GitLab (API), Nextcloud (WebDAV), **Plane.so (API)**, Telegram Bot API.

## 3. Especificación de Flujos de Trabajo (Workflows)

### WF1: Entrada y Validación
* **Trigger:** Nodo Webhook (POST `/onboarding`) recibiendo un payload JSON con autenticación Bearer Token desde la aplicación React.
* **Lógica Interna:**
    * Nodo Code (JS) ejecuta la validación del esquema, sanitización y generación de UUIDs.
    * **Bifurcación (Nodo IF):**
        * **Fallo:** Retorna HTTP 400 Bad Request. Dispara *UI Error Alert* al frontend.
        * **Éxito:** Registra al nuevo usuario en la tabla `employees` e inicializa el ticket en `onboarding_jobs`. Retorna HTTP 200 OK. El frontend bloquea el formulario e inicializa la vista de carga reactiva.

### WF2: Aprovisionamiento Paralelo (Fan-Out)
* **Comportamiento:** Ejecución simultánea de 5 tracks asíncronos. Cada track inserta/actualiza su registro en la tabla `provisioning_tasks` y emite un evento WebSocket hacia React tras su resolución.
* **Track A (Correo / Mailcow):** Petición REST → Validación IF → Éxito: UI Push (Check verde) + DB Update | Error: UI Push (Alerta roja + Retry).
* **Track B (Chat / Mattermost):** Petición REST → Validación IF → Éxito: UI Push (Check verde) + DB Update | Error: UI Push (Alerta roja + Retry).
* **Track C (Repos / GitLab):** Condicional (Solo si departamento == Ingeniería) → API GitLab → Validación IF → Éxito: UI Push (Check verde) + DB Update | Error: UI Push (Alerta roja + Retry).
* **Track D (Docs / Nextcloud):** Petición WebDAV → Validación IF → Éxito: UI Push (Check verde) + DB Update | Error: UI Push (Alerta roja + Retry).
* **Track E (Tareas / Plane.so):** Petición REST a la API de Plane.so para crear el Epic/Tablero de onboarding e inyectar el checklist del empleado → Validación IF → Éxito: UI Push (Check verde) + DB Update | Error: UI Push (Alerta roja + Retry).

### WF3: Consolidación y Panel de Control TI (Join & Human-in-the-Loop)
* **Consolidación (Merge):** Nodo Merge configurado en modo "Wait" para unir los outputs exitosos de los 5 tracks del WF2.
* **Gatekeeper Humano (Pausa Manual):** Nodo `Wait for Webhook` que detiene el flujo. Espera a que un administrador de TI valide la correcta creación de los accesos y envíe la señal de aprobación mediante un POST manual.
* **Acciones de Cierre (Post-aprobación):**
    * Nodo SMTP (Mailcow) envía el correo de bienvenida oficial con credenciales.
    * Nodo Mattermost publica un mensaje interactivo de presentación en el canal de la empresa.
* **UI Push Final:** Emisión de evento WebSocket (`COMPLETED`) para que React despliegue la vista de éxito total (todas las tareas finalizadas).
* **Auditoría:** Actualización de `onboarding_jobs` a completado.

### WF4: Monitoreo de SLAs y Alertas
* **Trigger:** Nodo Schedule (Cron `*/15 * * * *` - cada 15 minutos).
* **Consulta:** Lee de la tabla `onboarding_jobs` aquellos registros donde `sla_deadline < NOW() AND status != 'COMPLETED'`.
* **Escalamiento por Urgencia (Switch):**
    * **Nivel 1 (Warning):** Alerta vía Email Manager.
    * **Nivel 2 (High):** Alerta SMTP al equipo de TI.
    * **Nivel 3 (Critical):** Mensaje a Telegram Bot + Push de alerta visual al UI Dashboard en React.