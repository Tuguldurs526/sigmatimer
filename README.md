<div align="center">

# SigmaTimer

**Make focus a habit.**

A Pomodoro-inspired productivity project with a React interface and a Node.js backend for accounts and progress.

</div>

---

## Overview

SigmaTimer explores a simple idea: focused work is easier to sustain when sessions and progress live in one place.

### Project features

- Timer-based focus sessions.
- Sign-up and sign-in screens.
- Dashboard for productivity workflows.
- Backend endpoints for authentication and progress.
- MongoDB-backed data models.

## Stack

| Layer | Technology |
| --- | --- |
| Interface | React, JavaScript |
| Server | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |

## Project structure

```text
public/               Static UI assets
src/                  React application
  components/         Login, signup, dashboard
server/
  config/             Database configuration
  models/             Data models
  routes/             Auth and progress endpoints
  middleware/         Request middleware
```

## Run locally

```bash
git clone https://github.com/Tuguldurs526/sigmatimer.git
cd sigmatimer
npm install
npm run server
```

The backend uses port **5001** unless `PORT` is set. Configure the MongoDB connection and authentication secret expected by the server before starting it.

> **Development status:** This repository contains an early application prototype. Its root `npm run client` script expects a separately configured React app inside `src/`; the current repository does not include that folder's package manifest. The combined `npm start` workflow may require additional setup. The project is presented as a work in progress, not a verified one-command production install.

## Why I built it

To practice combining a focus-oriented interface with authentication, session tracking, and a persistent backend.

## Contributions

Feedback and improvements are welcome through [GitHub Issues](https://github.com/Tuguldurs526/sigmatimer/issues).
