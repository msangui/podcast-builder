# ARCHITECTURE.md

## High Level (Text Diagram)

Users -> Web App
Admins -> Mission Control
Mission Control + Web -> API Gateway
API -> Postgres + pgvector
API -> Object Storage
API -> Temporal
Temporal -> Worker Service (Agents)
Worker -> External Providers (LLM, Serper, RSS, ElevenLabs)

## Components
Web (Next.js + HeroUI)
API (FastAPI)
Worker (Temporal)
Postgres + pgvector
Redis
Object Storage
External Providers

## Auth
Google SSO invite-only + RBAC.

## Tradeoffs
Temporal chosen for reliability and replayability.
Config-driven agents for flexibility.
pgvector for v1 simplicity.
