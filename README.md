# Sentinel-X__Hasken_Gari

Incident reporting and response platform for Nigerian communities.
Built by Team Sentinel-X.

Hasken Gari lets citizens report security and safety incidents (fires, robberies, accidents, floods, and more) and gives responders and administrators a live map, a searchable incident feed, and an area-level dashboard. Each report carries a precise location so responders know exactly where to go.

Live API: not hosted · Frontend: not ready

The problem

In an emergency, the first question is "where exactly?" Reports often arrive as vague descriptions like "near the market." Responders lose time searching, duplicate reports pile up, and agencies have no consistent record of where incidents cluster.

What it does

• Report incidents with a title, description, category, severity and location.
• Find incidents near a location using PostGIS spatial queries (ST_DWithin).
• View incidents on a map and in a filterable, paginated list.
• Dashboard with summary statistics for administrators.
• Notifications for users.
• Accounts and roles: register, log in with JWT, and manage your own reports. Only the reporter or an admin can edit or delete an incident.

Tech stack

Layer
Technology
API
FastAPI (Python)
Database
PostgreSQL with PostGIS
ORM and migrations
SQLAlchemy, Alembic
Auth
JWT
Location
NIPOST Postcode API
Frontend
[framework]
Hosting
[API host], [database host], [frontend host]

API conventions

• Base path: /api/v1
• UUID identifiers
• Consistent response envelope
• camelCase JSON fields
• Interactive docs at /docs (Swagger UI)

Getting started

Prerequisites

• Python 3.11+ (adjust to your version)
• PostgreSQL with the PostGIS extension

Setup

git clone [repo URL]
cd Backend

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # then fill in the values

Environment variables

Variable
Description
DATABASE_URL
PostgreSQL connection string
SECRET_KEY
Secret used to sign JWTs
POSTCODE_API_KEY
NIPOST Postcode API key (server-side only)
[add the rest from .env.example]

Database

# make sure PostGIS is enabled on your database
# CREATE EXTENSION IF NOT EXISTS postgis;

alembic upgrade head

Run

uvicorn app.main:app --reload

Open http://localhost:8000/docs to explore the API.

Tests

pytest

Project structure

Backend/
├── alembic/            # database migrations
├── app/
│   ├── ai/             # classification and similarity modules
│   ├── core/           # utilities and shared helpers
│   ├── models/         # SQLAlchemy models (Incident, User, Notification)
│   ├── routers/        # API route handlers
│   ├── schemas/        # Pydantic request/response schemas
│   ├── services/       # business logic
│   ├── config.py       # settings
│   ├── database.py     # database session
│   └── main.py         # application entry point
├── tests/
├── .env.example
└── requirements.txt

Data protection

Hasken Gari stores the minimum personal data needed to run the service. [Describe what you actually do: password hashing, access control, what is hidden from public views.] Demonstrations use test data only.

Roadmap

[List only what is genuinely planned. Examples: SMS reporting through Africa's Talking, AI-assisted classification and duplicate detection, automatic notifications.]

Team

Team Sentinel-X: [names and roles]

License

[Add a license, or remove this section]
