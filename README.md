# Chat App Backend

A real-time chat application backend built with **Java 17**, **Spring Boot**, **Spring WebSocket (STOMP)**, and **MongoDB**. It provides room creation and lookup through REST APIs, message persistence, paginated message history, and live message broadcasting to users subscribed to a chat room.

## Features

- Create chat rooms using a unique room ID.
- Retrieve room details.
- Send messages in real time using WebSocket and STOMP.
- Broadcast messages to subscribers of a room-specific topic.
- Store chat rooms and messages in MongoDB.
- Retrieve message history with pagination.
- Sort message history by send time in descending order.

## Tech Stack

- Java 17
- Spring Boot 4.1.0
- Spring Web MVC
- Spring Data MongoDB
- Spring WebSocket
- STOMP
- SockJS
- Maven
- Lombok

## Project Structure

```text
src/
└── main/
    ├── java/com/Project/backend/Chap_App_Backend/
    │   ├── Controllers/
    │   │   ├── MessagesController.java
    │   │   └── RoomController.java
    │   ├── Entity/
    │   │   ├── Message.java
    │   │   └── Room.java
    │   ├── Payload/
    │   │   └── MessageRequest.java
    │   ├── Repository/
    │   │   ├── MessageRepository.java
    │   │   └── RoomRepository.java
    │   ├── config/
    │   │   └── WebSocketConfig.java
    │   └── ChapAppBackendApplication.java
    └── resources/
        ├── application.properties
        └── application-prod.properties
```

## Prerequisites

Make sure you have the following installed:

- JDK 17 or later
- MongoDB database (local or cloud-hosted)
- Git
- Maven, or use the Maven Wrapper included in this repository

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Chat-App-Backend
```

### 2. Configure MongoDB

The application reads its MongoDB connection string from the `MONGO_URL` environment variable and uses the database named `chat-app`.

Set the environment variable before starting the application.

**Windows PowerShell**
```powershell
$env:MONGO_URL="your-mongodb-connection-string"
```

**Windows Command Prompt**
```cmd
set MONGO_URL=your-mongodb-connection-string
```

**macOS / Linux**
```bash
export MONGO_URL="your-mongodb-connection-string"
```

Do not commit database credentials or connection strings to source control.

### 3. Run the application

Using the Maven Wrapper:

**Windows**
```cmd
mvnw.cmd spring-boot:run
```

**macOS / Linux**
```bash
./mvnw spring-boot:run
```

Or, if Maven is installed:

```bash
mvn spring-boot:run
```

The application uses Spring Boot's default HTTP port, **8080**, unless configured otherwise.

## REST API

Base URL:

```text
http://localhost:8080
```

### 1. Create a room

**Endpoint**

```http
POST /api/v1/rooms/create
```

**Request body**

```json
{
  "roomId": "room-101",
  "userName": "Himanshu"
}
```

**Behavior**
- Creates and stores a room.
- Returns the saved room with HTTP `201 Created`.
- Returns HTTP `400 Bad Request` with `Room Already Exists` if the room ID is already present.

### 2. Get room details

**Endpoint**

```http
GET /api/v1/rooms/{roomId}
```

**Example**

```http
GET /api/v1/rooms/room-101
```

Returns the room details if found. Otherwise, it returns HTTP `400 Bad Request` with `Room not found`.

### 3. Get room messages

**Endpoint**

```http
GET /api/v1/rooms/messages/{roomId}?page=0&size=20
```

**Query parameters**

| Parameter | Default | Description |
|---|---:|---|
| `page` | `0` | Zero-based page number |
| `size` | `20` | Number of messages per page |

Messages are sorted by `sendAt` in descending order. The response is a Spring Data `Page` containing the requested page of messages.

## Real-Time Messaging (WebSocket + STOMP)

The backend exposes a SockJS-enabled STOMP endpoint:

```text
http://localhost:8080/chat
```

The STOMP application destination prefix is `/app`, and the message broker uses `/topic`.

### Subscribe to a room

A client should subscribe to:

```text
/topic/chat/{roomId}
```

Example:

```text
/topic/chat/room-101
```

### Send a message

Publish a STOMP message to:

```text
/app/sendMessage/{roomId}
```

Example destination:

```text
/app/sendMessage/room-101
```

**Message payload**

```json
{
  "sender": "Himanshu",
  "content": "Hello everyone!"
}
```

When a message is received:
1. The backend checks whether the requested room exists.
2. It creates a message with the room ID, sender, content, and current timestamp.
3. It saves the message in MongoDB.
4. It broadcasts the saved message to subscribers of `/topic/chat/{roomId}`.

If the room does not exist, the message handler throws a `Room not found` runtime exception.

### STOMP flow

```text
Client
  |
  | Connect to /chat (SockJS)
  |
  | Subscribe: /topic/chat/room-101
  |
  | Publish: /app/sendMessage/room-101
  |          { "sender": "...", "content": "..." }
  v
Spring Boot Message Controller
  |
  | Validate room
  | Save message to MongoDB
  v
STOMP Broker
  |
  | Broadcast to /topic/chat/room-101
  v
Subscribed clients
```

## MongoDB Data Model

### Room

| Field | Description |
|---|---|
| `id` | MongoDB document ID |
| `roomId` | Application-level room identifier |
| `userName` | User name stored when creating the room |

### Message

| Field | Description |
|---|---|
| `id` | MongoDB document ID |
| `roomId` | Room to which the message belongs |
| `content` | Message text |
| `sender` | Sender name |
| `sendAt` | Message creation timestamp |

## Configuration

The application properties use the following settings:

```properties
spring.application.name=Chap-App-Backend
spring.mongodb.uri=${MONGO_URL}
spring.mongodb.database=chat-app
```

Both `application.properties` and `application-prod.properties` currently use the `MONGO_URL` environment variable and the `chat-app` database.

## CORS

The REST controllers declare the frontend origin:

```text
https://chat-app-frontend-eta-one.vercel.app
```

The WebSocket SockJS endpoint currently allows all origin patterns through `setAllowedOriginPatterns("*")`. For production, consider restricting this to the frontend domain.

## Running Tests

Run the test suite with:

```bash
./mvnw test
```

On Windows:

```cmd
mvnw.cmd test
```

## Notes and Future Improvements

- Add authentication and authorization before exposing room and messaging operations publicly.
- Validate request payloads and return consistent error responses.
- Restrict WebSocket allowed origins for production deployments.
- Add tests for room creation, room lookup, message persistence, and WebSocket broadcasting.
- Consider adding message ownership, delivery/read status, and room membership if required by the product.

## License

No license is currently specified in this repository.
