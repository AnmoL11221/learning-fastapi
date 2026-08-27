# FastAPI Learning

A collection of projects and experiments I’m building while learning FastAPI with Python. Each project is a practical exercise focused on connecting an API to a database, authentication, external services, or a user interface.

Each project is kept in its own directory and contains its own README with details about the project, setup, and usage. These projects are learning exercises, including projects built by following YouTube tutorials.

## Projects

### [Project 1: Simple Social](project1/)

A social-media-style application where users can register, log in, upload images or videos with captions, browse a shared feed, and delete their own posts. The project uses FastAPI for the backend, Streamlit for the frontend, SQLite for data storage, FastAPI Users for JWT authentication, and ImageKit for media storage and transformations.

This project was built by following a YouTube tutorial as a hands-on way to learn how these technologies work together. See the [Project 1 README](project1/README.md) for setup instructions, environment variables, features, and local run commands.

## Learning Goals

- Build asynchronous API endpoints with FastAPI.
- Add user registration and JWT-based authentication.
- Work with SQLAlchemy models and an SQLite database.
- Accept file uploads and integrate an external media service.
- Connect a Streamlit frontend to a FastAPI backend.
- Organize Python projects with `pyproject.toml` and `uv`.

More projects will be added as I continue learning FastAPI.
