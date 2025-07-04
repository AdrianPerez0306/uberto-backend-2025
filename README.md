# 🚘 Uberto

**Uberto** es una aplicación de ride-sharing full-stack, desarrollada como proyecto académico en la materia *Programación con herramientas modernas* (UNSAM). El sistema permite conectar pasajeros con choferes, gestionar viajes, calificar experiencias y realizar búsquedas avanzadas, todo respaldado por una arquitectura de base de datos **poliglota**, JWT para seguridad y una UI moderna.

---

## 🔧 Stack Tecnológico

### 📱 Frontend
- React (SPA mobile-first)
- Tailwind CSS
- Axios + React Router
- ✅ [Repositorio Frontend](https://github.com/PedroMcGeraghty/uberto-frontend)

### ⚙️ Backend
- Kotlin + Spring Boot
- Spring Security + JWT
- Spring Data JPA + Mongo + Redis + Neo4j
- REST API
- Docker + Docker Compose
- Gradle

---

## 🗃️ Arquitectura de Persistencia Poliglota

Cada tipo de dato se guarda en un motor de base distinto, seleccionado según su naturaleza:

| Dominio                      | Motor elegido | Justificación técnica                                                                                                                                          | Tipo |
|-----------------------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|------|
| Pasajeros y Viajes          | PostgreSQL     | Datos fuertemente relacionales, uso intensivo de joins, validaciones y ACID.                                                                                   | Relacional |
| Choferes                    | MongoDB        | Necesidad de esquema flexible para almacenar arrays embebidos (tripsDTO, scoreDTO), rendimiento en lecturas, y fácil escalabilidad.                            | Documental |
| Búsquedas recientes         | Redis          | Caché en memoria para búsquedas por parte del pasajero. TTL de 5 horas.                                                                                        | Clave-valor |
| Red de contactos            | Neo4j          | Modelado de relaciones sociales entre pasajeros. Recomendaciones indirectas por choferes compartidos.                                                          | Orientado a grafos |

---

## 📦 Módulos del Backend

### 🧑‍💼 Controladores (`controller`)
- `AuthController`: login por rol con JWT
- `DriverController`: consultas, historial y calificaciones del chofer
- `PassengerController`: búsquedas, contrataciones, carga de saldo y red social
- `TripController`: lógica CRUD de viajes
- `TripScoreController`: calificación y edición de calificaciones de viajes

### 🧠 Servicios (`service`)
- `DriverService`: manejo de viajes, calificaciones, cálculo de score promedio, verificación de disponibilidad.
- `PassengerService`: gestión de saldo, contrataciones, historial y relaciones sociales (Neo4j).
- `TripService`: lógica de creación, validaciones, precio dinámico según tipo de chofer.
- `TripScoreService`: CRUD de calificaciones.
- `AuthService`: generación y validación de tokens JWT.

---

## 🧭 Funcionalidades

### Para pasajeros
- Buscar choferes disponibles por dirección, fecha y horario (cacheado)
- Contratar viaje (unilateral)
- Ver viajes pendientes / realizados
- Calificar viajes (crear, editar, eliminar)
- Cargar saldo
- Ver historial de calificaciones y viajes
- Gestionar red social (amigos, sugerencias)

### Para choferes
- Ver viajes pendientes filtrados
- Ver viajes realizados con total recaudado
- Ver calificaciones recibidas (con avatar, mensaje y fecha)
- Score promedio de calificaciones

---

## 📊 Consultas avanzadas

### MongoDB (Choferes)
- `findByPassengerIdPendingTripsDTO` / `findByPassengerIdFinishedTripsDTO`: filtro por viajes y fecha
- `getAvailable(start, end)`: choferes sin viajes en rango + score promedio
- `findTripScoresByTripIds`: recuperar calificaciones con info enriquecida (nombre, avatar, etc.)
- `getScoreByDriverID`: obtener todas las calificaciones de un chofer
- Filtros y agregaciones con `$unwind`, `$project`, `$avg`, `$map`

### PostgreSQL (Viajes)
- `searchByForm`: búsqueda multiclave con `LIKE` en nombre/apellido
- `checkAvailableDriver`: disponibilidad de chofer
- `findTripByIdAndClient_Id`: verificación de titularidad
- `getByIdTrip`: Passenger con trips (para bootstrap/test)

### Redis (búsquedas pasajero)
- Se cachea el resultado de la búsqueda de choferes por dirección y horario por 5 horas para evitar consultas repetidas.

### Neo4j (red social)
- `getFriendRecommendations`: amigos de amigos que compartieron choferes
- `getPassengerNetwork`: estructura de red para UI social
- `getSharedTripsBetweenPassengers`: posibles sugerencias de conexión

---

## 🧪 Cálculo de precio del viaje

- Fórmula basada en:
  - Precio base del chofer
  - Duración del viaje (1 a 90 min)
  - Tipo de chofer (ejecutivo, simple, moto)
  - Comisión fija de 5%
  
```kotlin
val precioTotal = precioBase + (precioPorMinuto * minutos) * 1.05
