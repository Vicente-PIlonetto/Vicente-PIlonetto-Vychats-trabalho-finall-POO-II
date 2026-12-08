**English** · [Português (Brasil)](README.pt-BR.md)

# VyChat (course project)

A self-hosted chat with servers (group channels), direct messages, friends, file attachments and an interactive launcher that starts the backend. Built as the final project for the Object-Oriented Programming II course.

> This is the first version of VyChat. The project continues as [VyChat Small](https://github.com/Vicente-PIlonetto/VychatSmall), a Node.js rewrite.

## Overview

- Backend in Python with FastAPI; real-time updates over WebSockets.
- Static frontend in HTML, CSS and JavaScript, served by the backend, with a web manifest and service worker.
- Data in PostgreSQL (through `psycopg`), plus daily JSON exports and media files on disk.
- An interactive launcher (`launcher.py`) to configure and start the server, with optional Tailscale Funnel.

## Features

- Registration and login with sessions; optional Google sign-in when a client ID is configured.
- Servers: create, discover and join, with a real-time channel per server.
- Direct messages over their own WebSocket, with read state.
- Friends: requests, accept or decline, invite links, remove.
- Profile editing and avatars; file attachments, kept for 5 days.
- Notifications pushed over a dedicated WebSocket.

## Technology stack

| Area | Choice |
| --- | --- |
| Backend | Python 3.10+, FastAPI, Uvicorn, Pydantic, WebSockets |
| Database | PostgreSQL through `psycopg` |
| Auth | Session tokens; `google-auth` for optional Google sign-in |
| Frontend | HTML, CSS and vanilla JavaScript, PWA manifest and service worker |

## Architecture

```text
backend/
  main.py                FastAPI app, page routes, health check
  routes/api.py          REST API: auth, users, friends, DMs, servers, uploads
  routes/websocket.py    /ws/{server_id}, /ws/dm/{user_id}, /ws/notifications
  connection_manager.py  WebSocket rooms
  storage.py             DataStore: PostgreSQL tables, JSON exports, media folders
  models/, factorys/     request and user models
frontend/                pages (login, servers, chat, dms, friends, settings) and scripts
launcher.py              interactive launcher
api/index.py             entry point for serverless hosting (Vercel)
```

## Installation and usage

Requirements: Python 3.10 or newer and a running PostgreSQL server.

```bash
pip install -r requirements.txt
```

Set the connection in a `.env` file in the project root:

```env
DATABASE_HOST=127.0.0.1
DATABASE_PORT=5432
DATABASE_DB=postgres
DATABASE_USER=postgres
DATABASE_PASSWORD=your_password
```

Start the launcher and open the app:

```bash
python launcher.py
```

```text
http://127.0.0.1:8000/login
```

The launcher sets the host and port, opens the browser, chooses the data folder and can start Tailscale Funnel. `Ctrl+R` reloads the server and `Ctrl+C` stops it. The data folder defaults to `backend/data/` and can be changed with `CIPHERLINE_DATA_DIR`.

## Known limitations

- Course project; there are no automated tests.
- A `.env` file and sample data files are committed to the repository. Credentials in them should be treated as exposed and changed.
- `backend/crypto.py` (an XOR and Base64 text scrambler) is not used by the application and is not encryption.

## Credits

Repository contributors: Vicente Pilonetto and [cauan-riffel](https://github.com/cauan-riffel). See the commit history for details.
