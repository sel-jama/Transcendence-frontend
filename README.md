# Transcendence

> Vanilla JavaScript · Bootstrap · Django · PostgreSQL

A browser-based Pong platform for the 42 curriculum. The frontend brings gameplay, profiles, friends, and rankings together in a single-page application. The repository also contains the backend and Docker Compose setup.

![Pong in the browser. Players, paddles and a ball share one game view.](docs/project-diagram.svg)

## Explore the app

| Area | Where to look |
| --- | --- |
| SPA navigation and views | [`Front/js/`](Front/js/) |
| Online and offline game code | [`Front/game_src/`](Front/game_src/) |
| Django services | [`Back/backend/`](Back/backend/) |
| HTTPS and reverse proxy routes | [Nginx configuration](nginx/conf/nginx.conf) |

The frontend includes sign-in, registration and two-factor authentication screens, plus profile, friends, dashboard, and leaderboard views. Nginx serves the browser app and proxies API and WebSocket requests to the backend.

## Local setup

Use Docker with Compose. Review the environment configuration referenced by [`docker-compose.yml`](docker-compose.yml) and supply your own development values before starting. Run from the repository root.

~~~bash
docker compose up --build
~~~

Open `https://localhost:8443` once the services are ready. External sign-in flows may require their own local provider configuration.
