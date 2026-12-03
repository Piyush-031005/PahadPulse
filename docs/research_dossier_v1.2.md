# PahadPulse: Voice-First Community Road Incident Intelligence for Himalayan Roads

**Document Type:** Research Dossier | Literature Review | Project Blueprint  
**Version:** 1.2 (Supervisor-Ready Freeze; incorporates v1.1 + 6 final refinements + locked v1.3 engineering decisions)  
**Date:** December 2026  
**Status:** Proposed System (pre-implementation freeze; all pilot counts are targets, not collected results)  
**Pilot Region:** One Uttarakhand road corridor (Pithoragarh region, finalized after Gate A field validation)

---

## 1. Executive Summary and Verdict

**What PahadPulse Is.** A voice-first community road-incident platform enabling taxi drivers and local transport operators on Himalayan corridors to report road events (debris, landslide, blockage, partial blockage, clearance) in Hindi and Kumaoni-influenced speech. PahadPulse converts informal reports into structured, road-segment-matched, provenance-labelled records, groups duplicates and flags potentially reused media, cross-checks official portals, routes uncertain or conflicting reports to a human reviewer, and generates forwardable Hindi/English incident cards carrying explicit source, age, and verification status.

**What PahadPulse Is Not.** It is not a disaster-alert system, an official road-closure portal, a landslide predictor, or a turn-by-turn navigation app. It never labels an unreported road as "safe," never predicts reopening times (ETAs), and never presents community or human-reviewed reports as official government confirmation.

### Informal Chat Flow vs. PahadPulse Structured Flow

| Today (Scattered Informal Flow) | With PahadPulse (Structured Provenance Flow) |
| :--- | :--- |
| Voice note in group: *"aage malba aa gaya hai"* | Structured record: `incident = debris/blockage`, `segment = candidate list + confidence`, `reporter_type`, `event_time`, `received_time` |
| Same incident forwarded across 5 groups | Single incident group with independent report count and first/latest timestamps |
| Old clip re-forwarded as breaking news | Perceptual-hash (`pHash`) reused-media flag routed to reviewer; no automated verdict |
| *"Road khul gayi"* buried in chat scroll | `clearance_reported` event logged in per-segment immutable timeline |
| Source and report age unknown | Source category, report age, official-check timestamp, and safety disclaimer on every card |

### Verdict: CONTINUE with Narrow, Measurable Scope

The broad "disaster intelligence" concept (unlabelled CNN landslide prediction, real-time satellite feeds, 3D terrain maps, IoT sensors, route-risk scores) is too large and insufficiently distinct. The narrow form—**converting informal voice-based community road reports into structured, segment-matched, provenance-tagged records**—remains strongly defensible because of:
1. A measurable ML/NLP core (dialect ASR, structured extraction, segment matching with abstention, duplicate clustering).
2. A genuine combination gap: voice-first Pahari/Hindi driver reports + road-segment matching + provenance tracking + human review.
3. Direct regional access in Uttarakhand for ethical data collection and operator validation.

---

## 2. The Problem, Grounded in Evidence

