# API de pasajeros, compensaciones y pagos de VuelaData

[![Python](https://img.shields.io/badge/Python-3.12+-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.143+-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.1+-red.svg?logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![uv](https://img.shields.io/badge/Package_Manager-uv-blueviolet.svg)](https://github.com/astral-sh/uv)

Servicio web operacional REST perteneciente a la plataforma de datos de la aerolínea regional **VuelaData**. Este microservicio corresponde a la **Fuente F7**, encargada de la simulación de la pasarela de pagos asíncrona, el registro de incidencias y la gestión de compensaciones económicas a pasajeros. La misma API incluye consultas de perfil, itinerarios, reservas y compensaciones para pasajeros (RF-06). [Documentación técnica y estado de AWS](https://vueladata.github.io/documentacion/docs/).

El mismo repositorio contiene además los procesos en segundo plano de la plataforma, que comparten la imagen Docker de la API: **`worker_rds`** (consume eventos de RabbitMQ y los guarda en PostgreSQL/RDS), **`worker_lake`** (guarda los mensajes crudos en el Data Lake S3 Bronze), **`worker_notificaciones`** (envía los correos a los pasajeros) y el simulador de eventos **`simulate_stream.py`**.

---

## 📋 Historias de Usuario Cubiertas

* **HU-04 – Configurar la Base del Backend Operativo y ORM:** Estructura modular con FastAPI, persistencia con SQLAlchemy y driver `psycopg` contra el esquema `vueladata`. Modelado tipado con Pydantic.
* **HU-05 – Implementar Endpoints CRUD y Documentación:** Operaciones CRUD para causas, reglas de compensación, compensaciones y pagos. Los eventos de pago tienen operaciones de registro y consulta. Documentación autogenerada OpenAPI/Swagger.
* **HU-20 – Containerize Applications with Optimized Dockerfiles:** Imagen Docker optimizada (`python:3.12-slim`). Orquestación con `docker-compose.yml` (centralizada en el repositorio **`vueladata-orchestration`**). Ejecución segura bajo usuario `appuser`.
* **HU-25 – Consumo confiable de mensajes (worker_rds):** Implementación de ACK y NACK para reencolar o descartar mensajes según la tipología del error.

---

## ⚖️ Reglas de Negocio Implementadas

* **RN-02 (Hora local):** Los correos a pasajeros muestran la salida y llegada en hora local.
* **RN-03 (Causas Imputables):** Clasificación de causas entre responsabilidad directa de la aerolínea y causas no imputables (clima, control aéreo).
* **RN-04 (Condiciones Climáticas Adversas):** Evaluación de observaciones meteorológicas (viento, visibilidad, tormentas).
* **RN-05 (Escala de Compensaciones):** Escalas basadas en tiempos de demora imputables y alertas de cancelación.
* **RN-06 (Reubicación):** Asignación automática o manual de vuelos alternativos ante cancelaciones.
* **RN-07 (Conexiones en riesgo):** Evaluación de tiempos mínimos de conexión en el aeropuerto.
* **RN-09 (Pago Único e Idempotencia):** Reglas para prevenir cobros y eventos duplicados a través de `clave_idempotencia` y control por `id_externo_evento`.

---

## 🚀 Puesta en Marcha Rápida (con Docker Compose)

El entorno local completo (base de datos, RabbitMQ, servidor web y orquestación) se levanta utilizando el archivo `docker-compose.yml` provisto en el repositorio **`vueladata-orchestration`**. 

Clona API y Stream en carpetas vecinas de Orchestration, prepara el `.env` de Orchestration según su README y ejecuta desde ese repositorio.

```bash
docker compose up -d --build
```

### Servicios expuestos:

| Servicio             | Servicio de Compose           | Puerto Local | Descripción                      |
| -------------------- | -------------------- | :----------: | --------------------------------- |
| **API REST** | `vueladata-api` | `8000` | Servidor FastAPI con Uvicorn |
| **PostgreSQL** | `postgres` | `POSTGRES_PORT` (por defecto `5432`) | Motor relacional |

* **Documentación interactiva (Swagger UI):** [http://localhost:8000/docs](http://localhost:8000/docs)
* **Verificación de conexión a BD:** [http://localhost:8000/health/db](http://localhost:8000/health/db)

Para detener los servicios, utiliza `docker compose down`.

---

## 💻 Ejecución Local en Desarrollo (sin Docker)

### 1. Requisitos previos
* Python 3.12+ y `uv` (o `pip`).
* Base de datos PostgreSQL activa con el esquema `vueladata` (gestionada desde `vueladata-orchestration`).
* RabbitMQ activo (gestionado desde `vueladata-orchestration`).

### 2. Instalación de dependencias
```bash
uv sync
```

### 3. Configuración de Variables de Entorno
Crea tu archivo `.env` utilizando `.env.example`. Las configuraciones de conexión a RabbitMQ y PostgreSQL deben apuntar a `localhost` si los puertos están expuestos en tu máquina.

**Configuración de Colas (Workers vs Simulador):**
En Compose y AWS, los workers usan `q.rds_writer` y `q.lake_writer`. En ejecución directa, configura `QUEUE_RDS` y `QUEUE_LAKE` con los nombres exactos de las colas del broker. El script `simulate_stream.py` publica en `q_rds_writer` y `q_lake_writer` para su demostración local. El productor F4 tiene su propia `QUEUE_NAME`.

### 4. Iniciar el servidor
```bash
uv run fastapi dev app/main.py
```

---

## 🧪 Pruebas Automatizadas

Para ejecutar la suite de pruebas unitarias y de integración (asegúrate de que PostgreSQL con el esquema `vueladata` esté activo para las pruebas CRUD):

```bash
uv run pytest -v
```

Cobertura de pruebas:

* ✅ Contratos de documentación OpenAPI autogenerada expuestos.
* ✅ Ciclo de vida CRUD completo (Crear, Consultar, Actualizar y Eliminar).
* ✅ Respuestas de error esperadas (`404 Not Found` en identificadores inexistentes).
* ✅ Rechazo automático de tipos de datos incorrectos (`422 Unprocessable Entity`).
* ✅ Rechazo de registros duplicados por restricciones de unicidad (`400 Bad Request`).
* ✅ Validación estricta de esquemas antes de tocar la base de datos relacional.

---

## 📌 Endpoints Principales

| Recurso                  |  Método  | Endpoint                        | Descripción                             |       Códigos HTTP       |
| ------------------------ | :--------: | ------------------------------- | ---------------------------------------- | :-----------------------: |
| **Health**         |  `GET`  | `/health`                     | Estado del contenedor de la API          |          `200`          |
| **Health**         |  `GET`  | `/health/db`                  | Conectividad contra PostgreSQL           |     `200`, `503`     |
| **Pasajeros**      |  `GET`  | `/pasajeros/{id}`             | Perfil del pasajero (RF-06)  | `200`, `401`, `403`, `404` |
| **Pasajeros**      |  `GET`  | `/pasajeros/{id}/itinerarios` | Reservas, vuelos, conexiones y reubicaciones | `200`, `401`, `403`, `404` |
| **Pasajeros**      |  `GET`  | `/pasajeros/{id}/reservas`    | Alias de `/itinerarios`                  | `200`, `401`, `403`, `404` |
| **Pasajeros**      |  `GET`  | `/pasajeros/{id}/compensaciones` | Compensaciones, pagos y notificaciones propias | `200`, `401`, `403`, `404` |
| **Pasajeros**      |  `GET`  | `/reservas/{codigo}/estado`   | Estado consolidado de una reserva propia | `200`, `401`, `403`, `404` |
| **Causas**         |  `GET`  | `/causas/`                    | Listar catálogo de causas operacionales |          `200`          |
| **Causas**         |  `POST`  | `/causas/`                    | Registrar nueva causa (RN-03)            | `201`, `400`, `422` |
| **Causas**         |  `GET`  | `/causas/{id}`                | Consultar causa por identificador        |     `200`, `404`     |
| **Causas**         | `PATCH` | `/causas/{id}`                | Actualización parcial de causa          | `200`, `404`, `400` |
| **Causas**         | `DELETE` | `/causas/{id}`                | Eliminar causa                           |     `204`, `404`     |
| **Reglas**         |  `GET`  | `/reglas-compensacion/`       | Listar reglas y porcentajes (RN-05)      |          `200`          |
| **Reglas**         |  `POST`  | `/reglas-compensacion/`       | Crear nueva regla de compensación       |     `201`, `422`     |
| **Compensaciones** |  `GET`  | `/compensaciones/`            | Consultar compensaciones económicas     |          `200`          |
| **Compensaciones** |  `POST`  | `/compensaciones/`            | Generar compensación para un segmento   | `201`, `400`, `422` |
| **Pagos**          |  `GET`  | `/pagos/`                     | Listar solicitudes de desembolso F7      |          `200`          |
| **Pagos**          |  `POST`  | `/pagos/`                     | Iniciar pago con clave de idempotencia   | `201`, `400`, `404` |
| **Pagos**          |  `GET`  | `/pagos/idempotencia/{clave}` | Consultar pago por clave idempotente     |     `200`, `404`     |
| **Eventos Pago**   |  `POST`  | `/eventos-pago/`              | Webhook asíncrono de confirmación F7   | `201`, `400`, `404` |

---

En las consultas de pasajeros, `X-Pasajero-Id` declara la identidad que se compara con el recurso (RN-11). La API responde `401` si falta la cabecera y `403` si la identidad declarada no corresponde. El prototipo requiere una capa de autenticación que verifique esa identidad antes de usar datos reales.

## Ingesta de eventos externos

`worker_rds` reconoce `event_type=opensky_adsb` y `event_type=clima`, consulta los catálogos por ICAO24 e IATA y persiste los eventos resueltos. Los eventos externos que carecen de catálogo se publican en `q.rds_unresolved` antes del ACK. `worker_lake` guarda NDJSON de F2 y F3 en `bronze/events/opensky/` y `bronze/events/clima/`. Habilita `LOCAL_LAKE_FALLBACK=true` solo para una prueba local que necesite escritura a disco. [Contrato de Lambdas y replay](https://github.com/vueladata/vueladata-orchestration/tree/main/infrastructure/aws/lambdas).

## 📧 Notificaciones por Correo a Pasajeros (RabbitMQ + Gmail)

Cuando sucede una interrupción de vuelo, `worker_rds` procesa el evento y publica en el exchange topic `vueladata.notificaciones`, con destino a `q.notificaciones_email`. Posteriormente, `worker_notificaciones` envía correos a los afectados utilizando Gmail SMTP.

| Routing key | Cuándo lo publica `worker_rds` | `notificacion.tipo` |
| --- | --- | --- |
| `vuelo.cancelado` | Llega un evento `CANCEL` | `INTERRUPCION` |
| `vuelo.retrasado` | Evento `OUT` con retraso ≥ 120 min | `INTERRUPCION` |
| `conexion.en_riesgo` | Retraso que vulnera el tiempo de conexión | `CONEXION_RIESGO` |
| `itinerario.cambiado` | Reubicación tras cancelación | `REUBICACION` |

### Configuración de SMTP (Gmail)
1. Habilita la verificación en dos pasos en Gmail.
2. Crea una contraseña de aplicación.
3. Actualiza tu `.env` con `SMTP_USUARIO`, `SMTP_CLAVE` y `EMAIL_DESTINO_PRUEBAS`.

**Importante sobre las Pruebas:** Mantén `EMAIL_DESTINO_PRUEBAS` configurado con el buzón de tu equipo para evitar bloqueos por envíos a direcciones generadas de forma ficticia (seed data).

### Ejecución de los procesos auxiliares:
```bash
uv run python -m worker_rds.main                
uv run python -m worker_lake.main               
uv run python -m worker_notificaciones.main     
uv run python simulate_stream.py                
```
