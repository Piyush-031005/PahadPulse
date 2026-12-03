# PahadPulse — Locked Project Plan & Engineering Rules (v1.3)

**Project:** Voice-First Community Road Incident Intelligence for Himalayan Roads  
**Repository:** https://github.com/Piyush-031005/PahadPulse  
**Pilot Region:** Pithoragarh region, Uttarakhand (final corridor subject to Gate A field validation)  
**Core Schedule:** 42 working days (~8.4 weeks) + up to 5 contingency days  

> This file is the canonical in-repo reference for locked architectural decisions, scope boundaries, safety rules, dataset hygiene, and Git workflow. If any task drifts from this file, update this plan intentionally with rationale before coding.

---

## 1. Locked Decisions

| Area | Decision | Notes |
| :--- | :--- | :--- |
| **Bol Jeevika** | Audit first | Reuse only after inspecting code, licence, architecture, and privacy handling (`docs/bol_jeevika_audit.md`). |
| **Primary Intake Channel** | Offline-first PWA | WhatsApp Business API is optional/Tier 3 and must not delay core research milestones. |
| **Frontend Stack** | React + TypeScript + Vite | Styled with Tailwind CSS; Service Worker + IndexedDB via `idb`. |
| **Backend & Storage** | Python + FastAPI + SQLite | Migrate to PostgreSQL + PostGIS only if concurrency, spatial load, or volume justifies it. |
| **Initial ASR Baselines** | IndicWhisper, Whisper, IndicConformer | Get 3 inference pipelines running first; fine-tuning `w2v-BERT 2.0` is conditional on data, licensing, and GPU access. |
| **Dataset Splits** | Development / Validation / Final Test | Keep speaker-wise and incident-wise separation. Do **not** freeze `final_test/` early on 50–100 dev samples. |
| **Timeline** | 42 working days + 5 contingency days | Gate A runs *before* major development (Days 1–4). |

---

## 2. Non-Negotiable Product & Safety Rules

1. **`no_reports_found` never means "road is safe."** Always display last-report age and a sparse-coverage note on quiet corridors.
2. **AI output and `reviewed` status are never official confirmation.** Keep `OFFICIAL`, `REPORTED`, `MODEL FLAG`, and `REVIEWED` strictly distinct.
3. **No predicted reopening ETAs.** Only show an official reopening estimate if directly sourced with URL and retrieval timestamp.
4. **Decoupled Segment State Machine:**
   - `road_condition`: `no_reports_found`, `blocked`, `partially_blocked`, `clearance_reported`, `stale`
   - `verification_status`: `unreviewed`, `reviewed`, `official_source_found`
   - `conflict_flag`: independent boolean/record flag when reports or sources disagree
5. **Separate Timestamps:** Always store `event_time` (stated/device time) separately from `received_time` (server receipt time).
6. **Evidence Signals Only (No Permanent User Trust Score in v1):** Show transparent per-report evidence: independent report count, corroboration status, reviewer confirmation, and recency.
7. **Privacy & Encryption:** Raw voice files and phone identifiers live in an encrypted, access-controlled PII vault separate from public incident records, with defined retention and deletion/withdrawal procedures. `.gitignore` alone is not encryption.
8. **Offline Sync Reliability:** Never rely solely on browser Background Sync. Support (1) immediate local save, (2) retry when connectivity returns, and (3) retry on app reopen, with explicit user states: `Saved locally` -> `Waiting to sync` -> `Submitted to server` -> `Waiting for review`.
9. **Offline-Only Human Review Ablation:** Never publish unreviewed model predictions to live users; run the "no human review" ablation strictly offline against the test set.

---

## 3. Three-Tier Scope

- **Tier 1 (Core MVP):** Offline-first voice/text PWA, 3 ASR inference wrappers (starting with Hindi baseline), rule+gazetteer extraction, road-segment matching with abstention & 1-tap clarification, duplicate grouping, decoupled state machine, human reviewer dashboard, Hindi/English shareable incident cards, per-segment history.
- **Tier 2 (Research Experiments):** 3-model ASR benchmark across Hindi / Kumaoni-influenced / mixed & noise tiers; Rules vs. NER vs. schema-constrained LLM; matching risk-coverage curves; duplicate feature evaluation; 6-variant ablation (with offline-only no-review simulation); 10–15 driver & 2–3 reviewer usability study.
- **Tier 3 (Future Scope — Post-Validation Only):** Live monsoon 2027 pilot, WhatsApp Business API integration, IVR/missed-call fallback, offline survival-analysis closure-duration study, contextual plausibility modelling.

