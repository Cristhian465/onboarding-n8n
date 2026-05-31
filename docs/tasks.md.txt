# PLAN DE ACCIÓN Y TAREAS: Orquestador de Onboarding Empresarial

## Fase 0: Infraestructura y Servidor (Contabo VPS)
- [ ] **INF-01:** Configurar el servidor VPS con Debian. Actualizar paquetes y configurar firewall (UFW) limitando acceso solo a puertos 22 (SSH), 80 y 443.
- [ ] **INF-02:** Instalar y configurar Fail2ban para la prevención de ataques de fuerza bruta en el entorno.
- [ ] **INF-03:** Desplegar Docker y Docker Compose. Construir el archivo `docker-compose.yml` base integrando n8n, Nginx y PostgreSQL en una red interna (`n8n_internal`).
- [ ] **INF-04:** Configurar Nginx como proxy inverso. Generar certificados TLS 1.3 con Let's Encrypt y asegurar las directivas `Upgrade` y `Connection` para soportar WebSockets hacia el frontend.
- [ ] **INF-05:** Cargar variables de entorno críticas en un archivo `.env` seguro (credenciales de DB, tokens de Mailcow, Mattermost, GitLab, Nextcloud, Plane.so y Telegram).

## Fase 1: Base de Datos Principal (PostgreSQL)
- [ ] **DB-01:** Crear la base de datos y construir el esquema relacional base: tabla `departments` y tabla `employees`.
- [ ] **DB-02:** Construir la tabla transaccional `onboarding_jobs` configurando los UUIDs, y los estados Enum (`VALIDATED`, `PROVISIONING`, `HUMAN_GAP`, `COMPLETED`, `FAILED`).
- [ ] **DB-03:** Construir la tabla de auditoría técnica `provisioning_tasks` con la restricción `UNIQUE (job_id, service)` para los 5 servicios integrados.
- [ ] **DB-04:** Generar los índices en las columnas `status` y `sla_deadline` para optimizar las consultas asíncronas del WF4.

## Fase 2: Desarrollo Frontend (React + TypeScript)
- [ ] **FE-01:** Inicializar el proyecto en React con TypeScript. Definir las interfaces estrictas para el payload del `/onboarding` y las respuestas del WebSocket.
- [ ] **FE-02:** Implementar el formulario de registro de Recursos Humanos y conectar la petición HTTP POST hacia el webhook de n8n, manejando la captura de errores 400 (Bad Request).
- [ ] **FE-03:** Desarrollar el servicio de WebSockets con lógica de reconexión para escuchar eventos en tiempo real emitidos desde el orquestador.
- [ ] **FE-04:** Construir el "Dashboard de Aprovisionamiento" que reaccione a los WebSockets, cambiando el estado visual (Spinners, Checks verdes, Alertas rojas) de las 5 plataformas.
- [ ] **FE-05:** Construir el "Panel de Control TI" que consuma el estado `HUMAN_GAP` de PostgreSQL y exponga el botón manual de "Aprobar y Finalizar" para activar la reanudación del WF3.

## Fase 3: Desarrollo de Workflows (n8n Backend)
- [ ] **N8N-01 (WF1):** Crear el nodo Webhook HTTP (POST). Implementar el nodo Code para sanitizar y validar los datos.
- [ ] **N8N-02 (WF1):** Configurar el nodo IF. En caso de error, devolver HTTP 400. En éxito, registrar en las tablas `employees` y `onboarding_jobs`, y devolver HTTP 200 al frontend.
- [ ] **N8N-03 (WF2 - Fan-Out):** Dividir el flujo en 5 ramas asíncronas. Construir peticiones HTTP para Mailcow y Mattermost. 
- [ ] **N8N-04 (WF2 - Fan-Out):** Construir la rama de GitLab (con condicional IF para el `department_code`), Nextcloud (vía WebDAV) y Plane.so (creación de tablero/checklist).
- [ ] **N8N-05 (WF2 - Retorno de estado):** Al final de cada rama, agregar nodos para hacer UPDATE en `provisioning_tasks` y emitir la respuesta WebSocket al frontend.
- [ ] **N8N-06 (WF3 - Join & Pausa):** Configurar el nodo Merge en modo "Wait" para unir las 5 ramas. A continuación, integrar el nodo `Wait for Webhook` para habilitar la pausa de aprobación manual (Human-in-the-Loop).
- [ ] **N8N-07 (WF3 - Cierre):** Tras recibir el webhook de aprobación de TI, configurar el envío del email SMTP final con credenciales y la notificación pública en Mattermost. Actualizar la base de datos a `COMPLETED`.
- [ ] **N8N-08 (WF4 - SLAs):** Crear un flujo cron (`*/15 * * * *`). Configurar el nodo PostgreSQL para ejecutar la consulta de SLAs vencidos.
- [ ] **N8N-09 (WF4 - Alertas):** Implementar el nodo Switch por nivel de urgencia, conectando Nivel 1 a Gmail, Nivel 2 a SMTP local y Nivel 3 a la API de Telegram Bot + WebSocket de alerta visual para React.

## Fase 4: Testing y QA (Control de Calidad)
- [ ] **QA-01:** Pruebas unitarias de validación del formulario React verificando que n8n bloquee inyecciones o campos vacíos.
- [ ] **QA-02:** Simular tiempos de respuesta largos o credenciales inválidas en la API de Plane.so para corroborar el flujo de error y el renderizado del botón de reintento en el frontend.
- [ ] **QA-03:** Realizar el recorrido *Happy Path* completo, autorizar en el panel del Human-in-the-Loop y verificar que se emitan los comunicados de cierre correctamente.
- [ ] **QA-04:** Alterar manualmente una fecha en la columna `sla_deadline` en la base de datos para simular un vencimiento y comprobar la correcta detonación de la alarma en Telegram a través del Cron.