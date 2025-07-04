# 🚘 Uberto

**Uberto** es una aplicación de viajes inspirada en servicios de transporte modernos, desarrollada como trabajo práctico para la materia _Programación con Herramientas Modernas_ (2025). A lo largo de 4 entregas, se integró una estrategia **políglota de persistencia**, sumando múltiples tecnologías y bases de datos.

---

## 🧠 Tecnologías utilizadas

- **Frontend**: React
- **Backend**: Kotlin + Spring Boot
- **Seguridad**: Spring Security + JWT
- **Bases de datos**:
   - PostgreSQL (Relacional)
   - MongoDB (Documental)
   - Redis (Clave-valor)
   - Neo4j (Grafos)
- **Contenedores**: Docker

---

## 📦 Arquitectura de persistencia

| Entidad/Funcionalidad        | Base de datos  | Tipo                  |
|-----------------------------|----------------|-----------------------|
| Usuarios pasajeros          | PostgreSQL     | Relacional            |
| Choferes                    | MongoDB        | Documental            |
| Resultados de búsqueda      | Redis          | Clave-valor (TTL 5hs) |
| Amigos y relaciones         | Neo4j          | Grafos                |
| Log de clics                | MongoDB        | Documental            |

---

## 🧭 Funcionalidades principales

### 👤 Usuario pasajero

- Buscar choferes disponibles (según horario y dirección)
- Contratar viajes (sin aceptación del chofer)
- Ver viajes pendientes y completados
- Calificar choferes tras los viajes
- Cargar saldo
- Ver amigos, buscarlos, agregarlos y eliminarlos

### 🚗 Usuario chofer

- Ver viajes pendientes
- Ver viajes completados y total recaudado
- Ver calificaciones recibidas

---

## 🔄 Entregas

### ✨ Entrega 0: MVP sin persistencia

- Frontend en React (mobile only)
- Backend en Spring Boot
- Persistencia en memoria (colecciones)
- Datos precargados en el arranque

---

### 💾 Entrega 1: Persistencia relacional

- Migración completa a PostgreSQL
- OR/M con Spring Data JPA
- Setup de base con Docker
- Seguridad con JWT y Spring Security

---

### 📄 Entrega 2: Persistencia documental

- Choferes migrados a MongoDB
- Logs de clics registrados en MongoDB (fecha, chofer, usuario)
- Cluster MongoDB con shards y réplicas
- Consultas agregadas para análisis de datos

---

### 🧠 Entrega 3: Redis + Neo4J

- **Redis**: cacheo de búsquedas con TTL 5 horas
- **Neo4J**: lógica de relaciones de amistad y sugerencias de viaje
- Consultas avanzadas en grafo para recomendaciones

---

## 🧪 Consultas implementadas

### 📦 En MongoDB

- Chofer más clickeado
- Cantidad de choferes tipo moto
- Choferes con más de 4 puntos de calificación
- Choferes con precio base entre $1.000 y $5.000
- Choferes con todos los viajes terminados

### 🌐 En Neo4J (Cypher)

- Qué usuarios viajaron con un chofer específico
- Usuarios con más de 4 viajes
- Choferes sugeridos por viajes de amigos
- Choferes con más de 4 viajes
- Usuario con viaje con un chofer con +3 viajes pendientes

---

## 🐳 Setup con Docker

```bash
# Clonar el repositorio
git clone https://github.com/tu_usuario/uberto.git
cd uberto

# Levantar servicios de base de datos
docker-compose up -d

# Iniciar backend
./gradlew bootRun

# Iniciar frontend (en carpeta frontend/)
cd frontend
npm install
npm start
