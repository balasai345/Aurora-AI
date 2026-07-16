# Aurora AI

## Milestone 1 — Project Foundation

Status: Ready

Priority: Critical

Estimated Time: 1–2 Days

---

## Objective

Build the production-ready project foundation for Aurora AI.

This milestone should NOT implement any AI functionality.

The goal is to create a scalable, maintainable development environment that future milestones will build upon.

---

## Scope

Build the project skeleton.

Repository

Docker

n8n

PostgreSQL

Redis

Backend API

Configuration

Logging

Health Check

CI/CD

Testing Setup

---

## Tech Stack

Node.js 22 LTS

TypeScript

NestJS

n8n

PostgreSQL

Redis

Docker

Docker Compose

pnpm

ESLint

Prettier

Vitest/Jest

GitHub Actions

---

## Repository Structure

aurora-ai/

README.md

docker-compose.yml

.env.example

docker/

docs/

backend/

services/

n8n/

shared/

tests/

scripts/

---

## Backend

NestJS

Strict TypeScript

Health endpoint

Configuration module

Logger

Swagger enabled

Global exception filter

ValidationPipe

No business logic.

---

## Docker Compose

Containers

backend

postgres

redis

n8n

volumes

network

health checks

---

## PostgreSQL

Create empty database

aurora

No tables yet.

---

## Redis

Single instance

Password protected

Health check enabled

---

## n8n

Persistent storage

Environment variables

Mounted workflows folder

Authentication enabled

Timezone configurable

---

## Logging

Structured logging

JSON format

Log Levels

INFO

WARN

ERROR

DEBUG

Correlation ID support

---

## Environment Variables

Create

.env.example

Include

DATABASE_URL

REDIS_URL

N8N_HOST

N8N_PORT

GOOGLE_CLIENT_ID

GOOGLE_CLIENT_SECRET

GEMINI_API_KEY

YOUTUBE_CLIENT_ID

YOUTUBE_CLIENT_SECRET

VOICE_PROVIDER_KEY

LOG_LEVEL

---

## Health Endpoint

GET

/health

Returns

status

uptime

database

redis

version

timestamp

---

## CI

GitHub Actions

Install

Lint

Type Check

Tests

Build

Docker Build

---

## README

Installation

Architecture

Folder Structure

How to Run

How to Test

Future Milestones

---

## Acceptance Criteria

Docker Compose starts successfully.

Backend responds to /health.

Redis healthy.

PostgreSQL healthy.

n8n accessible.

Swagger accessible.

Lint passes.

Tests pass.

GitHub Action passes.

---

## Out of Scope

Google Drive

Gemini

Translation

Voice

Rendering

YouTube

AI

Workflow implementation

---

## Definition of Done

All containers healthy.

Backend builds.

Tests pass.

CI passes.

Documentation complete.

No TODOs.

Production-ready project structure.