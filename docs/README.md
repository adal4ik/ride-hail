# Ride-Hail System 🚗

A real-time distributed ride-hailing platform built with Go using Service-Oriented Architecture (SOA) principles. This system simulates the complex backend infrastructure of modern transportation platforms like Uber, handling ride requests, driver matching, live location tracking, and ride coordination.

## 🛠️ Technologies Used

- **Backend**: Go (Golang)
- **Message Queue**: RabbitMQ
- **Database**: PostgreSQL with PostGIS extension
- **Real-time Communication**: Gorilla WebSocket
- **Authentication**: JWT (JSON Web Tokens)
- **Deployment**: Docker, Kubernetes (optional)

## ✨ Features

- Real-time ride request and matching system
- Driver location tracking and geospatial calculations
- WebSocket-based real-time communication
- Microservices architecture with RabbitMQ message queues
- Comprehensive admin dashboard for system monitoring
- Ride lifecycle management (request → match → completion)
- Dynamic pricing and fare calculation
- Driver rating and performance tracking

## 🎯 Learning Objectives

- Advanced Message Queue Patterns
- Real-Time Communication (WebSockets)
- Geospatial Data Processing
- Complex Microservices Orchestration
- High-Concurrency Programming
- Distributed State Management
- Service-Oriented Architecture (SOA) Design Patterns

## 📦 Installation

### Prerequisites

- Go 1.21+
- PostgreSQL 14+ with PostGIS extension
- RabbitMQ 3.12+
- Docker and Docker Compose

### Step-by-Step Setup

1. **Clone the repository**

```bash
git clone https://github.com/your-username/ride-hail-system.git
cd ride-hail-system
```

2. **Configure environment variables**

```bash
cp .env.example .env
# Edit .env with your configuration
```

3. **Load TLS certificates**

```bash
make cert
```

4. **Start the services**

```bash
docker-compose up --build
```

## 🏗️ Architecture

This system follows Service-Oriented Architecture (SOA) principles with three main microservices:

### System Architecture

```
    +-------------+        +-------------------+              +-----------+
    |  Passenger  |        |    Ride Service   |              |   Admin   |
    | (WebSocket) |<------>|   (Orchestrator)  |              | Dashboard |
    +-------------+        +-------------------+              +-----------+
                                      ^                             ^
                                      |                             |
                                      v                             v
                         +-----------------------------------------------------+
                         |              RabbitMQ Message Broker                |
                         |                                                     |
                         |  Exchange: ride_topic                               |
                         |    - Queue: ride_requests      - New rides          |
                         |    - Queue: ride_status        - Status updates     |
                         |                                                     |
                         |  Exchange: driver_topic                             |
                         |    - Queue: driver_matching    - Match requests     |
                         |    - Queue: driver_responses   - Driver accepts     |
                         |                                                     |
                         |  Exchange: location_fanout                          |
                         |    - Queue: location_updates   - Location data      |
                         +-----------------------------------------------------+
                                         ^
                                         |
                                         v
  +-------------+             +-----------------------+
  |   Driver    |             |   Driver & Location   |
  | (WebSocket) |<----------> |      Service          |
  +-------------+             +-----------------------+
```

### Services Overview

1. **Ride Service** - Orchestrates the complete ride lifecycle and manages passenger interactions
2. **Driver & Location Service** - Handles driver operations, matching algorithms, and real-time location tracking
3. **Admin Service** - Provides monitoring, analytics, and system oversight capabilities

## 🎯 Usage

### Creating a Ride Request

```bash
curl -X POST http://localhost:3000/rides \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {passenger_token}" \
  -d '{
    "passenger_id": "550e8400-e29b-41d4-a716-446655440001",
    "pickup_latitude": 43.238949,
    "pickup_longitude": 76.889709,
    "pickup_address": "Almaty Central Park",
    "destination_latitude": 43.222015,
    "destination_longitude": 76.851511,
    "destination_address": "Kok-Tobe Hill",
    "ride_type": "ECONOMY"
  }'
```

### Driver Going Online

```bash
curl -X POST http://localhost:3001/drivers/{driver_id}/online \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {driver_token}" \
  -d '{
    "latitude": 43.238949,
    "longitude": 76.889709
  }'
```

### WebSocket Connection Example

```javascript
// Passenger WebSocket connection
const ws = new WebSocket("ws://localhost:8080/ws/passengers/passenger_123");

ws.onopen = () => {
  // Authenticate within 5 seconds
  ws.send(
    JSON.stringify({
      type: "auth",
      token: "Bearer {jwt_token}",
    })
  );
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log("Received:", data);

  if (data.type === "ride_status_update") {
    // Handle ride status updates
    updateRideStatus(data);
  }
};
```

## 👥 Contributors

- <a href="https://github.com/math-lover47">**Arsen**</a>
- <a href="http://github.com/barcek2281">**Ayanat**</a>
- <a href="http://github.com/adal4ik">**Adilet**</a>
- <a href="http://github.com/Yerl1">**Yerlan**</a>

## 🆘 Support

If you encounter any issues:

1. Check the service logs for structured JSON error messages
2. Verify RabbitMQ queues and exchanges in the management interface (http://localhost:15672)
3. Ensure PostgreSQL with PostGIS is running and accessible
4. Validate all environment variables are set correctly
5. Check WebSocket connections using browser developer tools
