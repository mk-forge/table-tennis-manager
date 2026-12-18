# Table Tennis Manager

![React](https://shieldcn.dev/badge/React.svg?color=61DAFB&logo=react&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Node.js](https://shieldcn.dev/badge/Node.js.svg?color=8CC84C&logo=nodedotjs&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Express](https://shieldcn.dev/badge/Express.svg?color=000000&logo=express&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Prisma](https://shieldcn.dev/badge/Prisma.svg?color=0C344B&logo=prisma&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![PostgreSQL](https://shieldcn.dev/badge/PostgreSQL.svg?color=336791&logo=postgresql&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Docker](https://shieldcn.dev/badge/Docker.svg?color=1D63ED&logo=docker&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Render](https://shieldcn.dev/badge/Render.svg?color=000000&logo=render&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Cloudflare](https://shieldcn.dev/badge/Cloudflare.svg?color=F38020&logo=cloudflare&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Neon](https://shieldcn.dev/badge/Neon.svg?color=37C490&logo=neon&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)

Full-stack application for managing table tennis players and matches.

## Overview

This project was developed as a school assignment. It lets you manage players, track their matches and store results in a PostgreSQL database. React frontend, Express backend containerized with Docker and Prisma as the ORM layer.

## Features

- Create, read, update and delete players
- Add matches to a player (date and time, score, opponent)
- View player details and match history

## Tech stack

- **Frontend:** React
- **Backend:** Node.js, Express, Prisma
- **Database:** PostgreSQL
- **DevOps:** Docker
- **Deploy:** Render (backend), Cloudflare Pages (frontend), Neon (database)

## Installation

> [!IMPORTANT]
> Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/) to be installed and running.

1. Rename `backend/.env.example` to `backend/.env`.
2. Create a Neon database and paste both connection strings into `backend/.env`.
3. Run Docker Compose:

```bash
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend: http://localhost:3001

## Website

[Table Tennis Manager](https://table-tennis-manager-3se.pages.dev/)

> [!NOTE]
> The backend runs on a free tier and may take up to a minute to wake up after inactivity.

## Screenshots

![Player creation](https://raw.githubusercontent.com/mk-forge/table-tennis-manager/main/Screenshots/player-creation.png)
![Player list](https://raw.githubusercontent.com/mk-forge/table-tennis-manager/main/Screenshots/player-list.png)
![Player detail](https://raw.githubusercontent.com/mk-forge/table-tennis-manager/main/Screenshots/player-detail.png)
![Player matches](https://raw.githubusercontent.com/mk-forge/table-tennis-manager/main/Screenshots/player-matches.png)

## License

[MIT](LICENSE)