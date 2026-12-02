# Solar Site Monitoring API

[![Tests](https://github.com/ZainfoDevs/solar-site-monitoring-api/actions/workflows/tests.yml/badge.svg)](https://github.com/ZainfoDevs/solar-site-monitoring-api/actions/workflows/tests.yml)

The Solar Site Monitoring API is a Flask-based REST API for managing solar-powered mobile network base station sites.

The project models a practical monitoring workflow based on experience with solar installations in South Africa’s telecommunications sector. It demonstrates backend API development alongside OpenAPI documentation, automated testing, database migrations, and docs-as-code practices.

> **Project status:** Active development. The API currently supports health checks, site management, solar panel management, and recording and retrieving solar panel power readings. Future development will include JWT authentication and Docker containerization.

***

## Current Functionality

The API currently provides:

* a health-check endpoint
* site creation, listing, retrieval, partial updates, and deletion
* solar panel creation, listing, retrieval, partial updates, and deletion
* power reading creation and listing for each solar panel
* one-to-many relationships between sites and solar panels, and between solar panels and power readings
* request validation and structured error responses
* SQLite data storage through SQLAlchemy
* database migrations through Alembic and Flask-Migrate
* an OpenAPI specification and interactive Swagger UI
* automated API and schema tests with pytest
* continuous integration through GitHub Actions
* task-based, conceptual, reference, development, and decision documentation

***

## Documentation

Start with the [documentation overview](docs/index.md) to explore the project’s concepts, task-based guides, API reference, development information, and architecture decisions.

Use the [Quickstart](docs/quickstart.md) to set up the project, prepare the database, run the API, and send your first request.

After starting the API, open Swagger UI at `http://127.0.0.1:5000/docs` to explore and test the endpoints interactively.

***

## Technology Stack

* Python 3.14
* Flask
* Flask-Smorest
* Marshmallow
* SQLite
* SQLAlchemy and Flask-SQLAlchemy
* Alembic and Flask-Migrate
* OpenAPI 3.0 and Swagger UI
* pytest
* Git, GitHub, and GitHub Actions

***

## Project Structure

```text
solar-site-monitoring-api/
├── .github/
│   └── workflows/
│       └── tests.yml
├── app/
│   ├── resources/
│   │   ├── __init__.py
│   │   ├── health.py
│   │   ├── power_readings.py
│   │   ├── sites.py
│   │   └── solar_panels.py
│   ├── __init__.py
│   ├── database_types.py
│   ├── extensions.py
│   ├── models.py
│   └── schemas.py
├── docs/
│   ├── concepts/
│   │   ├── sites.md
│   │   └── solar-panels.md
│   ├── decisions/
│   │   └── 0001-use-flask-smorest.md
│   ├── development/
│   │   └── testing.md
│   ├── guides/
│   │   ├── manage-sites.md
│   │   └── manage-solar-panels.md
│   ├── reference/
│   │   └── errors.md
│   ├── index.md
│   └── quickstart.md
├── migrations/
│   ├── versions/
│   │   ├── 7ad193c2ab9f_create_solar_panels_table.py
│   │   ├── 91c8a97089da_create_power_readings_table.py
│   │   └── be46c1c6dc81_create_sites_table.py
│   ├── README
│   ├── alembic.ini
│   ├── env.py
│   └── script.py.mako
├── tests/
│   ├── conftest.py
│   ├── test_database_types.py
│   ├── test_health.py
│   ├── test_power_reading_schemas.py
│   ├── test_power_readings.py
│   ├── test_site_schemas.py
│   ├── test_sites.py
│   ├── test_solar_panel_schemas.py
│   └── test_solar_panels.py
├── .gitignore
├── LICENSE
├── README.md
├── requirements-dev.txt
└── requirements.txt
```

The application factory in `app/__init__.py` configures the API and registers its resources. The `app` directory contains the database models, schemas, extensions, and endpoint implementations. The `tests` directory contains the automated test suite, while `docs` contains the project documentation. Alembic stores the database migration history in the `migrations` directory.

***

## Prerequisites

Before running the project, install:

* Python 3.14
* Git

You also need a terminal or command-line application.

***

## Set Up the Project

Clone the repository:

```bash
git clone https://github.com/ZainfoDevs/solar-site-monitoring-api.git
```

Open the project directory:

```bash
cd solar-site-monitoring-api
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell, run:

```powershell
.venv\Scripts\Activate.ps1
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

To install the runtime dependencies together with development and testing tools, run:

```bash
python -m pip install -r requirements-dev.txt
```

***

## Run the API

Start the Flask development server:

```bash
python -m flask --app app:create_app run --debug
```

Flask runs the API at:

```text
http://127.0.0.1:5000
```

> **Note:** Flask's development server is suitable for local development only. Do not use it in a production deployment.

***

## Test the Health Endpoint

Send a request to the health endpoint:

```bash
curl -i http://127.0.0.1:5000/health
```

A successful request returns an HTTP `200 OK` status and the following JSON response:

```json
{
  "status": "ok"
}
```

The health endpoint confirms that the application is running and can respond to requests.

***

## Run the Automated Tests

Install the development dependencies, then run:

```bash
python -m pytest
```

The test suite covers the health endpoint, site operations, solar panel operations, power reading operations, and schema validation.

***

## Planned Development

The next development phases will focus on:

* power-reading collection and validation
* operational alerts
* JWT authentication and authorization
* environment-based configuration and secrets management
* expanded automated test coverage
* Docker support
* background tasks and email notifications
* deployment

Each capability will be implemented, tested, and documented as the API develops.

***

## Project Context

This project draws on experience with solar installations at mobile network base station sites in South Africa’s telecommunications sector. It explores how an API could support power monitoring, fault management, and operational reporting.

The application uses simulated project data and does not represent or connect to a production telecommunications system.

***

## License

This project is licensed under the [MIT License](LICENSE).

***

## Author

**Zamathuli Matseke**

ZainfoDevs
