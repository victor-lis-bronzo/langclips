# ADR 001: Frontend Framework (TanStack Start + TanStack Router)

[Versão em português](../001-frontend-tanstack-start.md)

* **Status:** Accepted
* **Date:** 2026-07-24

## Context and Problem
LangClips needs a highly reactive web interface to show short videos, run exercises with real-time feedback and manage local media files. We had to choose a modern framework with full TypeScript support and end-to-end type safety in navigation and state.

## Decision
We decided to use **TanStack Start** (based on Vite and React 19) with **TanStack Router**.

## Rationale
1. **Strict type safety:** TanStack Router autocompletes and validates routes and parameters at compile time, which eliminates common navigation errors.
2. **Performance and DX:** native integration with Vite gives very fast builds and light Hot Module Replacement (HMR).
3. **Unified ecosystem:** simple integration with `@tanstack/react-query` and `@tanstack/store` for state management.

## Consequences
* **Positive:** far fewer bugs caused by wrong URLs and parameters; resources load efficiently on demand.
* **Negative:** a slightly steeper learning curve than the traditional folder-based routing of Next.js.
