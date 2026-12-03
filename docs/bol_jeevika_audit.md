# Day 2 — Bol Jeevika Integration Audit Report

**Audit Date:** December 2026  
**Source Inspected:** `Bol-Jeevika_final.pdf` (Smart India Hackathon 2026 deck — PS ID `SIH26097`, Team `XANDERS`, Team ID `158366`: *"AI-Driven Voice Assistant for Livelihood Mapping and NSQF-Aligned Skilling Recommendations for SC Communities under GIA component of PM-AJAY"*)  
**Audit Verdict:** **Outcome 3 — Build a separate PahadPulse voice layer (use Bol Jeevika as an architectural & design reference only).**

---

## 1. Audit Summary Across Required Sections

| Audit Section | Findings from Inspection | Impact on PahadPulse |
| :--- | :--- | :--- |
| **Repository and licence** | No reusable production repository or open-source software licence was provided for inspection; the inspected artifact is a 6-slide SIH 2026 design and architecture proposal. | Cannot claim code-level reuse or bundle Bol Jeevika modules into PahadPulse. |
| **Frontend and backend** | Proposed stack in deck: Missed-call IVR (Twilio), WhatsApp voice notes, React + Leaflet officer dashboard, FastAPI gateway, Redis dialogue state, PostgreSQL + PostGIS. | Matches PahadPulse's FastAPI + React orientation conceptually, but no implemented frontend/backend components exist to import directly. |
| **Voice capture** | Designed around live Twilio IVR callbacks and WhatsApp voice notes, with Vosk mentioned as an offline fallback concept. Does not specify an offline-first IndexedDB PWA upload queue for zero-network mountain corridors. | PahadPulse must build its own offline-first PWA capture (`React + TS + Vite + idb`) with immediate local save, reconnect retry, and reopen retry. |
| **ASR model and languages** | Proposes Bhashini APIs (36 scheduled/portal languages) as primary, AI4Bharat models (`IndicASR` / LoRA on `IndicConformer`, VAANI dialect data), and fallbacks (`Sarvam ASR`, `Whisper`, `Vosk`). Tier-B roadmap explicitly identifies **Kumaoni** and **Garhwali** via light adapter fine-tuning. | Validates PahadPulse's ASR candidate choices (`IndicWhisper`, `Whisper`, `IndicConformer`) and confirms Kumaoni/Garhwali lie outside Tier-A standard language APIs. |
| **API availability** | No live endpoints, OpenAPI specs, or callable local functions exist in the inspected artifact (conceptual `FastAPI + Uvicorn` and MIS REST APIs only). | No adapter wrapping possible; PahadPulse defines its own clean FastAPI endpoints (`POST /reports`, `GET /segments`, etc.). |
| **Authentication and privacy** | Deck specifies DPDP-aligned recorded consent, encryption, and role-based access, plus a consent-based dialect data loop. No concrete implementation or key-management code exists to audit. | PahadPulse implements its own separated `pii_vault`, encryption-at-rest, retention period, and deletion/withdrawal workflow from Day 5. |
| **Reusable as is** | **Code:** None. **Design patterns:** Repeat-back confirmation, low-confidence human escalation, DPDP consent framing, and Tier-A/B/C dialect scoping. | Reuse concepts and UX patterns only; zero code dependencies imported. |
| **Needs modification** | All voice-intake assumptions (Twilio IVR + live WhatsApp) must be replaced for PahadPulse MVP with an **offline-first PWA** suited to dead-zone mountain roads. | WhatsApp Business API and IVR/missed-call fallback stay strictly in Tier 3 (post-validation). |
| **Build separately** | Complete PahadPulse stack: offline PWA capture, FFmpeg normalization, 3-baseline ASR wrapper, road-incident extraction, gazetteer matching + abstention, duplicate clustering, decoupled segment state machine, reviewer dashboard, and shareable incident cards. | Keeps PahadPulse self-contained, reproducible, and free of external project dependencies. |

---

## 2. Decision Diagram Resolution (Outcome 3 Locked)

Following Section 7 of `docs/research_dossier_v1.2.md`:

- **Outcome 1 (Reuse full voice interface):** Rejected — no modular, licensed, implemented codebase exists to wrap.
- **Outcome 2 (Reuse audio capture & transcription only):** Rejected — capture/STT exists only as a slide-level design, and live IVR/WhatsApp does not satisfy PahadPulse's offline-first PWA requirement.
- **Outcome 3 (Selected):** **Build a separate PahadPulse voice layer and use Bol Jeevika as a reference only.**

---

## 3. Useful Ideas Borrowed as Design References (No Code Dependency)

1. **Repeat-Back / Confirmation Loop:** Bol Jeevika proposes short repeat-back confirmation for noisy dialect speech; PahadPulse adapts this as fixed-template **1–2 tap location/direction clarification** with explicit `Not sure / Skip`.
2. **Confidence-Based Human Handoff:** Bol Jeevika routes low-confidence profiles to a human facilitator; PahadPulse routes low-confidence segment matches, conflicts, and reused-media flags to the human reviewer queue.
3. **Consent-Driven Dialect Loop:** Keeping consent recorded explicitly in local language before storing audio for model evaluation.
4. **Reference Pointers to Check Later (If Needed for Related Work):** Slide 6 notes *VAANI* (`arXiv:2603.28714`), *FormBharo* (`arXiv:2608.06027`), and *Avaaj Otalo* (CHI 2010)—treat as unverified leads until read directly if cited in PahadPulse papers.