### 2.1 Regional & Monsoon Context
- **ISRO / NRSC Landslide Atlas of India (1998–2022) [A]:** Maps ~80,000 landslides across 17 states and 2 Union Territories; Uttarakhand recorded **11,219** landslide events (second-highest nationwide after Mizoram's 12,385), with Rudraprayag and Tehri Garhwal ranking highest in risk exposure.
- **NH-7 Rishikesh–Joshimath Corridor Study (NHESS) [A]:** Documents >300 rainfall-triggered landslides along the ~250 km corridor after intense September–October 2022 precipitation, driven by slope gradient, rainfall, lithology, and road widening.
- **Seasonal 2026 Reporting Pattern [C]:** Monsoon wires and travel aggregators (e.g., Char Dham suspensions and debris blockages in July 2026) show officials issuing provisional clearance windows (e.g., 3–4 hours) that subsequently circulate informally as screenshots, forwarded clips, and voice notes. *(Note: Secondary aggregator closure counts such as `1,393` vs. `2,013` [34] are unverified against primary PWD logs and are excluded from formal claims.)*

### 2.2 Decision-Gap Hypotheses (Tested in Gate A, Days 1–4)

| # | Hypothesis | Gate A Field Test | Prior Evidence |
| :--- | :--- | :--- | :--- |
| **H1** | Informal driver/operator reports lack structure (missing exact time, segment, and source). | Review historical/consented messages & interview 10–15 drivers. | Voice-forum research highlights difficulty extracting metadata from raw audio [13]. |
| **H2** | The same incident circulates repeatedly, and old media is re-forwarded. | Check repeat/stale patterns during operator interviews & historical logs. | WhatsApp tiplines observe high viral repetition [14]; social landslide pipelines require explicit dedupe [1]. |
| **H3** | Official and informal updates diverge in timing or local road coverage. | Compare PWD/USDMA portal updates with local corridor knowledge. | Waze detected incidents earlier than official feeds in US benchmarks [7]. |
| **H4** | Operators will forward a structured Hindi/English card if it fits WhatsApp habits. | Show mock incident cards to 10–15 drivers and ask what they would forward. | Fact-check tiplines succeed by matching native messaging habits [14][15]. |

### 2.3 Target Users
- **Primary Contributors:** Taxi drivers, commercial operators, and local transport coordinators who traverse hill corridors daily.
- **Human Reviewers:** Trained student volunteers or local coordinators (never impersonating government officials).
- **End Consumers:** Local residents and travellers receiving forwarded PahadPulse cards inside existing WhatsApp groups (zero app-install burden for travellers).

---

## 3. Existing Systems: India and Abroad

### 3.1 India: Official, Semi-Official, and Informal Landscape

| System | Verified Capabilities | Potential Gap (Verify in Gate A) |
| :--- | :--- | :--- |
| **Uttarakhand PWD (`pwduk.in`) & USDMA (`usdma.uk.gov.in`) [35]** | PWD hosts Real Time Road Closure Reports, MIS Dashboards, and SRMD Daily Reports (slip/landslide zones, JCB deployment, expected clearance times). USDMA coordinates SEOC Helpline (`1070`) and disaster status reports. | Not built to ingest informal driver voice notes, disambiguate local Pahari landmarks, or expose provenance across conflicting community reports. |
| **NDMA SACHET (`sachet.ndma.gov.in`) [35]** | CAP-based geo-targeted multi-hazard early warnings (integrating USDMA + IMD) in 12 languages via SMS, cell broadcast, web, and mobile app. | Area/district-level hazard alerts; does not track specific road-segment blockage/clearance states from driver reports. |
| **Yatra Control Rooms / DDMO** | Real-time monitoring and suspension notices during pilgrimage seasons [33]. | Focused primarily on pilgrimage routes rather than non-Yatra hill corridors (e.g., Pithoragarh feeder roads). |
| **BRO Social Media** | Clearance updates on strategic roads. | Unstructured English posts; not mapped to local landmarks or Hindi/Kumaoni aliases. |
| **Third-Party Aggregators [34]** | Daily compilation pages built from news/official lines. | Secondary synthesis; no community voice ingestion or provenance audit. |
| **WhatsApp Groups & Calls** | Fast, hyper-local, trusted socially. | Unstructured, unsearchable, duplicated, undated, and unverified. |

### 3.2 Precedent Synthesis (India & Global)
- **India Voice Forums & Tiplines:** CGNet Swara [10][11] and Gram Vaani / Mobile Vaani [12][13] prove low-literacy rural voice participation works at scale; Meedan Check and MCA Deepfakes Analysis Unit [14][15][16][17] validate WhatsApp-native intake and multilingual duplicate claim matching.
- **Global Crowdsourced Incident & Landslide Systems:** Waze for Cities evaluations [7][8][9] quantify both early-detection value (43.2% crash/congestion coverage) and risks (location discrepancies, demographic reporting bias, trustworthiness limits). BGS/EMSC/QCRI [2] achieves 76% precision on social-media landslide image filtering; NASA Landslide Reporter [3] and Nepal initiatives (Pahiro Alert, Barhabise FbA, Sindhupalchok LEWS, Landslide EVO) [26][27][28][29] demonstrate institutional acceptance of community reporting in Himalayan terrain.

---

## 4. Literature Review & Novelty Claim

### 4.1 Evidence Grading Key
- **Grade A:** Peer-reviewed journal/conference/workshop paper or official technical/government report.
- **Grade B:** Preprint or manuscript not yet confirmed as peer-reviewed.
- **Grade C:** News article, NGO brief, summary page, abstract, or secondary aggregator (context only; never cite for key quantitative claims).

### 4.2 Module-to-Literature Mapping
- **Social Media & Landslide Detection:** ICWE 2022 [1] (dedupe, classifier, geolocation), BGS/EMSC/QCRI *IJDRR* 2022 [2] (76% precision on image streams), NASA Landslide Reporter *PLOS ONE* 2019 [3], Crowd4SDG [4], Twitter flood geoparsing *ISPRS Annals* 2026 [5], geotechnical crowdsourcing *ISGSR* 2025 [6].
- **Trust, Bias & Location Gaps:** Amin-Naseri et al. *TRR* 2018 [7], Praharaj et al. [8] (90.5% trustworthiness model accuracy; reporting bias documentation), Volpe/FRA Waze rail study [9].
- **Voice Platforms & Tiplines:** CGNet Swara [10][11], voice-survey chapter [12], Gram Vaani audio metadata extraction [13], Indian election WhatsApp tipline [14], Shahi & Hale 2025 [15], multilingual claim matching *ACL-IJCNLP* 2021 [16], MCA DAU [17].
- **Hindi & Pahari ASR:**
  - **Vistaar (Interspeech 2023) [18] [A]:** 59 benchmarks across 12 languages; IndicWhisper achieves lowest WER on **39/59** benchmarks and **13.6% average Hindi WER** (lowest on 6 of 7 Hindi datasets, ranging from 7.6% on IndicTTS to 26.8% on noisy rural Gramvaani speech).
  - **Dhasmana, Srivastava, & Chiang — *Dialect Matters* (VarDial / arXiv 2026) [19] [A/B]:** Fine-tuned w2v-BERT on Garhwali reaches **49.3% WER** (vs. **50.4%** baseline IndicWav2Vec-Hindi on corpus test speech) and converts **22.9%** of non-Hindi words into standard Hindi due to pre-training bias. *(Secondary figures such as Kumaoni 0.60 / Garhwali 0.82 remain flagged until direct PDF table check.)*
  - **Seeds Before Objectives (arXiv 2026) [20] [B]:** Multi-seed VAANI Garhwali benchmark; shows single-run gains fail to replicate, complex objectives underperform plain CTC across seeds, **w2v-BERT 2.0 + CTC achieves 47.0% 5-seed mean WER**, and speed augmentation gives consistent improvements.
  - **Vividh-ASR [21] [B] & Region-Specific Data [22] [B]:** Noise/complexity tiers and regional data impact.
- **Duration Modelling (Tier 3 / Offline Research Only):** Yunnan mountain-road survival forest + Kaplan-Meier [23], Grigorev et al. review [24], USGS road-obstruction probability [25].

### 4.3 Honest Novelty Claim
To our knowledge, no prior system combines **(1) voice-first Hindi/Pahari road-incident reporting from Himalayan transport operators, (2) structured incident/landmark extraction under dialect ASR noise, (3) gazetteer-backed road-segment matching with abstention and 1-tap clarification, (4) duplicate/reused-media clustering, and (5) decoupled condition/verification provenance cards.**

---

## 5. System Architecture & Safety Engineering

### 5.1 Seven-Layer Pipeline (With Always-On Evaluation Harness)
1. **Input Channels:** Offline-first PWA (`React + TypeScript + Vite + Tailwind + Service Worker + idb`) as primary MVP intake; optional WhatsApp Business Cloud API & IVR/missed-call adapters in Tier 3.
2. **Ingestion & Consent:** FastAPI (`POST /reports`), explicit Hindi consent capture, `client_report_id` idempotency, separate `event_time` and `received_time`, FFmpeg 16 kHz mono WAV normalization, separated encrypted PII vault (`data/raw_vault/`).
3. **Speech & Language:** 3 initial ASR baselines (`IndicWhisper`, `Whisper`, `IndicConformer`; conditional `w2v-BERT 2.0` fine-tuning only if data/compute permit); rule + gazetteer extraction; TF-IDF/LogReg & transformer classifiers; schema-validated LLM fallback (only if it beats rules).
4. **Matching & Similarity:** Fuzzy gazetteer + transliteration segment matcher returning Top-k candidates with abstention (`UNRESOLVED`) + fixed-template 1–2 tap clarification questions; text + time + segment duplicate grouping; image `pHash` + EXIF check (missing EXIF proves nothing).
5. **Evidence & Trust (v1 Revision — No Numeric User Score):** Transparent per-report evidence list: independent report count, corroboration status, reviewer confirmation, and recency. Coverage-bias warnings on sparse corridors.
6. **Segment State & Review:** Immutable per-segment event timeline, decoupled state reducer, human reviewer dashboard with audit log.
7. **Output:** Forwardable Hindi/English incident card (text + PNG), segment view, explicit age/source/official-check timestamp, and mandatory safety disclaimer.

### 5.2 Fixed Section 6.1: Decoupled Road-Status State Machine (Refinement #1)

Instead of mixing `REVIEWED` and `CLEARANCE REPORTED` in one sequential list, each road segment maintains **two independent fields plus a conflict flag**:

| Field | Allowed Values | Transition Triggers |
| :--- | :--- | :--- |
| **`road_condition`** | `no_reports_found` *(never displayed as "safe")*, `blocked`, `partially_blocked`, `clearance_reported`, `stale` | Community or official report matched above confidence threshold sets `blocked`, `partially_blocked`, or `clearance_reported`. Absence of new events past the configurable freshness window transitions to `stale` while retaining full history. |
| **`verification_status`** | `unreviewed`, `reviewed`, `official_source_found` | Default `unreviewed`. Human reviewer sets `reviewed` (never changes `road_condition` by itself and never implies government confirmation). Official portal match sets `official_source_found` with source URL and retrieval timestamp. |
| **`conflict_flag`** | `false`, `true` | Set `true` when incoming reports or official sources disagree (both viewpoints preserved and escalated to reviewer queue). |

### 5.3 Offline-First Sync Reliability (3-Mechanism Design)
Browser Background Sync is inconsistent across low-end Android devices; therefore the PWA implements all three:
1. Immediate IndexedDB (`idb`) save on submit.
2. Automatic retry when browser `online` connectivity returns.
3. Automatic retry whenever the user reopens the app.

Visible user states: **`Saved locally`** → **`Waiting to sync`** → **`Submitted to server`** → **`Waiting for review`**.

### 5.4 Security, Privacy & Deletion Policy
- Encrypt raw audio and phone identifiers at rest; enforce HTTPS in transit.
- Keep phone identifiers (`pii_vault`) strictly isolated from public incident records.
- Restrict reviewer dashboard access; log every review action immutably.
- Define raw-audio retention period and support user consent withdrawal/deletion.
- Never commit raw audio, phone numbers, or PII databases to Git (`.gitignore` is a guardrail, not encryption).

---

## 6. Dataset Plan, Ground Truth & Research Protocol

### 6.1 Orthogonal Dataset Matrix (Refinement #3)
The pilot target of **350 samples** (expanding to 500–1,000 if resources permit) is structured as an orthogonal matrix rather than overlapping categories. Every record carries independent metadata fields:

| Metadata Field | Allowed Values | Purpose |
| :--- | :--- | :--- |
| `input_type` | `audio`, `text` | Separates ASR-dependent vs. text-only pipeline evaluation. |
| `language` | `hindi`, `kumaoni_influenced`, `mixed` | Enables per-variety error breakdown. |
| `incident_type` | `blocked`, `partially_blocked`, `debris`, `clearance_reported`, `other`, `none` | Balanced classification & extraction evaluation. |
| `noise_level` | `clean`, `moderate_road`, `high_noise` | Aligns with Vividh-ASR robustness tiers [21]. |
| `recording_type` | `real`, `scripted` | **Strictly separated:** scripted scenario audio never mixes into real evaluation metrics. |

### 6.2 Split Discipline (No Premature Test Freeze)
- **`development/`:** Debugging and iterative rule/model refinement (initial 50–100 samples belong here).
- **`validation/`:** Model, prompt, and abstention-threshold selection.
- **`final_test/`:** Frozen and untouched **only after** sufficient real/annotated data is collected. Strict speaker-wise and incident-wise separation across all splits.

### 6.3 Location-Matching Ground Truth Protocol (Refinement #4)
- Two local annotators familiar with the corridor independently assign each report to a `segment_id` (or `UNRESOLVED`) using the report and the curated road gazetteer (`corridor_segments.json` + `landmark_aliases.csv`).
- A third adjudicator resolves all disagreements; inter-annotator agreement (Cohen's kappa for classes/segments; span F1 for extracted phrases) is reported.
- **Metrics:** **Top-1 accuracy**, **Top-k accuracy**, **abstention rate**, and risk-coverage curves.

### 6.4 Research Questions & Offline Ablation Rule
- **RQ1:** 3-baseline ASR comparison (`IndicWhisper`, `Whisper`, `IndicConformer`; conditional `w2v-BERT 2.0`) on Hindi, Kumaoni-influenced, and mixed road speech across noise tiers, measuring both WER/CER and downstream field-extraction accuracy.
- **RQ2:** Rules+gazetteer vs. Multilingual NER vs. schema-bound LLM fallback (tracking hallucination rate & schema validity).
- **RQ3:** Fuzzy gazetteer vs. embedding retrieval for segment matching + 1-tap clarification lift.
- **RQ4:** Text-only vs. text+time+segment+`pHash` duplicate grouping (tracking false-merge rate).
- **RQ5:** 10–15 driver & 2–3 reviewer usability study comparing existing WhatsApp workflow vs. PahadPulse.
- **6-Variant Ablation:** Run on the frozen test set (Full, No dialect adaptation, No clarification, No dedupe, **No human review [strictly offline simulation—never live]** , No segment matching), paired with a 20-worst-failure error taxonomy.

---

## 7. Bol Jeevika Integration Audit (Refinement #5)

Bol Jeevika is audited **before** any integration code (`docs/bol_jeevika_audit.md`) across repository, licence, frontend/backend stack, audio capture, ASR coverage, APIs, and privacy rules. Three mutually exclusive outcomes branch from one audit decision:

```mermaid
flowchart TD
    A["Bol Jeevika Codebase Audit<br/>(Repo, Licence, Audio, ASR, API, Privacy)"] --> B{"Audit Result:<br/>What fits PahadPulse?"}
    B -->|"Modular, licensed, compatible stack & privacy"| C["Outcome 1:<br/>Reuse full voice interface<br/>(Wrap with adapter; PahadPulse adds road intelligence)"]
    B -->|"Only audio capture / STT reusable"| D["Outcome 2:<br/>Reuse capture & transcription only<br/>(Build new PahadPulse backend & PWA/dashboard)"]
    B -->|"Licence, privacy, or architecture blocks reuse"| E["Outcome 3:<br/>Build separate PahadPulse voice layer<br/>(Use Bol Jeevika as reference only)"]
```

---

## 8. Pilot Corridor Selection Criteria (Day 1 Deliverable)

The Day 3 gazetteer will select **one Uttarakhand corridor (Pithoragarh region)** meeting all four Gate A criteria:
1. **Documented Recurring Disruptions:** Historical monsoon debris/landslide sensitivity with frequent driver-group chatter.
2. **Active Commercial Transport Network:** Accessible taxi/jeep stands and local coordinators (10–15 reachable participants).
3. **Landmark Ambiguity Richness:** Multiple named bridges, temples, villages, and turns suitable for testing disambiguation and Hindi/Kumaoni aliases.
4. **Manageable Segment Count:** End-to-end corridor geometry extractable from OpenStreetMap into clean, verifiable `segment_id`s within Day 3.

---

## 9. References & Verification Status

*(Grades: **[A]** peer-reviewed or official report; **[B]** preprint; **[C]** news, NGO, summary, or aggregator — never cite [C] for key quantitative claims.)*

- **[1] [A]** Real-time system for detecting landslide reports on social media using AI. *ICWE 2022*. `arXiv:2202.07475`
- **[2] [A]** Pennington C.V.L., Bossu R., Ofli F., Imran M., Qazi U., Roch J., Banks V.J. *A near-real-time global landslide incident reporting tool demonstrator using social media and artificial intelligence*. *International Journal of Disaster Risk Reduction*, 2022. *(Upgraded from [C] DRR summary after primary paper verification; 76% = image-classifier precision.)*
- **[3] [A]** Juang C.S. et al. Using citizen science to expand the global catalog of landslides and debris flows (NASA Landslide Reporter). *PLOS ONE*, 2019. `doi:10.1371/journal.pone.0218657`
- **[4] [B]** Analyzing social media with crowdsourcing in Crowd4SDG. `arXiv:2208.02689`
- **[5] [A]** Twitter-based flood damage mapping using text classification and geoparsing techniques. *ISPRS Annals* X-4-W8-2025 (2026).
- **[6] [A]** Crowd-sourced data for appraising geotechnical safety and risk. *ISGSR 2025*, P018.
- **[7] [A]** Amin-Naseri M. et al. Evaluating reliability, coverage, and added value of Waze traffic reports. *TRR* 2672(43), 2018.
- **[8] [B]** Praharaj S. et al. Assessing trustworthiness of crowdsourced flood reports using Waze data (Norfolk, VA). NSF PAR `10291591`.
- **[9] [A]** Jacobini F.B., Ngamdung T. Evaluating crowdsourced data from Waze for rail safety. *FRA Report RR 22-02*, 2022.
- **[10] [A]** Mudliar P., Donner J., Thies W. Emergent practices around CGNet Swara. *ICTD 2012*.
- **[11] [A]** D'Silva K. et al. Mobile application for interactive voice forums in rural India. Microsoft Research.
- **[12] [A]** Voice-based services for low-literate and low-connectivity users. *Springer*.
- **[13] [A]** Gram Vaani voice-forum audio metadata extraction tools. *ACM*. `doi:10.1145/3506469.3506473`
- **[14] [A]** Kazemi A. et al. Tiplines to combat misinformation on encrypted platforms. *HKS Misinformation Review* / `arXiv:2106.04726`.
- **[15] [B]** Shahi G.K., Hale S.A. WhatsApp tiplines and multilingual claims (2021 Indian Assembly Elections). `arXiv:2507.16298`.
- **[16] [A]** Claim matching beyond English to scale global fact-checking. *ACL-IJCNLP 2021*. `arXiv:2106.00853`.
- **[17] [C]** Meta & MCA Deepfakes Analysis Unit WhatsApp helpline, Feb 2024.
- **[18] [A]** AI4Bharat. *Vistaar: Diverse Benchmarks and Training Sets for Indian Language ASR*. *Interspeech 2023*. `arXiv:2305.15386`. *(Verified: 59 benchmarks, 12 languages; IndicWhisper lowest WER on 39/59 overall, 13.6% avg Hindi WER across 7 datasets.)*
- **[19] [A/B]** Dhasmana A., Srivastava A., Chiang D. *Dialect Matters: Cross-Lingual ASR Transfer for Low-Resource Indic Language Varieties*. *VarDial 2026* / `arXiv:2601.04373`. *(Verified: 49.3% w2v-BERT Garhwali WER; 50.4% Hindi baseline; 22.9% non-Hindi-to-Hindi word conversion.)*
- **[20] [B]** *Seeds Before Objectives: Rethinking Evaluation for Low-Resource Garhwali ASR*. `arXiv:2608.10670` (2026). *(Verified: 5-seed VAANI benchmark; w2v-BERT 2.0 + CTC achieves 47.0% mean WER; speed augmentation improves consistency.)*
- **[21] [B]** *Vividh-ASR*: complexity-tiered benchmark for robust Indic ASR. `arXiv:2605.13087` (2026).
- **[22] [B]** Impact of region-specific data on Indic ASR. `arXiv:2606.09345` (2026).
- **[23] [A]** Yunnan geohazard accident duration prediction (Kaplan-Meier + RSF). *Sustainability* 14(19):12429, 2022.
- **[24] [A]** Grigorev A. et al. Traffic incident duration prediction: systematic review.
- **[25] [A]** Wilson B., Allstadt K.E., Thompson E.M. Near-real-time road obstruction probability. *Earthquake Spectra* 37(4), 2021.
- **[26] [C]** Landslide EVO abstract, EGU/AGU 2019.
- **[27] [C]** Plan International Nepal — Pahiro Alert.
- **[28] [C]** Barhabise Forecast-based Action, PreventionWeb.
- **[29] [C]** Sindhupalchok LEWS, *The Himalayan Times*.
- **[30] [B]** Thapa N., Sharma S. Nepal GIS-MCDA citizen science preprint.
- **[31] [A]** AI-driven rapid landslide mapping following the 2024 event. *NHESS* 25, 2371 (2025).
- **[32] [A]** Catani F. Deep learning earthquake-triggered landslides. *National Science Review* 12, nwaf282 (2025).
- **[33] [C]** Char Dham July 2026 landslide news reports (context only).
- **[34] [C]** Secondary road-status aggregator pages (excluded from formal statistics).
- **[35] [A/Official]** Official portals verified: UK PWD (`pwduk.in` — Real Time Road Closure Reports, MIS Dashboards, SRMD Daily Reports), USDMA (`usdma.uk.gov.in`, SEOC 1070), NDMA SACHET (`sachet.ndma.gov.in`).
- **[36] [A]** ISRO / NRSC *Landslide Atlas of India (1998–2022)* (~80,000 landslides; 11,219 in Uttarakhand) & NHESS Rishikesh–Joshimath NH-7 study (>300 landslides).
- **[37] [Model Card]** AI4Bharat *IndicConformer* (hybrid CTC-RNNT Conformer, 22 scheduled Indian languages, MIT License; does not natively include Kumaoni).
