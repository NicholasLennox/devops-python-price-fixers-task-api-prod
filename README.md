# PriceFixers Tasks API

A small internal task tracking API built by the PriceFixers team.

## Setup

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

## Running the API

```bash
python app.py
```

The server starts at `http://localhost:5000`.

## Running the Tests

```bash
python -m pytest
```

## Preparing for Production

The built-in Flask development server is not suitable for production. Before deploying, switch to Gunicorn:

Install Gunicorn and update dependencies:

```bash
pip install gunicorn
pip freeze > requirements.txt
```

Run with Gunicorn:

```bash
gunicorn --bind 0.0.0.0:8000 app:app
```

The server starts at `http://localhost:8000`.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Health check - returns environment info |
| GET | /tasks | Get all tasks |
| GET | /tasks/{id} | Get a task by ID |
| POST | /tasks | Create a new task |
| PUT | /tasks/{id} | Update a task |
| DELETE | /tasks/{id} | Delete a task |

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Port the server listens on | 5000 |
| ENVIRONMENT | Environment name | development |
| DEBUG | Enable debug mode | false |

See `.env.example` for the expected format.