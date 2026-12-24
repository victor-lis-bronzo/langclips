# ADR 002: Backend Framework (NestJS + Fastify)

[Versão em português](../002-backend-nestjs.md)

* **Status:** Accepted
* **Date:** 2026-07-24

## Context and Problem
The LangClips backend coordinates media uploads, communication with the processing queues and real-time events to the client. It needed a solid structure, with good code architecture, easy dependency injection and automated API documentation.

## Decision
We decided to use **NestJS** with the **Fastify** adapter instead of the default Express.

## Rationale
1. **Modular architecture:** NestJS enforces a clean organization into modules, controllers and services.
2. **Performance with Fastify:** Fastify handles significantly more requests per second than Express.
3. **Built-in Swagger:** `@nestjs/swagger` generates OpenAPI specifications directly from decorators on the DTOs and controllers.

## Consequences
* **Positive:** maintainable and scalable server code; automated OpenAPI documentation.
* **Negative:** fewer third-party plugins, because some depend strictly on Express middleware and may need to be adapted to Fastify.
