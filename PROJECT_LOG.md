# Project Log — Moving Quote AI

**Repository:** https://github.com/mauricekamkoum-stack/moving-video-ai  
**Team:** Konrad Sarba, Oliwer Miller, Maurice Segain Kamkoum Tangue (OMK Labs)

---

## Milestone 1 (M1) — Problem Validation and Customer Discovery
**Date:** October 2026 (Interview 2 recorded 11 October 2026)

### Summary of Work
* **Problem & Market Definition:** Identified the high time, travel, and scheduling cost of manual in-person moving surveys for small- and medium-sized moving companies in Luxembourg, using STATEC 2025 cross-border migration figures (24,985 arrivals and 17,141 international departures) as a demand indicator.
* **User & Customer Segmentation:** Separated paying customers (Luxembourg moving SMEs), primary operational users (moving company staff preparing quotes), and end users (households planning a move).
* **Customer & Domain Expert Interviews:**
  * Conducted Interview 1 with a recent apartment mover in Luxembourg, highlighting challenges in estimating box counts, forgotten cellar/storage items, and privacy expectations for room photos/videos.
  * Conducted Interview 2 with Jordan Samen (owner of a Luxembourg moving company, 11 October 2026), confirming that staff time and travel drive quote costs and that willingness to pay depends on saving staff time without increasing quotation errors.
* **Alternatives & Value Proposition:** Compared four existing alternatives (in-person visits, freelance estimators, manual web forms, and 3D scanning apps) and defined the value proposition for photo-based AI volume estimation with mandatory human review.

### Contributors
* **Konrad Sarba:** Problem definition and customer/segment validation (Points 1–2).
* **Oliwer Miller:** Customer interview and comparison of existing alternatives (Interview 1, Point 4).
* **Maurice Segain Kamkoum Tangue:** Domain expert interview, value proposition statement, and justification for using AI (Interview 2, Points 5–6).

---

## Milestone 2 (M2) — Technical Exploration, Experimentation, and MVP Plan
**Date:** 15 October 2026 (API pricing check & M2 baseline)

### Summary of Work
* **Candidate Approaches Compared:** Evaluated Approach A (existing AI vision API) versus Approach B (custom-trained computer-vision model) across output quality, unit cost, latency, data requirements, failure modes, and vendor lock-in. Selected Approach A using Python and the Google Gemini API.
* **Initial Repository Experiment:** Built and documented `experiment.py` inside `moving_quote_ai_without_venv`, testing sample images (`19199.jpg`, `19208.jpg`, `19209.jpg`) and outputting structured JSON inventories and cubic meter ($\text{m}^3$) volumes.
* **Identified Early Issues & Limitations:** Observed that `19209.jpg` included a laptop on a stand (flagging the need for prompt filtering of non-furniture items) and documented three core limitations: loss of 2D spatial scale, cross-photo double counting, and token/cost limits on large batches.
* **UI Wireframes & Cost Estimate:** Created initial UI sketches and calculated baseline API inference costs using `gemini-3.5-flash-lite` standard paid-tier pricing (checked 15 October 2026: $\$0.30$/1M input tokens, $\$2.50$/1M output tokens), estimating $\$0.00310$ per photo ($\$0.031$ for 10 photos).
* **MVP Roadmap & Repository Setup:** Established the public GitHub repository, initialized the 10-section `README.md` skeleton, configured `.gitignore` to keep API keys out of Git, and set a milestone plan from 23 October 2026 to 16 November 2026.

### Contributors
* **Konrad Sarba:** Candidate approaches comparison and initial Python repository experiment (Points 1–2).
* **Oliwer Miller:** Chosen approach write-up, initial UI/architecture sketches, and first API cost estimate (Points 3–5).
* **Maurice Segain Kamkoum Tangue:** Plan to MVP schedule and GitHub repository/documentation setup (Points 6–7).

---

## Milestone 3 (M3) — Working Web MVP, Architecture Diagram, and Demo
**Date:** November 2026 (Target MVP window: 10–16 November 2026)

