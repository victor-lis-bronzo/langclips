# ADR 003: Video Processing Queue with BullMQ

[Versão em português](../003-processamento-bullmq.md)

* **Status:** Accepted
* **Date:** 2026-07-24

## Context and Problem
Video processing involves slow, compute-heavy tasks (audio extraction with FFmpeg, transcription with a Whisper API or local model, segmentation into clips). Running them synchronously inside the HTTP request would cause client timeouts and block the API.

## Decision
We decided to use **BullMQ**, backed by **Redis**, to manage the queue of asynchronous tasks in the backend.

## Rationale
1. **Decoupling:** the HTTP controller accepts the request immediately (`202 Accepted`) and hands the work to the worker in the background.
2. **Resilience:** BullMQ supports retries, concurrency control and failure handling.
3. **Monitoring:** easy integration with Bull Board (`@bull-board/nestjs`) to see the state of the queues in the development environment.

## Consequences
* **Positive:** a fast, non-blocking API; media processing that is resilient and can be monitored.
* **Negative:** the full application now depends on Redis.
