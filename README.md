# GPIO Controller 1

> C-based GPIO management daemon for Linux SBCs with REST API and event triggers

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C, POSIX, PostgreSQL, Makefile

## 🏗️ Architecture
Backend service with C, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/gpio-controller-1
cd gpio-controller-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
