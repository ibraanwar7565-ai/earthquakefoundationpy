# Flask-SQLAlchemy Foundations — Earthquake Data

An internal backend for **Seismic Analytics Co.** to manage global earthquake
data. It replaces manual spreadsheets with a small Flask + SQLAlchemy service
that stores earthquake records and exposes them as structured JSON for frontend
tools (maps, graphs) to visualize.

## Features

- A single `Earthquake` model backed by SQLAlchemy and made JSON-serializable
  with `sqlalchemy-serializer`.
- Alembic/Flask-Migrate migrations to create and maintain the `earthquakes`
  table.
- A seed script that loads real sample seismic history.
- JSON API routes to look up an earthquake by id and to filter earthquakes by
  magnitude.

## Data model

`Earthquake` (table `earthquakes`)

| Column      | Type    | Notes             |
| ----------- | ------- | ----------------- |
| `id`        | Integer | Primary key       |
| `magnitude` | Float   | Richter magnitude |
| `location`  | String  | Human-readable    |
| `year`      | Integer | Year of the event |

## Setup

```bash
pipenv install
pipenv shell

cd server
export FLASK_APP=app.py
export FLASK_RUN_PORT=5555

# Create and populate the database
flask db init      # only the first time, if migrations/ does not exist
flask db migrate -m "create earthquakes table"
flask db upgrade
python seed.py
```

## Running

```bash
cd server
flask run
```

## API

### `GET /earthquakes/<id>`

Returns a single earthquake as JSON, or `404` with a message when the id does
not exist.

```json
{ "id": 2, "magnitude": 9.2, "location": "Alaska", "year": 1964 }
```

```json
{ "message": "Earthquake 9999 not found." }
```

### `GET /earthquakes/magnitude/<magnitude>`

Returns every earthquake whose magnitude is greater than or equal to the
supplied value, along with a count.

```json
{
  "count": 2,
  "quakes": [
    { "id": 1, "magnitude": 9.5, "location": "Chile", "year": 1960 },
    { "id": 2, "magnitude": 9.2, "location": "Alaska", "year": 1964 }
  ]
}
```

## Testing

```bash
cd server
pytest -x
```
