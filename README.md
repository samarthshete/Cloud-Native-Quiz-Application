# Cloud-Native Quiz Application

Cloud-Native Quiz Application is a containerized three-tier web app with a React frontend, Flask backend, and PostgreSQL database. It is useful as a compact full-stack project for showing API design, database-backed state, Docker Compose orchestration, and local service wiring.

## Problem Solved

The project demonstrates how to split a web application into independently containerized services:

- A browser UI for quiz interaction.
- A Flask API for backend logic.
- A PostgreSQL database for persistence.
- Docker Compose for local orchestration.

## Key Features

- React frontend created with `react-scripts`.
- Flask backend with SQLAlchemy, Flask-Migrate, and Flask-CORS.
- PostgreSQL database service.
- Docker Compose setup for frontend, backend, and database.
- Environment-driven API URL and database URL configuration.
- Database migration and seed commands documented for first-time setup.

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React 18, React Router, react-scripts, Tailwind CSS dependency |
| Backend | Flask, Flask-CORS, Flask-SQLAlchemy, Flask-Migrate |
| Database | PostgreSQL |
| Deployment/dev environment | Docker, Docker Compose |
| Python runtime | gunicorn dependency for server execution |

## Architecture

```text
Browser
   |
   v
React frontend container
   |
   | REACT_APP_API_URL=http://localhost:8000/api
   v
Flask backend container
   |
   | DATABASE_URL=postgresql://postgres:postgres@db:5432/devops_learning
   v
PostgreSQL container
```

## Project Structure

```text
Cloud-Native-Quiz-Application/
|-- frontend/              # React app and package.json
|-- backend/               # Flask app, requirements, migrations/scripts
|-- docker-compose.yml     # db, backend, frontend services
|-- route53-policy.json    # AWS DNS policy reference
`-- README.md
```

## Environment Variables

The Docker Compose file defines local development defaults. Replace them for any shared or hosted environment.

Backend:

```env
FLASK_APP=run.py
FLASK_DEBUG=1
DATABASE_URL=postgresql://postgres:postgres@db:5432/devops_learning
SECRET_KEY=<replace-with-local-secret>
```

Frontend:

```env
REACT_APP_API_URL=http://localhost:8000/api
```

Do not commit real secrets.

## Run Locally

Prerequisites:

- Docker and Docker Compose

Build and start all services:

```bash
docker-compose up --build
```

Initialize the database in a second terminal:

```bash
docker-compose exec backend flask db upgrade
docker-compose exec backend python seed_data.py
```

Open the app:

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- Database: localhost:5432

Stop services:

```bash
docker-compose down
```

## Local Development Without Docker

Frontend:

```bash
cd frontend
npm install
npm start
```

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
flask db upgrade
python seed_data.py
flask run --host=0.0.0.0 --port=8000
```

Use a local PostgreSQL database or update `DATABASE_URL` accordingly.

## Testing

Frontend package scripts include the default React test command:

```bash
cd frontend
npm test
```

No backend test suite was identified from the inspected files. Add Flask route/model tests before treating the app as production-ready.

## Deployment Notes

The repository includes local Docker Compose configuration. `route53-policy.json` suggests AWS DNS work may be part of deployment exploration, but this README does not claim a live deployment.

## Technical Decisions

- Use Docker Compose to keep frontend, backend, and database startup reproducible.
- Keep the database as a separate service to mirror a common production topology.
- Use Flask-Migrate so schema changes can be managed explicitly.
- Use a frontend API URL environment variable so the UI can target different backend hosts.

## Future Improvements

- Add backend API documentation and route examples.
- Add backend unit/integration tests.
- Add CI for frontend build and backend tests.
- Add screenshots or a short demo once the UI flow is polished.
- Add deployment documentation if the app is hosted.

## License

Add a license file if this project is intended for reuse.
