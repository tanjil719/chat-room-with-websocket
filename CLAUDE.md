# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A real-time chat application with two independent projects in this repo:

- **`Spring Web/`** — Spring Boot 2.7.3 (Java 11) backend exposing a STOMP-over-WebSocket API, backed by MongoDB.
- **`react-client/`** — Create React App (React 17) frontend that talks to the backend via `sockjs-client`/`stompjs`.

They are not wired together by a build tool (no monorepo tooling); each is built/run independently, and the React dev server proxies REST calls to `http://localhost:8080` (see `react-client/package.json` `"proxy"`).

## Commands

### Backend (`Spring Web/`)

Run all commands from inside `Spring Web/`.

```bash
./mvnw spring-boot:run     # run the backend (listens on :8080)
./mvnw test                 # run all tests
./mvnw test -Dtest=ChatroomApplicationTests#contextLoads   # run a single test
./mvnw clean package        # build the jar
```

MongoDB must be running locally on `localhost:27017` (database `messages`) — see `src/main/resources/application.properties`. There is no docker-compose/setup script in the repo for this; MongoDB is assumed to already be running.

### Frontend (`react-client/`)

Run all commands from inside `react-client/`.

```bash
npm start   # dev server on :3000, proxies to backend on :8080
npm test    # CRA/Jest test runner (interactive watch mode)
npm run build
```

## Architecture

### WebSocket wiring (backend)

- `Configuration/ChatConfiguration.java` sets up the STOMP message broker:
  - Clients connect via SockJS at `/chat`.
  - Clients send messages to the server under the `/app` prefix (e.g. client sends to `/app/message`, which maps to `@MessageMapping("/message")`).
  - The server broadcasts on `/chatroom` (public) and `/user` (private, via `setUserDestinationPrefix`).
- `Controller/ChatController.java` has two message-handling endpoints:
  - `/app/message` → saves to `MessageRepo`, broadcasts to all subscribers of `/chatroom/return-to-public` (public chatroom).
  - `/app/private` → saves to `PrivateMessageRepo`, and uses `SimpMessagingTemplate.convertAndSendToUser(receiverId, "/private", message)` to route directly to one user's `/user/{receiverId}/private` queue.
  - Both handlers currently `Thread.sleep(500)` before returning (artificial delay — not caching/debounce logic).
- Persistence: `Message` → Mongo collection `chatRoomMessages`; `PrivateMessage` → collection `privateChat`. Both use a shared `Status` enum (`JOIN`, `MESSAGE`, `LEAVE`) to distinguish presence events from chat content in the same message stream.

### Client-side chat flow (frontend)

All chat logic lives in `react-client/src/components/ChatRoom.js` (single-component app, no router, no state library):

- On "connect", opens a SockJS connection to `http://localhost:8080/chat` (hardcoded, not read from `package.json` proxy) and subscribes to `/chatroom/return-to-public` (public) and `/user/{userId}/private` (private) once connected.
- Immediately after connecting, sends a `JOIN` status message so other clients add this user to their private-chat tab list.
- `publicChats` (array) and `privateChats` (a `Map` keyed by peer user id) hold in-memory chat state — nothing is persisted/fetched from the backend on load; history only accumulates for the current session via incoming WebSocket messages.
- The `tab` state selects which conversation is displayed: `"CHATROOM"` for public, or a user id for a private thread with that user.
- There is no authentication — `userId` is a free-text field the user picks on connect, used as their identity across the session.
