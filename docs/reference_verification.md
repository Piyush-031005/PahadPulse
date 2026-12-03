# Day 1 Reference & Portal Verification Checklist

Status log of primary-source checks performed for `docs/research_dossier_v1.2.md`.

| Item | Claim / Source Checked | Verification Outcome | Action Taken in v1.2 |
| :--- | :--- | :--- | :--- |
| **Vistaar `[18]`** | `arXiv:2305.15386` (Interspeech 2023) | **Verified.** 59 benchmarks across 12 languages; IndicWhisper lowest WER on 39/59 overall and 6/7 Hindi benchmarks (13.6% avg Hindi WER; Gramvaani 26.8%). | Retained as Grade A with exact per-dataset context. |
| **Dialect Matters `[19]`** | Dhasmana, Srivastava, & Chiang (`arXiv:2601.04373`, VarDial 2026) | **Partially Verified.** Confirmed 49.3% Garhwali w2v-BERT WER, 50.4% Hindi baseline WER, and 22.9% non-Hindi-to-Hindi word conversion. Exact `0.60`/`0.82` Kumaoni/Garhwali table columns still need direct PDF inspection. | Retained verified figures; flagged `0.60`/`0.82` until direct table inspection. |
| **Seeds Before Objectives `[20]`** | `arXiv:2608.10670` (2026) | **Verified.** Confirmed 5-seed VAANI Garhwali benchmark, w2v-BERT 2.0 + CTC 47.0% mean WER, instability of complex objectives, and positive effect of speed augmentation. | Retained as Grade B preprint with exact 47.0% 5-seed mean WER. |
| **IndicConformer `[37]`** | AI4Bharat model card | **Verified.** Hybrid CTC-RNNT Conformer covering 22 scheduled Indian languages under MIT License; Kumaoni not natively covered. | Documented exact scope & MIT licence; no Kumaoni claim made. |
| **BGS/EMSC/QCRI `[2]`** | *Int. J. Disaster Risk Reduction* (2022), Pennington et al. | **Verified.** Primary peer-reviewed paper located; reported **76% is Precision** on social-media landslide image classification (not generic accuracy). | Upgraded from [C] DRR summary to [A] primary paper with exact "76% precision" phrasing. |
| **Official Portals `[35]`** | `pwduk.in`, `usdma.uk.gov.in`, `sachet.ndma.gov.in` | **Verified.** UK PWD offers Real Time Road Closure Reports, MIS Dashboards, and SRMD Daily Reports; USDMA runs SEOC 1070 & disaster road status; SACHET delivers CAP multi-hazard area alerts in 12 languages. | Updated Section 3.1 gap table with verified portal capabilities (to be field-tested in Gate A). |
| **ISRO Landslide Atlas & NH-7 `[36]`** | NRSC/ISRO (1998–2022) & NHESS NH-7 study | **Verified.** ~80,000 landslides across 17 states/2 UTs (11,219 in Uttarakhand); NHESS Rishikesh–Joshimath study covers >300 landslides. | Added explicitly to Section 2.1 and References `[36]`. |
| **Aggregator Closure Counts `[34]`** | `1,393` vs `2,013` PWD closures | **Unverified secondary aggregator figure.** | Excluded from formal claims in v1.2 until directly confirmed in `pwduk.in` MIS logs. |
