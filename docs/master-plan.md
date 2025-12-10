# Master Plan — Interactive Incremental Audiobook Reader

## 1. Vision

This project explores an audio-first reading experience where users can listen to their own EPUB books without pre-generating full audiobooks.

Audio is generated incrementally, ahead of playback, based on text position rather than audio time.

The goal is immediate access, low waste, and a natural reading flow for personal reading.

---

## 2. Reference Evidence (Read-Only)

A previous system demonstrated that:
- paragraph-level TTS is feasible
- text/audio sync by paragraph is reliable
- cloud + local deployment works
- static library + reader UX is sufficient

This project does NOT extend that system.
It treats those results as proven feasibility only.

---

## 3. Core Principles (Invariants)

These principles define the system unless explicitly revised:

- Paragraph is the atomic unit of synchronization
- Text position is the source of truth for progress
- Audio is generated incrementally, not upfront
- Full-book audiobook generation is NOT required
- Generated audio is persistent once created
- Paragraphs with existing audio must NOT be regenerated
- Only paragraphs without audio trigger TTS generation
- Audio may be partial but is not ephemeral once created
- Users should be able to start listening immediately
- Architecture must support both local and cloud execution

---

## 4. User & Scope Assumptions

### User Model
- Single-user system initially
- No concurrent user handling required
- Multi-user support is explicitly deferred

### EPUB Source Model (Initial Scope)
- User provides EPUB via UI
- Drag-and-drop upload is supported
- EPUB files are stored server-side after upload
- No external URLs or remote catalogs initially

---

## 5. Problem Being Solved

Full audiobook generation is:
- slow
- expensive
- wasteful for partial reading

Users want:
- “start here”
- “listen now”
- “resume later”

This project optimizes for **personal EPUB reading**, not commercial audiobook distribution.

---

## 6. Explicit Non-Goals

This project does NOT aim to:
- generate full audiobooks by default
- act as an audiobook marketplace
- implement DRM or payments
- optimize for large-scale concurrency
- provide offline-first playback initially
- design mobile-native apps initially
- recompute previously generated audio

Scope discipline is intentional.

---

## 7. Success Definition (Early)

The project is successful if:
- a user uploads an EPUB
- starts listening within seconds
- listens continuously for ~30 minutes
- resumes later from the correct text position
- without requiring full-book audio generation

---

## 8. Open Questions (Accepted)

- how to estimate “~15 minutes” of audio from text
- how buffering logic should behave under slow TTS
- how much audio buffering is sufficient
- how progress state should be persisted locally
- how mid-playback TTS failures are surfaced to the user

These are intentionally unresolved.
