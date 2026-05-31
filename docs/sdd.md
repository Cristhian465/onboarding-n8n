# DOCUMENTO DE DISEÑO DE SOFTWARE (SDD): Sistema de Onboarding Automatizado

## 1. Arquitectura de Alto Nivel
El sistema se rige bajo una Arquitectura Orientada a Eventos (EDA) y un patrón de Microservicios Orquestados, donde la interfaz de usuario se desacopla enteramente de los procesos de aprovisionamiento en el backend mediante un bus central gestionado por n8n.

### Componentes del Ecosistema
1. **Capa de Presentación:** Aplicación web SPA estructurada en React con TypeScript. Gestiona estados reactivos locales y mantiene comunicación full-duplex vía WebSockets para la actualización asíncrona de los bloques de aprovisionamiento.
2. **Capa de Enrutamiento y Seguridad:** Servidor Nginx configurado como proxy inverso. Implementa terminación TLS 1.3 (Let's Encrypt), gestiona las directivas de conexión persistente para WebSockets (Upgrade de HTTP) y restringe accesos externos aislando la API de n8n.
3. **Capa de Orquestación (Backend):** Instancia de n8n autoalojada en Docker. Implementa temporizadores lógicos, interceptores de webhooks y nodos lógicos avanzados en JavaScript para procesar las transformaciones de datos entre plataformas heterogéneas.
4. **Capa de Persistencia:** Base de datos relacional PostgreSQL. Almacena las entidades del negocio, el control transaccional de los subprocesos de TI y los logs históricos de auditoría de seguridad.

---

## 2. Modelo de Datos (PostgreSQL)

El esquema de base de datos asegura la integridad referencial y permite una granularidad total al rastrear cada servicio aprovisionado por separado de forma relacional.

### 2.1. Tabla: `departments`
Almacena las divisiones u organizaciones internas de la empresa.
* `code` (VARCHAR(10) - PRIMARY KEY): Código identificador único del área (ej: 'ENG', 'HR', 'MKT').
* `name` (VARCHAR(100)): Nombre descriptivo del departamento.
* `created_at` (TIMESTAMPTZ): Marca de tiempo de inserción.

### 2.2. Tabla: `employees`
Almacena la información de identidad e información contractual de los nuevos trabajadores.
* `id` (UUID - PRIMARY KEY): Identificador único del empleado.
* `first_name` (VARCHAR(50)): Nombres del colaborador.
* `last_name` (VARCHAR(50)): Apellidos del colaborador.
* `personal_email` (VARCHAR(150) - UNIQUE KEY): Correo personal utilizado para las comunicaciones previas al aprovisionamiento corporativo.
* `phone` (VARCHAR(30)): Teléfono de contacto.
* `department_code` (VARCHAR(10) - FOREIGN KEY REFERENCES `departments(code)`): Relación con el área de trabajo asignada.
* `job_title` (VARCHAR(100)): Puesto o cargo a ejercer.
* `supervisor_email` (VARCHAR(150)): Email del jefe directo (utilizado para el escalamiento de alertas).
* `start_date` (DATE): Fecha formal de ingreso a la compañía.
* `locale` (VARCHAR(5)): Configuración regional de idioma (ej: 'es-PE', 'en-US').
* `created_at` (TIMESTAMPTZ): Registro de creación del empleado.
* `updated_at` (TIMESTAMPTZ): Registro de última modificación.

### 2.3. Tabla: `onboarding_jobs`
Controla el ciclo de vida del proceso de incorporación global de un empleado específico.
* `id` (UUID - PRIMARY KEY): Identificador único de la solicitud de onboarding.
* `employee_id` (UUID - FOREIGN KEY REFERENCES `employees(id)`): Relación directa de asignación de identidad.
* `corporate_email` (VARCHAR(150) - UNIQUE KEY): Dirección electrónica final generada por el sistema.
* `email_local_part` (VARCHAR(100)): Nombre de usuario aislado antes del dominio corporativo.
* `password_hash` (VARCHAR(255)): Hash seguro de la contraseña temporal generada.
* `password_generated` (BOOLEAN): Flag indicador si la contraseña inicial fue creada de forma exitosa.
* `status` (ENUM `job_status` - INDEX): Estado del job global (`VALIDATED`, `PROVISIONING`, `HUMAN_GAP`, `COMPLETED`, `FAILED`).
* `validated_at` (TIMESTAMPTZ): Instante en que pasó la validación del esquema lógico.
* `provisioning_started_at` (TIMESTAMPTZ): Inicio de la ejecución de las tareas en paralelo del WF2.
* `completed_at` (TIMESTAMPTZ): Culminación exitosa del proceso post-aprobación del WF3.
* `sla_deadline` (TIMESTAMPTZ - INDEX): Fecha límite estricta para resolver las tareas del onboarding antes del escalamiento.
* `send_welcome_email` (BOOLEAN): Control de envío de notificación masiva al email personal.
* `error_message` (TEXT): Almacenamiento de trazas de error globales si el job colapsa de forma crítica.
* `created_at` (TIMESTAMPTZ)
* `updated_at` (TIMESTAMPTZ)

### 2.4. Tabla: `provisioning_tasks`
Rastrea de manera aislada el estado técnico de cada plataforma externa asociada a un proceso de onboarding específico.
* `id` (UUID - PRIMARY KEY)
* `job_id` (UUID - FOREIGN KEY REFERENCES `onboarding_jobs(id)`): Relación de dependencia transaccional.
* `service` (ENUM `service_name`): Nombre exacto del servicio externo (`mailcow`, `mattermost`, `gitlab`, `nextcloud`, `plane`).
* `status` (ENUM `task_status` - INDEX): Estado de la integración de este servicio en específico (`PENDING`, `RUNNING`, `SUCCESS`, `FAILED`).
* `request_payload` (JSONB): Objeto estructurado enviado originalmente a la API de terceros (para auditoría y debugging).
* `result_details` (JSONB): Respuesta detallada en formato nativo JSON devuelta por la API del servicio externo.
* `error_message` (TEXT): Descripción del fallo de red o lógica arrojada por el endpoint integrado.
* `started_at` (TIMESTAMPTZ): Timestamp de inicialización del subproceso.
* `completed_at` (TIMESTAMPTZ): Timestamp de cierre de la tarea de aprovisionamiento.
* `deadline` (TIMESTAMPTZ - INDEX): Límite temporal específico del servicio para control de alertas internas.
* **Restricción de Integridad:** `UNIQUE (job_id, service)` - Impide la duplicidad de subprocesos idénticos para una misma orden de onboarding.

---

## 3. Detalle de Flujos de Datos e Interfaces de Red

### 3.1. WF1: Entrada, Validación y Concurrencia Síncrona/Asíncrona
1. El cliente web (React) envía un HTTP POST estructurado hacia el endpoint `/onboarding` protegido bajo cifrado SSL manejado por Nginx.
2. n8n procesa la entrada de manera síncrona evaluando restricciones obligatorias (formato del email, existencia de campos obligatorios, sanitización de cadenas contra inyección).
3. Si el payload falla, n8n interrumpe el canal inmediatamente enviando una respuesta HTTP 400 Bad Request junto con un arreglo de campos marcados. El frontend captura la respuesta y levanta alertas visuales (*toast alerts*) dinámicas.
4. Si el payload es correcto, el flujo realiza un split asíncrono:
    * **Respuesta Síncrona:** Devuelve un HTTP 200 OK de manera inmediata para liberar el hilo del cliente en la web, congelando la pantalla mediante un spinner y montando los bloques visuales de los subprocesos.
    * **Proceso Asíncrono:** Inserta los datos en `employees` y `onboarding_jobs` configurando el estado a `PROVISIONING` e inicia automáticamente las llamadas paralelas correspondientes al WF2.

### 3.2. WF2: Aprovisionamiento en Paralelo y Retorno de Estados (Fan-Out)
El orquestador abre cinco ejecuciones en paralelo. Cada una de ellas realiza de manera aislada las siguientes operaciones:
* **Mailcow:** Emite un POST a `/api/v1/add/mailbox` pasando variables generadas (`email_local_part`, `password_hash`). Valida el código HTTP 200. Actualiza la tabla `provisioning_tasks` para el servicio `mailcow` a `SUCCESS` y envía un mensaje WebSocket al canal del cliente para cambiar el spinner de correo a un check verde.
* **Mattermost:** Consume el endpoint de aprovisionamiento de usuarios, mapea el ID interno generado, inyecta al empleado a los canales definidos por su área (ej: `#devops` si pertenece a Ingeniería) y notifica el éxito vía base de datos y WebSocket.
* **GitLab:** Evalúa la columna `department_code`. Si no pertenece a Ingeniería, salta directamente al cierre de la tarea sin procesar llamadas. Si pertenece a áreas técnicas, consume el endpoint `/projects/:id/members` asignando los privilegios de desarrollador correspondientes.
* **Nextcloud:** Envía comandos nativos WebDAV (`MKCOL`) para estructurar la raíz del directorio remoto de almacenamiento asignado al empleado.
* **Plane.so:** Realiza peticiones REST a la API de Plane para aprovisionar un espacio de trabajo limpio, un tablero Kanban parametrizado según el cargo y asocia el checklist de actividades de inducción inicial que el empleado deberá resolver.

### 3.3. WF3: Consolidación, Puerta Humana (Human-in-the-Loop) y Notificación Final
1. Un nodo Merge recibe las entradas de los 5 caminos. Está configurado para detener el avance hasta que todas las dependencias del WF2 se hayan cerrado con éxito (`status = SUCCESS`).
2. Una vez unificado, el flujo cambia el estado del job global a `HUMAN_GAP` y se pausa al entrar a un nodo `Wait for Webhook`. Esto mantiene la persistencia del estado en el orquestador de forma segura.
3. El administrador de TI accede a su panel React para revisar los resultados de las tareas técnicas persistidas en `provisioning_tasks`. Al presionar el botón de autorización, el cliente web dispara un webhook que reanuda el camino del nodo de espera en n8n.
4. Posterior a la aprobación manual:
    * Se compilan los materiales institucionales y accesos cifrados en formato binario mediante un script JS en n8n.
    * Se utiliza el nodo SMTP para enviar un mensaje formal al correo personal del nuevo empleado.
    * Se publica de manera simultánea un aviso enriquecido en los canales de mensajería de Mattermost.
5. El sistema actualiza `onboarding_jobs` a `COMPLETED` y emite la señal WebSocket definitiva para que el frontend despliegue la animación de fin de proceso con éxito.

### 3.4. WF4: Monitoreo de SLAs y Escalamiento Progresivo de Alertas
Un nodo Schedule se dispara cada 15 minutos en segundo plano consumiendo pocos recursos de la VPS. 
Efectúa una consulta a PostgreSQL buscando registros que infrinjan las fechas límites:

```sql
SELECT oj.*, e.supervisor_email 
FROM onboarding_jobs oj
JOIN employees e ON oj.employee_id = e.id
WHERE oj.sla_deadline < NOW() AND oj.status != 'COMPLETED';
```

El resultado se canaliza por un nodo Switch parametrizado por la diferencia de tiempo actual frente a `sla_deadline`:

* **Brecha Inicial (Nivel 1):** Dispara notificaciones asíncronas vía Gmail informando la demora al encargado del onboarding.
* **Brecha Intermedia (Nivel 2):** Envía un mensaje estructurado de alerta a los canales de control del equipo de TI en Mattermost.
* **Brecha Crítica (Nivel 3):** Invoca la API de un bot de Telegram enviando un mensaje enriquecido con botones interactivos directamente al teléfono móvil del supervisor del puesto (`supervisor_email`), forzando una respuesta rápida y enviando en paralelo un evento WebSocket que activa el banner de emergencia sonora en el dashboard general de TI.