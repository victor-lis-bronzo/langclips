# ADR 004: Local Data and Media Storage with IndexedDB

[Versão em português](../004-armazenamento-local-indexeddb.md)

* **Status:** Accepted
* **Date:** 2026-07-24

## Context and Problem
In Phase 1 (MVP) of LangClips, user privacy and the absence of expensive cloud database infrastructure are essential requirements. The user's media and scores must persist during use and be managed locally, without requiring an account.

## Decision
We decided to use **IndexedDB** in the client's browser (through the `idb` library) as the primary local storage for clips, decks and exercise history.

## Rationale
1. **Binary storage (Blobs):** regular `LocalStorage` has a strict limit of about 5 MB and stores only strings. IndexedDB can store large volumes of binary files (video and audio `Blob`s).
2. **Asynchronous performance:** IndexedDB operations do not block the browser's main rendering thread.
3. **Privacy:** no user data or clipped video file needs to stay on third-party servers after processing ends.

## Consequences
* **Positive:** no cloud database cost in the first phase; local clips play immediately.
* **Negative:** if the user clears the browser data or changes device, their progress and local videos are not synchronized automatically.
