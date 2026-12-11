# Transcendence

[Pick a part of the game](#pick-a-part-of-the-game) · [Start the platform](#start-the-platform) · [Application architecture](#application-architecture) · [Repository map](#repository-map) · [Deployment checks](#deployment-checks)

![Paddle Through the Fallout, the landing screen from the project](Front/images2/screenshot.webp)

A browser-based Pong platform with online and offline play. The frontend moves between registration, player profiles, friends, rankings, and the arena as a vanilla JavaScript single-page application.

## Pick a part of the game

| To explore… | Start here |
| --- | --- |
| How the app switches screens | [SPA router](Front/js/router.js) |
| How a local match is assembled | [Offline game](Front/game_src/game_offline/Game.js) · [ball](Front/game_src/game_offline/Ball.js) · [paddles](Front/game_src/game_offline/Paddle.js) |
| How online play is organized | [Online arena](Front/game_src/game_online/) · [Django game service](Back/backend/game/) |
| How a browser reaches the services | [Nginx routes](nginx/conf/nginx.conf) · [Compose configuration](docker-compose.yml) |

## Start the platform

Configure the development environment values referenced by Compose. From the repository root, run `docker compose up --build` and open `https://localhost:8443` once the services are ready. External sign-in requires its provider configuration.

## Application architecture

~~~mermaid
flowchart TD
    B["Browser"] --> N["Nginx HTTPS entry point"]
    N --> F["JavaScript SPA and Three.js game"]
    N -->|"HTTP APIs"| D["Django services"]
    N -->|"WebSocket"| C["Channels game consumer"]
    D --> P["PostgreSQL"]
    C --> G["Room state and game loop"]
~~~

The Compose deployment mounts `Front/` into the reverse proxy’s static root. Django exposes authentication, user services, and game endpoints. The Python dependencies include Django REST Framework, SimpleJWT, Django Channels, Daphne, and PostgreSQL’s driver. The frontend uses Bootstrap for interface components and Three.js for the game scene.

### Routing and page lifecycle

[Router](Front/js/router.js) maintains separate sets of public and authenticated routes. It resolves profile paths with usernames, checks authentication and the two-factor completion state, updates browser history, and dispatches page functions. Before replacing the page content, it removes page styles and bound navigation listeners. It then attaches listeners for the new view. This lifecycle matters because repeated SPA transitions can otherwise accumulate event handlers.

### Gameplay and synchronization

The game code separates the arena, ball, paddle, scene, score, countdown, and model-loading responsibilities into modules. Online and offline modes have their own module trees. The backend’s [consumer](Back/backend/game/consumers.py) joins clients to room groups, exchanges key and readiness events, and broadcasts game state. Its asynchronous loop targets a `1 / 60` second interval. That value is a scheduling target, not a measured throughput guarantee.

## Repository map

| Directory | Responsibility |
| --- | --- |
| [Front/js/](Front/js/) | Router, dashboard, profiles, friends, settings, rankings |
| [Front/game_src/](Front/game_src/) | Game scene and online/offline implementations |
| [Back/backend/ft_42auth/](Back/backend/ft_42auth/) | Authentication routes and related models |
| [Back/backend/user_service/](Back/backend/user_service/) | Player service logic |
| [Back/backend/game/](Back/backend/game/) | Game data, simulation, WebSocket consumers |
| [nginx/](nginx/) | Static serving, TLS, API and WebSocket proxying |

## Deployment checks

Docker and Compose are prerequisites. The configuration exposes HTTPS on `8443`, the backend on `8000`, and pgAdmin on `8080`. PostgreSQL has a health check, and the backend waits for it before starting. Named volumes retain database, static, media, and pgAdmin data.

Run `docker compose config --quiet` before boot, then `docker compose ps` and `docker compose logs backend modesecnginx` if a page or socket fails. Registration, authenticated navigation, browser Back, an offline match, and a two-client online match exercise different parts of the system. The frontend package scripts reference `server.js`, which is absent from `Front/`. Use the repository’s Compose entry point for the integrated application.
