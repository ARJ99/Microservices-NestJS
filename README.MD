# NEST-FRK — Microservicios con NATS

Sistema de microservicios construido con **NestJS**, donde cada servicio es una aplicación independiente que se comunica mediante **NATS** como message broker. Un **API Gateway** expone una API REST pública y enruta las peticiones hacia los microservicios correspondientes.

## 🏗️ Arquitectura

```
                        ┌─────────────────┐
   HTTP/REST  ────────► │  Client Gateway │
   :3000                │      (:3000)    │
                        └────────┬────────┘
                                 │
                            ┌────▼────┐
                            │  NATS   │  ◄── message broker (request/reply)
                            │  :4222  │
                            └────┬────┘
                     ┌───────────┴───────────┐
              ┌──────▼──────┐         ┌──────▼──────┐
              │ Products MS │         │  Orders MS  │
              │   (:3001)   │         │   (:3002)   │
              │   SQLite    │         │ PostgreSQL  │
              └─────────────┘         └─────────────┘
```

| Servicio | Descripción | Puerto | Base de datos |
|---|---|---|---|
| **client-gateway** | API REST pública. Recibe las peticiones HTTP y las enruta a los microservicios vía NATS. | `3000` (configurable) | — |
| **products-ms** | Microservicio de productos (CRUD + validación de productos para órdenes). | `3001` | SQLite (Prisma) |
| **orders-ms** | Microservicio de órdenes (creación con validación de productos, estados, paginación). | `3002` | PostgreSQL 16 (Prisma) |
| **nats-server** | Message broker que conecta todos los servicios. | `4222` / `8222` (monitor) | — |
| **orders-db** | Base de datos PostgreSQL para órdenes. | `5433 → 5432` | — |

### Stack tecnológico

- **NestJS 12** — framework de microservicios
- **NATS** (`@nats-io/transport-node`) — comunicación asíncrona request/reply
- **Prisma 7** — ORM (SQLite con adaptador `better-sqlite3` en products-ms, PostgreSQL con adaptador `pg` en orders-ms)
- **Docker / Docker Compose** — orquestación local
- **class-validator / class-transformer** — validación de DTOs
- **Joi** — validación de variables de entorno
- **Jest 30** — pruebas unitarias y e2e
- **oxlint + Prettier** — linting y formateo
- **Yarn** — gestión de dependencias

## 🚀 Primeros pasos

### Requisitos previos

