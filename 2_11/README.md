# Exercise 2.11 — Containerized Development Environment

## Setup
I used a containerized development setup with Docker Compose so dependencies run inside containers rather than directly on the host machine.

## How it works
- Source code is mounted into the container (`./:/usr/src/app`) so edits made locally are immediately visible inside the container.
- Where applicable, an isolated named volume is used for dependencies (such as `node_modules`) so host and container builds do not conflict.
- Hot-reloading / dev server restarts automatically when files change.

## Commands used
- Start environment: `docker compose up`
- Rebuild when dependencies/config change: `docker compose up --build`
- Stop environment: `docker compose down`
