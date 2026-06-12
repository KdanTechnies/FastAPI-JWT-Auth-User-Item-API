# FastAPI Teaching Project

This is a simple backend project I built while teaching students how backend development works using FastAPI.

The goal of this project is not complexity, but clarity. It helps students understand how real-world APIs are structured, how authentication works, and how data is stored and managed in a database.

---

## What this project does

This API allows users to:

* Create an account
* Log in and receive a token
* Access protected routes using authentication
* Create and manage simple items linked to their account

---

## What students learn from it

While building and exploring this project, students get exposed to:

* How REST APIs work in real applications
* User authentication using JWT tokens
* Password hashing for security
* Working with databases using SQLAlchemy
* One-to-many relationships (User → Items)
* Basic backend project structure

---

## Tech used

* FastAPI – for building the API
* SQLAlchemy – for database management
* SQLite – simple database for learning
* Passlib – for password hashing
* JWT (Python-JOSE) – for authentication

---

## Project structure

```
main.py        → API routes
auth.py        → authentication logic (login, register, tokens)
models.py      → database tables
schemas.py     → request/response models
database.py    → database connection setup
```

---

## How to run it

1. Clone the project

```bash
git clone [https://github.com/your-username/your-repo.git](https://github.com/KdanTechnies/FastAPI-JWT-Auth-User-Item-API)
cd FastAPI-JWT-Auth-User-Item-API
```

2. Create a virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

3. Install dependencies

```bash
pip install fastapi uvicorn sqlalchemy passlib python-jose python-multipart
```

4. Start the server

```bash
uvicorn main:app --reload
```

---

## How authentication works

1. A user registers with a username and password
2. The password is securely hashed before saving
3. On login, a token (JWT) is generated
4. That token is used to access protected routes

Example header:

```
Authorization: Bearer your_token_here
```

---

## Why I built this

I built this project to help beginners understand backend development in a practical way, not just theory. It’s meant to be simple enough to follow, but realistic enough to show how real systems work.

---

## Author

Built for teaching backend development with FastAPI.
