# EPIC-000 — Developer Platform

Version: 1.0
Priority: Critical
Status: Ready

---

# Objective

Establish the engineering foundation for Aurora AI.

No business logic should be implemented.

The goal is to provide a production-ready developer platform that every future feature will build upon.

---

# Success Criteria

Aurora can be cloned and started locally using a single command.

Example:

pnpm install

docker compose up

Everything should start successfully.

---

# Deliverables

Repository

Docker

NestJS

Redis

PostgreSQL

n8n

Swagger

Logging

Testing

GitHub Actions

Developer Tooling

---

# Architecture

apps/

backend/

worker/

packages/

shared/

config/

prompts/

sdk/

services/

workflows/

docs/

tests/

scripts/

---

# Backend

Framework

NestJS

Requirements

TypeScript Strict Mode

Swagger

Health Endpoint

Global Validation

Exception Filter

Logger

Configuration Module

No business logic.

---

# Docker

Containers

backend

postgres

redis

n8n

Networks

Volumes

Health Checks

Restart Policies

---

# Database

PostgreSQL

Database Name

aurora

No tables.

---

# Queue

Redis

Password Protected

Persistent Volume

---

# Workflow Engine

n8n

Authentication Enabled

Persistent Volume

Mounted Workflow Folder

Timezone Configurable

---

# API

GET /health

Response

{
  "status":"ok",
  "database":"up",
  "redis":"up",
  "version":"1.0.0"
}

---

# Logging

JSON

Correlation ID

Log Levels

INFO

WARN

ERROR

DEBUG

---

# Environment

.env.example

DATABASE_URL

REDIS_URL

N8N_HOST

N8N_PORT

LOG_LEVEL

GOOGLE_CLIENT_ID

GOOGLE_CLIENT_SECRET

GEMINI_API_KEY

YOUTUBE_CLIENT_ID

YOUTUBE_CLIENT_SECRET

VOICE_PROVIDER_KEY

---

# CI/CD

GitHub Actions

Install

Lint

Type Check

Tests

Docker Build

---

# Developer Experience

Prettier

ESLint

Commitlint

Husky

EditorConfig

VSCode Settings

---

# Testing

Unit Test Framework

Coverage Enabled

Health Endpoint Test

Docker Smoke Test

---

# Out of Scope

Google Drive

Translation

Voice

Rendering

AI

FFmpeg

YouTube

BullMQ

Workflow Logic

---

# Definition of Done

✓ Docker Compose starts

✓ Backend builds

✓ Swagger available

✓ Health endpoint works

✓ PostgreSQL healthy

✓ Redis healthy

✓ n8n healthy

✓ CI passes

✓ README complete

✓ No TODO comments