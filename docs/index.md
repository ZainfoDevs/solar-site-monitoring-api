# Solar Site Monitoring API Documentation

Use this documentation to run, explore, and contribute to the Solar Site Monitoring API.

The project models a practical workflow for managing solar-powered mobile network base station sites. The API supports health checks, site management, solar panel management, and recording and listing power readings for each solar panel.

In this documentation, **site** refers to a mobile network base station site.

These pages are intended for developers, contributors, and technical reviewers who want to understand how the API works.

## Where to Begin

If this is your first time working with the project, follow the [Quickstart](quickstart.md). It takes you from installation to your first request.

When the API is running, open the [Swagger UI](http://127.0.0.1:5000/docs) to view the available endpoints and test them in your browser.

For the project overview and software requirements, see the [repository README](../README.md).

## Explore the Documentation

- [Base Station Sites](concepts/sites.md) explains how the API represents a base station site.
- [Manage Sites](guides/manage-sites.md) covers the available site operations.
- [Solar Panels](concepts/solar-panels.md) explains how the API represents solar panels and their relationship with base station sites.
- [Manage Solar Panels](guides/manage-solar-panels.md) covers the available operations for solar panels.
- [Power Readings](concepts/power-readings.md) explains how the API represents measured solar panel power output over time.
- [Manage Power Readings](guides/manage-power-readings.md) shows how to create and list power readings for a solar panel.
- [API Errors](reference/errors.md) describes the errors a client may receive.
- [Testing](development/testing.md) explains how to run the test suite and how GitHub Actions checks new changes.
- [Use Flask-Smorest](decisions/0001-use-flask-smorest.md) records the decision to use Flask-Smorest for the API and its OpenAPI documentation.

## What the API Supports Today

The API currently provides:

- a health-check endpoint
- site creation, listing, retrieval, partial updates, and deletion
- solar panel creation, listing, retrieval, partial updates, and deletion
- power reading creation and listing for each solar panel
- one-to-many relationships between sites and solar panels, and between solar panels and power readings
- request validation
- database migrations
- automated tests
- OpenAPI documentation
- continuous integration through GitHub Actions

## What Comes Later

Future development will include JWT authentication and Docker containerization.
