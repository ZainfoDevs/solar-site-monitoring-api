# Manage Power Readings

This guide shows you how to create and list power readings for a solar panel at a mobile network base station site.

The examples use `curl` to send requests from a terminal. You can also use Swagger UI at `http://127.0.0.1:5000/docs`.

## Before You Begin

Make sure that you have:

- completed the [Quickstart](../quickstart.md)
- activated the virtual environment
- applied the database migrations
- started the Flask development server
- created a base station site and at least one solar panel

The examples use the following local base address:

```text
http://127.0.0.1:5000
```
Keep the terminal running the Flask server open. Send the requests from a second terminal.

The examples assume the site has an `id` of `1` and the solar panel has an `id` of `1`.

## Create a Power Reading

Send a `POST` request to `/sites/1/panels/1/readings` with the measured power output:

```bash
curl -X POST \
  http://127.0.0.1:5000/sites/1/panels/1/readings \
  -H "Content-Type: application/json" \
  -d '{
    "output_watts": 350.0
  }'
```

The API verifies that the solar panel belongs to the specified site, validates the request, and saves the reading.

A successful request returns `201 Created`.

Example response:

```json
{
  "id": 1,
  "solar_panel_id": 1,
  "output_watts": 350.0,
  "recorded_at": "2026-11-20T17:00:00+00:00"
}
```

The API generates the reading ID and UTC timestamp. It also associates the reading with the solar panel identified in the request path.

Your generated ID and timestamp may differ from the example.

If the specified solar panel does not exist at the site, the API returns a `404 Not Found` response.

If the request omits `output_watts` or provides an invalid value, such as a negative number, the API returns a `422 Unprocessable Entity` response.


## List Power Readings

Send a `GET` request to `/sites/1/panels/1/readings` to retrieve the power readings recorded for the specified solar panel:

```bash
curl http://127.0.0.1:5000/sites/1/panels/1/readings
```

The API verifies that the solar panel belongs to the specified site and retrieves its recorded power readings.

A successful request returns `200 OK` with a JSON array of power readings ordered by reading ID in ascending order.

Example response:

```json
[
  {
    "id": 1,
    "solar_panel_id": 1,
    "output_watts": 350.0,
    "recorded_at": "2026-11-20T17:00:00+00:00"
  }
]
```

If the solar panel has no recorded power readings, the API returns `200 OK` with an empty array (`[]`).

If the specified solar panel does not exist at the site, the API returns a `404 Not Found` response.
