# Task List — Executable Next Steps

This file tracks concrete work only.
It is expected to evolve.

---

## ✅ Completed

- define project scope
- lock single-user assumptions
- clarify EPUB ingestion model
- clarify audio persistence semantics
- write master plan
- write implementation plan

---

## ⏭️ Next (Highest Priority)

### Conceptual
- [ ] reread master-plan.md and confirm no over-commitment
- [ ] confirm non-goals remain acceptable

### Technical Exploration (No Production Code)
- [ ] define text-position data model (chapter / paragraph indexing)
- [ ] decide how to approximate “~15 minutes” from text
- [ ] write pseudo-code for incremental generation loop

---

## 🧪 Prototype Tasks (Phase 1)

- [ ] create new repo skeleton
- [ ] EPUB parser producing paragraph list
- [ ] persistent audio storage per paragraph
- [ ] mock or real TTS generator
- [ ] playback loop with buffer-ahead generation
- [ ] validate uninterrupted ~30-minute session

---

## 🚫 Explicitly Deferred

- user accounts
- multi-user concurrency
- ingestion permissions
- offline mode
- recomputation logic
- monetization
- translation pipeline
