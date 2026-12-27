# Chat App

A real-time chat frontend built with React, Redux Toolkit, Material UI and
Socket.IO client — with one-to-one chats, group chats, user search and
light/dark themes.

## Status

This repository currently contains **only the frontend source** (`src/`
and `public/`). It is not deployable as-is:

- There is no `package.json`, so dependencies cannot be installed and the
  app cannot be built yet.
- The backend it talks to is not in this repository. The frontend expects
  a server at `http://localhost:8080` providing:
  - REST endpoints: `POST /user/login/`, `POST /user/register/`,
    `GET /user/fetchUsers`, `GET /chat/`, `POST /chat/`,
    `GET /chat/fetchGroups`, `POST /chat/createGroup`,
    `GET /message/:chat_id`, `POST /message/`
  - Socket.IO events: `new message` (emit) and `message received` (listen)

## Run locally (once the backend and `package.json` are restored)

1. Start the backend server so it listens on `http://localhost:8080`
   (or update the `ENDPOINT` / API URLs in `src/` to your server URL).
2. Install dependencies and start the frontend:

   ```bash
   npm install
   npm start
   ```

3. Open http://localhost:3000, register an account, and start chatting.

## Tech stack

React · Redux Toolkit · React Router · Material UI · Axios · Socket.IO client

Backend (separate, not in this repo): Node.js / Express-style REST API +
Socket.IO server on port 8080.