- [Docker](https://www.docker.com/) y Docker Compose
- Node.js 20+ y Yarn (solo si quieres ejecutar los servicios fuera de Docker)

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd "NEST-FRK/Microservicios - NATS"
```

### 2. Configurar variables de entorno

Crear un archivo `.env` en la raíz basado en el template:

```bash
cp .env.template .env
```

```env
CLIENT_GATEWAY_PORT=3000
```

> `CLIENT_GATEWAY_PORT` define el puerto host desde el que accedes al gateway. Los demás puertos están fijados en el `docker-compose.yaml`.

### 3. Levantar todo el sistema

```bash
docker compose up --build
```

Esto construye e inicia: NATS, los tres servicios (en modo `--watch` con hot-reload gracias a los volúmenes montados sobre `src/`) y la base de datos de órdenes.

Al levantarse, cada microservicio ejecuta sus migraciones de Prisma automáticamente (`prisma migrate dev`).

### 4. Verificar que todo funciona

- Envía la petición **Products — Listar productos** (ver guía de Postman abajo). Si responde `200`, el gateway, NATS y products-ms están conectados.
- Monitor web de NATS: <http://localhost:8222>

## 📡 API REST (Client Gateway)

### Resumen de endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/products` | Crear producto |
| `GET` | `/products` | Listar con paginación |
| `GET` | `/products/:id` | Obtener producto por ID |
| `PATCH` | `/products/:id` | Actualizar (parcial) |
| `DELETE` | `/products/:id` | Eliminar (soft delete) |
| `POST` | `/orders` | Crear orden |
| `GET` | `/orders` | Listar con paginación y estado |
| `GET` | `/orders/id/:id` | Obtener orden por UUID |
| `GET` | `/orders/:status` | Listar por estado |
| `PATCH` | `/orders/:id` | Cambiar estado |

## 🧪 Probando la API con Postman

> Todos los ejemplos usan `{{base_url}}`. Créalo en Postman como variable de entorno con el valor `http://localhost:3000` (o el puerto de tu `CLIENT_GATEWAY_PORT`). En cada petición con body, selecciona **Body → raw → JSON**.

### Products

#### 1. Crear producto

- **Método:** `POST`
- **URL:** `{{base_url}}/products`
- **Body:**

```json
{
  "name": "Laptop",
  "price": 1200
}
```

- **Respuesta — `201 Created`:**

```json
{
  "id": 1,
  "name": "Laptop",
  "price": 1200,
  "available": true,
  "createdAt": "2026-11-29T12:00:00.000Z",
  "updatedAt": "2026-11-29T12:00:00.000Z"
}
```

#### 2. Listar productos (paginado)

- **Método:** `GET`
- **URL:** `{{base_url}}/products?page=1&limit=10`
- **Params (Query):** `page = 1`, `limit = 10`
- **Body:** no requiere
- **Respuesta — `200 OK`:**

```json
{
  "data": [
    {
      "id": 1,
      "name": "Laptop",
      "price": 1200,
      "available": true,
      "createdAt": "2026-11-29T12:00:00.000Z",
      "updatedAt": "2026-11-29T12:00:00.000Z"
    }
  ],
  "meta": {
    "totalpage": 1,
    "page": 1,
    "lastPage": 1
  }
}
```

#### 3. Obtener producto por ID

- **Método:** `GET`
- **URL:** `{{base_url}}/products/1`
- **Body:** no requiere
- **Respuesta — `200 OK`:**

```json
{
  "id": 1,
  "name": "Laptop",
  "price": 1200,
  "available": true,
  "createdAt": "2026-11-29T12:00:00.000Z",
  "updatedAt": "2026-11-29T12:00:00.000Z"
}
```

- **Respuesta si no existe — `400 Bad Request`:**

```json
{
  "status": 400,
  "message": "The product with the id : 99 was not found"
}
```

#### 4. Actualizar producto (parcial)

- **Método:** `PATCH`
- **URL:** `{{base_url}}/products/1`
- **Body** (solo los campos a cambiar):

```json
{
  "price": 999.99
}
```

- **Respuesta — `200 OK`:** el producto actualizado (misma estructura que el punto 3, con `price: 999.99`).

#### 5. Eliminar producto (soft delete)

- **Método:** `DELETE`
- **URL:** `{{base_url}}/products/1`
- **Body:** no requiere
- **Respuesta — `200 OK`:**

```json
{
  "message": "The product has been deleted."
}
```

> No borra el registro: marca `available = false`. Después de esto, `GET /products/1` devuelve `400` y el producto desaparece del listado.

### Orders

#### 6. Crear orden

- **Método:** `POST`
- **URL:** `{{base_url}}/orders`
- **Body:**

```json
{
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ]
}
```

- **Respuesta — `201 Created`** (valida los productos contra products-ms y calcula totales):

```json
{
  "id": "9a1b2c3d-4e5f-6789-abcd-ef0123456789",
  "totalAmount": 2449.98,
  "totalItem": 3,
  "status": "PENDING",
  "paid": false,
  "paidAt": null,
  "createdAt": "2026-11-29T12:05:00.000Z",
  "updatedAt": "2026-11-29T12:05:00.000Z",
  "OrderItem": [
    { "price": 1200, "productId": 1, "quantity": 2, "name": "Laptop" },
    { "price": 49.99, "productId": 2, "quantity": 1, "name": "Mouse" }
  ]
}
```

- **Respuesta si algún `productId` no existe — `400 Bad Request`:**

```json
{
  "status": 400,
  "message": "Some products were not found."
}
```

#### 7. Listar órdenes (paginado + filtro opcional)

- **Método:** `GET`
- **URL:** `{{base_url}}/orders?page=1&limit=10`
- **Params (Query):** `page = 1`, `limit = 10`, opcionalmente `status = PENDING | DELIVERED | CANCELLED`
- **Body:** no requiere
- **Respuesta — `200 OK`:**

```json
{
  "data": [
    {
      "id": "9a1b2c3d-4e5f-6789-abcd-ef0123456789",
      "totalAmount": 2449.98,
      "totalItem": 3,
      "status": "PENDING",
      "paid": false,
      "paidAt": null,
      "createdAt": "2026-11-29T12:05:00.000Z",
      "updatedAt": "2026-11-29T12:05:00.000Z"
    }
  ],
  "meta": {
    "total": 1,
    "page": 1,
    "lastPage": 1
  }
}
```

#### 8. Obtener orden por UUID

- **Método:** `GET`
- **URL:** `{{base_url}}/orders/id/9a1b2c3d-4e5f-6789-abcd-ef0123456789`
- **Body:** no requiere
- **Respuesta — `200 OK`:** igual a la creación (punto 6), con los items enriquecidos con el nombre del producto.
- **Respuesta si el UUID no existe — `400 Bad Request`:**

```json
{
  "status": 400,
  "message": "Order with id 9a1b2c3d-4e5f-6789-abcd-ef0123456789 not found."
}
```

#### 9. Listar órdenes por estado

- **Método:** `GET`
- **URL:** `{{base_url}}/orders/PENDING`
- **Params (Query):** opcionalmente `page` y `limit`
- **Body:** no requiere
- **Respuesta — `200 OK`:** misma estructura que el punto 7, filtrada por el estado de la ruta (`PENDING`, `DELIVERED` o `CANCELLED`).

#### 10. Cambiar estado de una orden

- **Método:** `PATCH`
- **URL:** `{{base_url}}/orders/9a1b2c3d-4e5f-6789-abcd-ef0123456789`
- **Body:**

```json
{
  "status": "DELIVERED"
}
```

- **Respuesta — `200 OK`:** la orden con el estado actualizado. Si la orden ya tiene ese estado, se devuelve sin cambios.

### Manejo de errores

Los errores de los microservicios (producto no encontrado, validaciones, etc.) se propagan al cliente HTTP a través de un filtro global `RpcCustomExceptionFilter`. En Postman verás siempre un JSON con la forma `{ "status": <código>, "message": <detalle> }`. Si un microservicio no responde (p. ej. está caído), el gateway devuelve `500` con `message: "Empty response"` truncado.

## 🔌 Comunicación NATS

Cada mensaje se envía como request/reply (`ClientProxy.send`). Estos son los patrones (topics) que maneja cada microservicio:

| Microservicio | Patrón | Acción |
|---|---|---|
| products-ms | `{ cmd: 'create_product' }` | Crear producto |
| products-ms | `{ cmd: 'find_all_product' }` | Listar con paginación |
| products-ms | `{ cmd: 'find_one_product' }` | Buscar por ID |
| products-ms | `{ cmd: 'update_product' }` | Actualizar |
| products-ms | `{ cmd: 'remove_product' }` | Eliminar |
| products-ms | `{ cmd: 'validate_products' }` | Validar existencia de productos (lo usa orders-ms) |
| orders-ms | `createOrder` | Crear orden |
| orders-ms | `findAllOrders` | Listar órdenes (con filtros) |
| orders-ms | `findOneOrder` | Buscar orden por ID |
| orders-ms | `changeOrderStatus` | Cambiar estado |

## 🗃️ Modelos de datos

**Product** (SQLite): `id`, `name` (único), `price`, `available`, timestamps.

**Order** (PostgreSQL): `id` (uuid), `totalAmount`, `totalItem`, `status` (`PENDING` / `DELIVERED` / `CANCELLED`), `paid`, `paidAt`, timestamps.

**OrderItem**: `productId`, `quantity`, `price`, relación con `Order`.

Después de modificar un `schema.prisma`, regenera el cliente y crea la migración:

```bash
cd orders-ms   # o products-ms
npx prisma migrate dev --name <nombre-cambio>
```

## 🛠️ Desarrollo sin Docker

Cada servicio es autónomo. Ejemplo para el products-ms:

```bash
cd products-ms
cp .env.template .env   # configurar variables del servicio
yarn install
yarn start:dev          # ejecuta migraciones de Prisma + nest start --watch
```

> `start:dev` en products-ms y orders-ms primero levanta su base de datos y ejecuta las migraciones (`docker:start`), y luego arranca Nest en modo watch. Requiere tener Docker corriendo.

### Scripts disponibles (todos los servicios)

| Script | Descripción |
|---|---|
| `yarn start:dev` | Modo desarrollo con hot-reload |
| `yarn build` | Compilar a `dist/` |
| `yarn start:prod` | Ejecutar build de producción |
| `yarn lint` | Lint con oxlint |
| `yarn format` | Formatear con Prettier |
| `yarn test` | Pruebas unitarias (Jest) |
| `yarn test:watch` | Pruebas en modo watch |
| `yarn test:cov` | Pruebas con reporte de cobertura |
| `yarn test:e2e` | Pruebas end-to-end |

## 📁 Estructura del proyecto

```
├── docker-compose.yaml     # Orquestación de todos los servicios
├── .env.template           # Variables de entorno de la raíz
├── client-gateway/         # API Gateway (REST → NATS)
│   └── src/
│       ├── common/         # DTOs compartidos y exception filter
│       ├── config/         # Configuración de env y clientes NATS
│       ├── products/       # Controller + DTOs de productos
│       ├── orders/         # Controller + DTOs de órdenes
│       └── transports/     # Módulo de transporte NATS
├── products-ms/            # Microservicio de productos
│   ├── prisma/             # Schema Prisma (SQLite)
│   └── src/
│       ├── prisma/         # PrismaService
│       ├── products/       # Controller, service, DTOs
│       └── config/
└── orders-ms/              # Microservicio de órdenes
    ├── prisma/             # Schema Prisma (PostgreSQL)
    ├── postgres/           # Volumen de datos de la BD
    └── src/
        ├── orders/         # Controller, service, DTOs
        └── config/
```