---

## 4. Target MVP End-to-End Demonstration

Before adding extra features, the system must cleanly demonstrate:
1. Driver opens the PWA and records: *"Dharchula road par bridge ke paas malba aa gaya hai."*
2. System saves the recording locally (offline-safe), uploads idempotently, and transcribes the audio.
3. Extraction identifies incident type (`debris` / blockage), landmark (`bridge`), and direction/road (`Dharchula road`).
4. Because multiple bridges match, the PWA asks a fixed-template 1-tap clarification question (with `Not sure` / `Skip`).
5. Matcher resolves the road segment (or marks `UNRESOLVED`) and checks for potential duplicates.
6. Reviewer inspects original audio, transcript, extracted fields, evidence signals, and top-k candidates, then confirms/edits.
7. System generates a shareable Hindi/English incident card with source category, report age, verification status, official-check timestamp, and safety disclaimer.

---

## 5. Phase Summary (42 Working Days + 5 Contingency)

- **Phase 0 (Days 1–4) — Validation & Audit:** Dossier v1.2 freeze & reference verification (Day 1), Bol Jeevika audit (Day 2), pilot corridor & road gazetteer (Day 3), Hindi consent/ethics + initial driver interviews & official portal checks (Day 4) -> **Gate A**.
- **Phase 1 (Days 5–10) — Foundation:** SQLite schema & PII separation (Day 5), `eval/run_eval.py` harness (Day 6), orthogonal annotation guide & 2+1 gazetteer ground-truth rules (Day 7), VAANI check + `development/` & `validation/` seed data (Days 8–10).
- **Phase 2 (Days 11–20) — Core AI Pipeline:** `POST /reports` + FFmpeg + pHash/EXIF (Days 11–12), 3 ASR baselines (Days 13–14), rule+gazetteer extraction & classifier -> **Gate B** (Days 15–16), segment matcher + clarification (Days 17–18), duplicate grouping + evidence signals -> **Gate C** (Days 19–20).
- **Phase 3 (Days 21–28) — Product Surface:** Segment state reducer & timeline API (Days 21–22), offline-first PWA (Days 23–24), reviewer dashboard (Days 25–26), shareable incident cards & E2E demo -> **MVP Complete** (Days 27–28).
- **Phase 4 (Days 29–37) — Research Evaluation:** RQ1 ASR benchmark (Days 29–31), RQ2–RQ4 extraction/matching/dedupe experiments (Days 32–33), 6-variant ablation + 20-case error taxonomy (Days 34–35), usability study -> **Gate D** (Days 36–37).
- **Phase 5 (Days 38–42) — Finalization:** Optional integrations only if stable (Days 38–39), security/privacy review, de-identification, reproducible configs, technical report, final demo, Monsoon 2027 pilot design (Days 40–42).

---

## 6. Repository Structure

```text
E:\PahadPulse\
├── .gitignore
├── docs/
│   ├── PROJECT_PLAN.md
│   ├── research_dossier_v1.2.md
│   ├── bol_jeevika_audit.md
│   ├── annotation_guide.md
│   ├── consent_forms/
│   └── experiment_protocol.md
├── data/
│   ├── gazetteer/
│   ├── raw_vault/          # Git-ignored + encrypted PII/audio storage
│   ├── development/
│   ├── validation/
│   └── final_test/
├── backend/
├── ml/
├── eval/
└── frontend/
```

---

## 7. Git Commit Conventions

- Keep commits small, focused (1–2 files or one coherent task), and clearly descriptive in imperative mood (e.g., `docs: add locked v1.3 project plan and safety rules` or `chore: ignore raw audio vault, env files, and local artifacts`).
- Never commit raw audio recordings, phone numbers, `.env` secrets, or local SQLite databases containing PII.
- Commit history should remain clean, authentic, and strictly about the engineering/research changes made.
