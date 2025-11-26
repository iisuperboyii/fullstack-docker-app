# fullstack-docker-app

This repository contains a simple example fullstack application using React (frontend), Express + Node (backend), and a PostgreSQL database (volume stored in /db-data). The project is scaffolded to be run with Docker / docker-compose later.

## Folder structure

```
.
├── backend/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── package.json
│   ├── src/
│   │   └── App.js
│   └── Dockerfile
├── db-data/                 # For database volume
├── docker-compose.yml       # Top-level compose file
├── .env                     # Empty for future use
└── README.md
```

## What's included

- **backend/**: Node.js + Express server with PostgreSQL client
  - `app.js`: Main server file with `/api` endpoint that queries the database
  - `package.json`: Dependencies (express, pg)
  - `Dockerfile`: Empty, ready to be filled in

- **frontend/**: React application
  - `src/App.js`: Main React component that fetches from the backend
  - `package.json`: Dependencies (react, react-dom, react-scripts)
  - `Dockerfile`: Empty, ready to be filled in

- **db-data/**: Volume directory for PostgreSQL data persistence

## Next steps

1. Fill in the Dockerfile files for backend and frontend services
2. Configure `docker-compose.yml` to orchestrate all three services (backend, frontend, postgres)
3. Set up environment variables in `.env` as needed
4. Run `docker-compose up --build` to start the application
