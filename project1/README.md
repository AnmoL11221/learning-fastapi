# Simple Social

Simple Social is a small social-media-style application for sharing images and videos with captions. It includes a Streamlit frontend and an asynchronous FastAPI backend backed by SQLite.

This project was built by following a YouTube tutorial as a hands-on learning exercise. The tutorial provided the foundation for the application, while this repository contains the resulting project and its implementation details.

## Features

- Create an account and log in with email and password.
- Authenticate API requests with JWT tokens.
- Upload images and videos with captions.
- Store post metadata in SQLite.
- Store uploaded media with ImageKit.
- Browse a feed ordered by newest posts first.
- Delete posts belonging to the currently logged-in user.
- Display image captions as ImageKit overlays.

## Technology

- Python 3.9+
- FastAPI and Uvicorn for the API
- Streamlit for the frontend
- FastAPI Users for authentication
- SQLAlchemy with SQLite and `aiosqlite`
- ImageKit for media storage and transformations

## Setup

Install the project dependencies with `uv`:

```bash
uv sync
```

Create a `.env` file in the project directory with your ImageKit private key and JWT secret key:

Run this on your terminal to get your JWT secret key

```bash
openssl rand -base64 32
```

```env
IMAGEKIT_PRIVATE_KEY=your_private_key
JWT_SECRET_KEY="your_secret_key"
```

## Run Locally

Start the API from the project directory:

```bash
uv run uvicorn project1.app:app --reload
```

In a second terminal, start the Streamlit frontend:

```bash
uv run streamlit run src/project1/frontend.py
```

The API will be available at `http://localhost:8000`, and Streamlit will provide the frontend address in the terminal.

## Project Structure

```text
src/project1/
├── app.py       # FastAPI application and post endpoints
├── db.py        # Database models and async database setup
├── frontend.py  # Streamlit user interface
├── images.py    # ImageKit configuration
├── schemas.py   # Request and response schemas
└── users.py     # Authentication and user configuration
```

This is a learning project, so the implementation is intentionally small and focused on demonstrating how a Python API, authentication, database, media storage, and frontend can work together.
