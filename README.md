# JHAConnect_main

A modern, mobile-first community app for managing member profiles, birthdays, status posts, likes, admin controls, and direct calls.

## Stack

- **Backend:** Node.js, Express, PostgreSQL, Sequelize ORM
- **Frontend:** React, TailwindCSS

---

## Setup

### Backend

1. Install dependencies:
    ```bash
    cd backend
    npm install
    ```

2. Copy `.env.example` to `.env` and set up your PostgreSQL database URL.

3. Start PostgreSQL locally and create the database if not already present:
    ```sql
    CREATE DATABASE jhaconnect;
    ```

4. Start the backend server:
    ```bash
    npm run dev
    ```

### Frontend

1. Install dependencies:
    ```bash
    cd frontend
    npm install
    ```

2. Start the frontend dev server:
    ```bash
    npm run dev
    ```

---

## Features

- User registration & login (JWT)
- Profile management (name, birthday, phone, avatar)
- Birthday calendar
- Status feed (post, like)
- Admin dashboard (member management)
- Click-to-call

---

## License

MIT
