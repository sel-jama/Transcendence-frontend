# Transcendence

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
