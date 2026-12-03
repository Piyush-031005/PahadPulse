# PahadPulse — Hindi & Audio-Recorded Consent Scripts (v1.0)

**Purpose:** Ethical, informed consent for participants on the Pithoragarh–Dharchula–Tawaghat pilot corridor.  
**Core Rule:** **Product participation (Part A)** and **research dataset release (Part B)** are strictly separated. A driver or operator may submit road reports without consenting to public research data sharing.

---

## Part A: Product Participation Consent (Hindi + English Reference)

> **Read aloud or display in Hindi before first report submission:**

**हिंदी पाठ (मुख्य सहमति):**  
"नमस्ते। **PahadPulse** एक सामुदायिक सड़क सूचना प्रणाली (पायलट प्रोजेक्ट) है। इसका उद्देश्य ड्राइवरों और स्थानीय लोगों से सड़क बंद होने, मलबा आने या सड़क खुलने की जानकारी को व्यवस्थित रूप में दिखाना है।  

कृपया ध्यान दें:
1. आपकी आवाज़ की रिकॉर्डिंग और फ़ोन नंबर अलग, सुरक्षित (encrypted) स्थान पर रखे जाएंगे और इन्हें सार्वजनिक रूप से साझा नहीं किया जाएगा।
2. यदि आप चाहें तो किसी भी समय अपनी आवाज़ या नंबर हटाने (delete) का अनुरोध कर सकते हैं — बिना किसी शुल्क या रोक के।
3. PahadPulse कोई सरकारी पोर्टल नहीं है और न ही यह सड़क के पूरी तरह सुरक्षित होने या खुलने का समय (ETA) बताता है।
4. रिपोर्ट को समझने और दोहराव रोकने के लिए सिस्टम और मानव समीक्षक (human reviewer) आपकी आवाज़ सुन सकते हैं।

क्या आप इस पायलट सेवा में अपनी सड़क रिपोर्ट साझा करने के लिए सहमत हैं?"

**English Summary (for ethics documentation):**
- Voluntary participation in the community road-reporting pilot.
- Audio recordings and phone identifiers are stored separately with encryption and access control, never published raw in public feeds.
- Defined retention window (e.g., raw audio retained for `[RETENTION_DAYS: 90]` days for review/debugging unless separately consented for research, or deleted earlier on withdrawal request).
- Explicit safety disclaimer: not an official government notice, never certifies road safety, never gives reopening ETAs.

---

## Part B: Separate Optional Research & Dataset Consent

> **Only ask AFTER Part A is accepted. Declining Part B must NOT prevent using PahadPulse.**

**हिंदी पाठ (वैकल्पिक शोध सहमति):**  
"क्या आप अलग से यह अनुमति भी देते हैं कि आपके द्वारा दी गई सड़क रिपोर्ट का **पहचान-रहित पाठ (de-identified text/transcript)** और (यदि आप अलग से चुनें तो) **आवाज़ का नमूना** पहाड़ी भाषाओं (हिंदी / कुमाऊँनी प्रभाव वाली बोली) की स्पीच तकनीक सुधारने के शोध में इस्तेमाल किया जा सके?  
- इसमें आपका नाम, फ़ोन नंबर या पहचान शामिल नहीं होगी।  
- आप 'केवल लिखित/पाठ शोध' चुन सकते हैं, 'आवाज़ + पाठ' चुन सकते हैं, या इसे पूरी तरह 'अस्वीकार (No)' कर सकते हैं।"

**Consent Options Recorded per Participant:**
- `consent_product`: `true` | `false`
- `consent_research_text`: `true` | `false`
- `consent_research_audio`: `true` | `false`
- `consent_mode`: `written` | `audio_recorded`
- `withdrawal_contact`: Project Coordinator / `piyushpunera107@gmail.com`

---

## Part C: 30-Second Audio-Recorded Verbal Consent Script (For Low-Literacy / Voice-First Contributors)

> **Record at start of session and store in `pii_vault` linked only via opaque `participant_id`:**

1. **Interviewer / App Prompt:**  
   *"तारीख [DATE], स्थान [STAND/CORRIDOR]। क्या आपने PahadPulse की जानकारी सुन ली है और अपनी मर्ज़ी से सड़क की स्थिति पर रिपोर्ट देने के लिए सहमत हैं? कृपया 'हाँ, मैं सहमत हूँ' कहें।"*
2. **Participant confirms:** *"हाँ, मैं सहमत हूँ..."*
3. **Optional Research Prompt:**  
   *"क्या आप बिना नाम और नंबर के इस रिपोर्ट को भाषा/शोध अध्ययन में उपयोग करने की अनुमति देते हैं? कृपया 'हाँ' या 'नहीं' बोलें।"*

---

## Data Retention & Withdrawal Protocol

| Rule | Operational Policy |
| :--- | :--- |
| **PII Separation** | Phone numbers, names, and raw voice recordings stay in `pii_vault` (encrypted at rest), separate from `reports` and `incident_events`. |
| **Retention Period** | Unconsented-for-research raw audio is purged after **90 days** (or immediately upon withdrawal). |
| **Withdrawal / Deletion** | Any participant can request deletion via phone/WhatsApp/in-person coordinator using their `participant_id` or phone lookup; audio and PII link are purged within **72 hours** and logged in deletion audit. |
| **Git / Public Release Rule** | Zero raw audio files, phone numbers, or speaker names may ever be committed to Git or included in public datasets. |
