# Chat Room with WebSocket

A real-time chat application built with **Spring Boot** (STOMP over WebSocket) on the backend and **React** on the frontend. Supports both public chatroom messaging and one-to-one private messaging.

## Features

- Real-time messaging over WebSocket (STOMP + SockJS)
- Public chatroom for all connected users
- Private one-to-one chat with per-user tabs
- Join/leave presence events
- Message persistence in MongoDB

## Tech Stack

**Backend** (`Spring Web/`)
- Java 11, Spring Boot 2.7.3
- Spring WebSocket (STOMP messaging)
- Spring Data MongoDB
- Lombok, Hibernate Validator
- Maven

**Frontend** (`react-client/`)
- React 17 (Create React App)
- `sockjs-client` + `stompjs`

## Architecture

The two projects are independent and run as separate processes:

```
react-client (:3000)  --SockJS/STOMP-->  Spring Web (:8080)  <-->  MongoDB (:27017)
```

- The backend exposes a STOMP endpoint at `/chat` (SockJS fallback enabled).
- Clients publish to `/app/message` (public) and `/app/private` (private).
- The server broadcasts public messages on `/chatroom/return-to-public` and routes private messages to `/user/{userId}/private`.
- Messages are persisted to MongoDB (`chatRoomMessages` and `privateChat` collections).

## Prerequisites

- JDK 11+
- Node.js and npm
- MongoDB running locally on `localhost:27017`

## Getting Started

### 1. Start MongoDB

Make sure a MongoDB instance is running and reachable at `localhost:27017` (database `messages` is created automatically).

### 2. Run the backend

```bash
cd "Spring Web"
./mvnw spring-boot:run
```

The backend starts on `http://localhost:8080`.

### 3. Run the frontend

```bash
cd react-client
npm install
npm start
```

The frontend starts on `http://localhost:3000` and connects to the backend over WebSocket.

### 4. Try it out

Open `http://localhost:3000` in two different browser tabs, enter a different user ID in each, and connect. Send messages in the public chatroom, or click on a user in the sidebar to start a private chat.

## Testing

```bash
# Backend
cd "Spring Web"
./mvnw test

# Frontend
cd react-client
npm test
```

## Project Structure

```
.
├── Spring Web/          # Spring Boot backend
│   └── src/main/java/com/example/chatroomapplication/
│       ├── Configuration/   # WebSocket/STOMP broker setup
│       ├── Controller/      # Message endpoints
│       ├── Model/           # Message, PrivateMessage
│       ├── Repository/      # MongoDB repositories
│       └── Enums/           # Status (JOIN/MESSAGE/LEAVE)
└── react-client/        # React frontend
    └── src/
        └── components/ChatRoom.js   # Main chat UI and WebSocket client
```

See [CLAUDE.md](./CLAUDE.md) for more detailed architecture notes.
