# Day 4 — Gate A Field Validation & Official-Source Protocol

**Objective:** Validate the problem, information gap, official portal coverage, and driver willingness on the **Pithoragarh – Dharchula – Tawaghat (NH-9)** corridor **before** writing Phase 1/2 production or ML code.

---

## 1. Driver & Operator Interview Guide (Target: 10–15 Drivers + 2–3 Coordinators)

Record only anonymized participant IDs (`DRV_01`, `DRV_02`, ...) after completing `docs/consent_forms/hindi_consent_script.md`.

### Core Questions (Aligned with Research Dossier Section 9.3)
1. **Current Info Sources:** *"रास्ते में मलबा, भूस्खलन या सड़क बंद होने की जानकारी अभी आप कहाँ से लेते हैं?"* (Where do you currently get road blockage/clearance updates?)
2. **Missing or Unreliable Details:** *"व्हाट्सएप ग्रुप या फोन कॉल से मिलने वाली जानकारी में सबसे ज़्यादा क्या कमी या भ्रम होता है?"* (Old clips forwarded again? Wrong bridge/place? No time/age? Clearance missed?)
3. **Official Portal Check:** *"क्या आप PWD या USDMA की वेबसाइट/हेल्पलाइन देखते हैं? क्या वह आपके रोज़ के सफ़र के लिए काफी है?"* (Is existing PWD/USDMA info sufficient and timely?)
4. **Voice Reporting Willingness:** *"अगर बिना टाइप किए सिर्फ़ 10 सेकंड का वॉइस मैसेज (या ऑफ़लाइन सेव होकर नेटवर्क आने पर जाने वाला लिंक) हो, तो क्या आप रिपोर्ट भेजेंगे? किस स्थिति में?"*
5. **Card Forwarding & Format Test (Show Mock Card):** *"अगर ऐसा हिंदी/अंग्रेज़ी कार्ड मिले जिसमें जगह, समय, स्रोत और 'सरकारी पुष्टि नहीं' साफ़ लिखा हो, तो क्या आप इसे अपने ड्राइवर ग्रुप में आगे भेजेंगे? इसमें और क्या होना चाहिए?"*
6. **Value Over WhatsApp:** *"आपके मौजूदा व्हाट्सएप ग्रुप के मुकाबले इसमें क्या अलग फायदा होना चाहिए, वरना आप इसे क्यों इस्तेमाल करेंगे?"*

### Gazetteer Field Verification Check (Day 3 Cross-Check)
Show/read the 7 segments and landmark aliases in `data/gazetteer/corridor_segments.json` and `landmark_aliases.csv` to 3–5 experienced route drivers:
- Which local bridge names or *pulia* / *mod* / landslide spots do drivers actually say out loud between **Pithoragarh, Ogla, Askot, Jauljibi, Baluwakot, Dharchula, Kulagad, and Tawaghat**?
- Which spots are most frequently confused when someone only says *"bridge ke paas"* or *"pulia ke paas"*?

---

## 2. Official-Source & Existing Workflow Audit Sheet (H1–H4)

Check official portals directly over multiple days/checks and log exact observations (never cite aggregator claims without primary confirmation).

| Portal / Channel | URL / Access | Date & Time Checked | Corridor Coverage (`UK_PTG_NH9_01`) | Update Lag / Freshness | Structured Segments & Landmarks? | Missing Capabilities / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UK PWD Road Closure / SRMD** | `https://pwduk.in` | *(log timestamp)* | | | | |
| **Uttarakhand USDMA / SEOC 1070** | `https://usdma.uk.gov.in` | *(log timestamp)* | | | | |
| **NDMA SACHET** | `https://sachet.ndma.gov.in` | *(log timestamp)* | | | | |
| **Consented/Historical Sample Messages** | Local groups / public advisories | *(log timestamp)* | | | | Check H1 (missing structure) & H2 (repeat/stale media) |

---

## 3. Gate A Decision Scorecard (Complete Before Phase 1 Heavy Build)

| Gate A Criterion | Evidence Collected | Pass? (`Yes / Partial / No`) |
| :--- | :--- | :--- |
| **1. Recurring information gap documented** (H1–H3 across interviews + portal check) | | |
| **2. Operators willing to submit/forward** (H4 mock card feedback from 10–15 drivers) | | |
| **3. Ethical data/consent route viable** (verbal/written Hindi consent feasible) | | |
| **4. Corridor gazetteer validated** (segments & local bridge/landmark aliases confirmed by drivers) | | |

### Gate A Outcome Rule
- **Continue:** Criteria 1–4 hold — proceed to Phase 1 (SQLite schema, eval harness, annotation guide, dev/val splits).
- **Pivot:** Public travellers do not engage, or voice fails, while taxi unions/coordinators want typed/button status tracking or a different corridor (e.g., Tanakpur–Swala–Pithoragarh).
- **Stop:** Official portals already provide timely, landmark-specific updates for the corridor, or ethical data collection is not viable.