### Summary of Work
* **Streamlit Web Application:** Built `app.py` inside `moving_quote_ai_final` with a drag-and-drop multi-photo uploader (capped at 10 photos: JPG, PNG, WEBP), progressive per-photo item and dimension display, grand total $\text{m}^3$ aggregation, and automatic saving to `experiment_results.json`.
* **Prompt Refinement & API Reliability:** Updated the hardcoded prompt to ignore non-furniture clutter (fixing the earlier laptop detection issue), enforced `response_mime_type='application/json'`, and implemented a 3-attempt retry and fallback loop between `gemini-3.8-flash` and `gemini-3.5-flash-lite` to handle `503` server demand spikes.
* **System Architecture & Setup Documentation:** Created the two-boundary system architecture diagram (`architecture.png` via Mermaid Live Editor) separating local execution/secrets management from the external Google Gemini API, and wrote step-by-step setup instructions (`setup_and_run_instructions.txt`).
* **Demo Video & Known Limitations:** Recorded and uploaded the demonstration video (`dig_tr_demo.mp4`) and documented known limitations (fallback model switching under load, double-counting across multiple photos, and the 10-photo upload cap for processing speed).

### Contributors
* **Konrad Sarba & Oliwer Miller:** Working GitHub MVP (`app.py`), setup instructions, and architecture diagram (Points 1–3).
* **Konrad Sarba:** Product demonstration video `dig_tr_demo.mp4` (Point 4).
* **Oliwer Miller:** Known bugs and limitations documentation (Point 5).

---

## Milestone 4 (M4) — Structured Evaluation and Privacy/Ethics Assessment
**Date:** November–December 2026

### Summary of Work
* **20-Case Evaluation:** Tested the application across 20 photo scenarios (`T01`–`T20`) covering single furniture items, cluttered rooms, awkward angles, occluded objects, and duplicate uploads, logging manual baseline counts, JSON outputs, and notes in an evaluation spreadsheet.
* **Quantitative & Failure Analysis:** Verified volume formula arithmetic ($\text{length} \times \text{width} \times \text{height} / 1,000,000$) in `T01` ($1.215\text{ m}^3 \rightarrow 1.22\text{ m}^3$) and `T02` ($0.2508\text{ m}^3 \rightarrow 0.25\text{ m}^3$). Documented concrete failure cases including omitted background furniture (`T01`) and duplicate photo double-counting (`T11` and `T17`, where 0 of 2 duplicate uploads were deduplicated).
* **Privacy, Risks, and Ethics Review:** Assessed personal data exposure in indoor photos, local JSON vs. Google API retention boundaries, participant consent rules, lighting/occlusion bias, and preliminary EU AI Act and GDPR obligations (confirming human review is required before issuing binding moving quotes).

### Contributors
* **Maurice Segain Kamkoum Tangue:** Milestone 4 deliverable (evaluation execution/analysis and privacy, risks, and ethics assessment).

---

## Milestone 5 (M5) — Final Report, Business Case, and Submission Package
**Date:** December 2026

### Summary of Work
* **Business Case & Financial Model:** Finalized the B2B commercial model targeting Luxembourg moving SMEs (30–50 active firms, targeting 10%–20%), priced at €15 per 8-photo quote with €0.50 total variable cost (€0.0228 Gemini API cost + €0.47 hosting/storage/QA), yielding a €14.50 contribution margin (96.7%), an 83-quote/month break-even volume on €1,200 fixed costs, €200 estimated CAC, and a 3-month / €50,000 rollout plan.
* **Final Report, Slides & Repository Package:** Merged all milestone findings, UI screenshots, evaluation tables, business case, compliance analysis, and team contribution records into the final report, presentation slides (PDF), `README.md`, and `PROJECT_LOG.md` for the `final-submission` release tag.

### Contributors
* **Konrad Sarba:** Final GitHub repository & `README.md`, report cover/problem/product/screenshots/architecture/business case sections, backup demo video, and final report assembly/upload.
* **Oliwer Miller:** AI tools documentation (Gemini API, Google Gemini, Mermaid Live Editor), limitations and known bugs section, and presentation slides (PDF).
* **Maurice Segain Kamkoum Tangue:** Privacy, risks, ethics, and evaluation sections in the final report.
* **All Members:** Individual reflections submitted separately on Moodle.