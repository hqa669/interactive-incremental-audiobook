# Implementation Plan — High Level

This document outlines staged technical direction.
It does NOT lock specific frameworks, APIs, or UI decisions.

---

## Phase 0 — Concept Lock (Current)

Goal:
- Lock behavioral intent
- Avoid premature architecture

Activities:
- finalize master-plan.md
- confirm invariants and non-goals
- freeze reference project as read-only

No code expected.

---

## Phase 1 — Minimal Interactive Prototype

Goal:
- Prove incremental paragraph-based generation can sustain playback

Core Behaviors:
- user uploads EPUB
- EPUB parsed into ordered paragraph list
- user selects starting position
- system generates audio for paragraphs without existing audio
- playback begins immediately
- generation continues ahead of playback

Constraints:
- single user
- single reading session
- audio stored persistently once generated
- recomputation not allowed

Implementation Notes:
- backend service or local runner allowed
- API surface may be minimal or mocked
- correctness > polish

Audio Settings:
- Use OpenAI TTS API default settings
- Do not optimize for speed vs fidelity yet

---

## Phase 2 — Progress & Resume

Goal:
- make reading resumable across sessions

Key Behaviors:
- persist text cursor (chapter / paragraph index)
- reopen book at last known position
- display coarse progress indicator (text-based)

Still out of scope:
- sync across devices
- offline playback

---

## Phase 3 — Library Integration

Goal:
- treat user-uploaded EPUBs as first-class library items

Key Behaviors:
- list uploaded EPUBs
- show reading progress
- open reading session from library

EPUB ingestion UI may remain minimal.

---

## Phase 4 — UX & Stability (Future)

Possible focus areas:
- buffering feedback
- error recovery
- progress visualization refinement
- UX polish

No commitment to implementation in this phase.
