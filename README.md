# Moving Quote AI — Volume Estimator

**Repository:** https://github.com/mauricekamkoum-stack/moving-video-ai

---

## 1. What It Does
Moving Quote AI is a Python and Streamlit web application that converts apartment photos into a structured moving inventory and volume estimate in cubic meters ($\text{m}^3$). Users upload up to 10 photos (JPG, PNG, or WEBP) and click **ESTIMATE**. The app sends each image to the Google Gemini Vision API to detect furniture and moving boxes, estimate dimensions in centimeters ($\text{length} \times \text{width} \times \text{height}$), filter out small personal clutter (such as laptops and books), display an itemized breakdown per photo, calculate the total moving volume, and save all results locally to `experiment_results.json` for moving company review.

---

## 2. Users and Value Proposition

### The Problem
Preparing an accurate moving quote typically requires a time-consuming in-person home visit or manual phone calls where customers guess their belongings. Incomplete descriptions often cause moving companies to underestimate truck size and crew hours, leading to delays, extra trips, and pricing disputes.

### Target Users & Customers
* **Primary Paying Customer:** Small- and medium-sized residential moving companies in Luxembourg seeking to speed up customer intake and quote preparation without adding administrative staff.
* **Primary Operational Users:** Moving company estimators/coordinators who review the AI-generated inventory, verify dimensions and access details, and approve final quotes.
* **End Users:** Apartment and house tenants planning a move who want a fast, itemized volume estimate from their phone or laptop without scheduling a home survey.

### Value Proposition
Moving Quote AI replaces manual pre-move surveys with an instant photo-based estimator. Customers upload room photos, and the system automatically identifies furniture, estimates dimensions, and totals moving volume in $\text{m}^3$—saving moving staff hours of manual estimation work per lead while keeping operational API inference costs under one cent per apartment.

---

## 3. How to Run It

**Prerequisites:** Python 3.9+ and a free Gemini API Key from [Google AI Studio](https://aistudio.google.com/). *(Note: `venv` is excluded from GitHub; run all commands inside `moving_quote_ai_final`).*

1. **Clone the repository and enter the app folder:**
   ```bash
   git clone https://github.com/mauricekamkoum-stack/moving-video-ai.git
   cd moving-video-ai/moving_quote_ai_final
   ```
2. **Create and activate a virtual environment:**
   * **Windows (PowerShell):**
     ```powershell
     python -m venv venv
     Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
     venv\Scripts\activate
     ```
   * **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(If `requirements.txt` is missing, run: `pip install google-genai pillow streamlit`).*
4. **Set your Gemini API Key:**
   * **Windows (PowerShell):** `$env:GEMINI_API_KEY="your_actual_api_key_here"`
   * **macOS / Linux:** `export GEMINI_API_KEY="your_actual_api_key_here"`
   *(Alternatively, paste the key directly into the masked password box in the web UI).*
5. **Launch the app:**
   ```bash
   streamlit run app.py
   ```
   *(If Windows blocks `streamlit.exe`, run `python -m streamlit run app.py` instead).* Open `http://localhost:8501`, upload up to 10 photos, and click **ESTIMATE**.

---

## 4. Architecture

![Moving Quote AI Architecture](architecture.png)

The app runs locally on the user's machine via Streamlit (`app.py`) and connects to Google's Gemini API in the cloud to analyze room photos.

* **Interface and Secrets:** Users upload up to 10 photos in the browser (`localhost:8501`) and click **ESTIMATE**. The `GEMINI_API_KEY` stays in local memory (loaded via environment variable or UI password box) and is never committed to Git.
* **Backend and Reliability:** Python loads each image with Pillow, attaches the hardcoded furniture-filtering prompt and JSON schema rules, and sends it to `gemini-3.8-flash`—automatically retrying and falling back to `gemini-3.5-flash-lite` if the API is busy.
* **Data Boundary and Output:** Only the image, text prompt, and API key leave the local machine over HTTPS to Google's servers. Returned JSON dimensions and $\text{m}^3$ volumes are displayed photo by photo and saved locally to `experiment_results.json`.

---

## 5. AI Components: Models, APIs, Prompts, and Data Sources

* **External API & Models:** Uses the **Google Gemini Developer API** (`generativelanguage.googleapis.com`) via the `google-genai` SDK. The primary model is **`gemini-3.8-flash`**, with an automatic 3-attempt retry loop and fallback to **`gemini-3.5-flash-lite`** during `503` high-demand periods.
* **Where Prompts & Config Live:** Both the system prompt (instructing the model to detect major furniture and boxes while ignoring small personal clutter like laptops or books) and model configuration (`response_mime_type='application/json'` and retry/fallback candidate list) are hardcoded directly inside `app.py`.
* **Data Sources:**
  * **Runtime Input:** User-uploaded apartment photographs (JPG, PNG, WEBP, up to 10 images per batch).
  * **Evaluation & Development Data:** 20 household test photo scenarios (`T01`–`T20`) stored and evaluated alongside saved JSON outputs (`experiment_results.json`) and manual baseline counts.
  * **Market & Validation Data:** Semi-structured interviews with a recent Luxembourg mover and a Luxembourg moving company owner (Jordan Samen, 11 October 2026), plus STATEC 2025 migration statistics.

---

## 6. Evaluation: Method, Results, and Failure Cases

### Method
We evaluated the app across **20 photo scenarios (`T01`–`T20`)** covering single items, cluttered rooms, awkward angles, partially hidden objects, and duplicate uploads. For each test, expected manual counts, actual AI outputs, and notes were logged in a spreadsheet alongside raw JSON outputs. Outputs were checked for item identification, quantity accuracy, duplicate handling, and arithmetic consistency using:

$$\text{Volume (m}^3) = \frac{\text{length (cm)} \times \text{width (cm)} \times \text{height (cm)}}{1,000,000}$$

*(Note: Baseline dimensions came from phone-based estimates rather than physical tape measurements, so physical accuracy was not benchmarked).*

### Summary of Results

| Evaluation Measure | Recorded Result |
| :--- | :--- |
| Evaluation cases documented | 20 (`T01`–`T20`) |
| Exact inventory match rate | Not established through a consistently scored review |
| Duplicate-upload cases counted once | 0 of 2 documented cases (`T11` and `T17`) |
| Arithmetic consistency in `T01` | Confirmed: $180 \times 90 \times 75\text{ cm} = 1.215\text{ m}^3$ (displayed as $1.22\text{ m}^3$) |
| Arithmetic consistency in `T02` | Confirmed: $55 \times 60 \times 76\text{ cm} = 0.2508\text{ m}^3$ (displayed as $0.25\text{ m}^3$) |
| Before-and-after optimization test | Not conducted (no code changes evaluated in final run) |

### Documented Failure Cases
* **`T01` (Omitted background furniture):** A photo showed a prominent dining table, a chair, and a partially visible sofa, but the JSON output listed only the dining table ($180 \times 90 \times 75\text{ cm}$, $1.22\text{ m}^3$), missing background items.
* **`T11` (Duplicate photo upload):** Uploading the exact same table-and-chair photo twice caused the app to count both copies and double the inventory.
* **`T17` (Repeated counting of containers):** Uploading the same photo of three containers twice produced $\approx 0.42\text{ m}^3$ per upload and $0.84\text{ m}^3$ combined, counting the same physical items twice.

**Conclusion:** The MVP works effectively as a drafting assistant when reviewed by moving company staff, but requires human verification before issuing binding quotes.

---

## 7. Limitations, Risks, Privacy, and Ethics

### Known Bugs & Limitations
1. **Cross-photo double counting:** The same piece of furniture can be counted twice if it appears in multiple or duplicate photos.
2. **Processing time & batch cap:** Users are advised to upload at most 10 photos per run due to sequential API processing times.
3. **2D depth & occlusion errors:** Single 2D photos lack depth information, and poor lighting, awkward angles, or background clutter can cause missed items or rough dimension guesses.
4. **Server-load model switching:** During high Gemini API traffic (`503`), the app automatically switches between `gemini-3.8-flash` and `gemini-3.5-flash-lite`.
5. **Non-furniture clutter (Resolved):** Earlier versions included small personal items (such as a laptop and laptop stand); prompt rules were updated to exclude them.

### Privacy, Risks, and Ethics
* **Personal Data & Retention:** Home photos can capture faces, private documents, addresses, or personal valuables. Images and prompts are sent to Google via the Gemini API, while filenames and JSON outputs are saved locally (`experiment_results.json`). The prototype does not yet auto-delete files; identifiable photos, interview notes, and local JSON logs will be deleted after grading and the appeal window close, and users must also account for Google's API data-retention terms.
* **Consent:** Interview participants gave prior consent for note-taking and academic use; publishing names, photos, or direct quotes requires separate sign-off, and users must be informed before photos are sent to an external AI API.
* **EU AI Act & GDPR:** Under initial review, an internal inventory assistant with human review does not fall under EU AI Act high-risk systems, though real-world deployment requires full GDPR compliance (lawful basis, minimization, retention limits) and EU AI Act transparency/human-oversight notices clearly marking outputs as preliminary estimates requiring company validation.

---

## 8. Business Case

* **Customer, User, and Decision-Maker:** Small- and medium-sized residential moving companies in Luxembourg pay for the tool. Moving staff review outputs and finalize quotes, end-user movers upload room photos, and company owners/operations leads make the buying decision.
* **Segment & Market Size:** Luxembourg recorded **24,985 arrivals** and **17,141 international departures** in 2025 (STATEC). Out of an estimated **30–50 active moving businesses** in Luxembourg, we target **10%–20% (3–10 companies)** initially.
* **Business Model & Price:** B2B pay-per-quote or monthly subscription paid by moving companies, priced at an estimated **€15 per completed quote** (assuming 8 photos/quote)—well below the wage and vehicle cost of an in-person home survey, matching interview feedback from a Luxembourg moving company owner.
* **Unit Economics (1 Unit = 1 Completed Quote / 8 Photos):**
  * Using M2 baseline estimates (2,000 input tokens at $0.30/1M and 1,000 output tokens at $2.50/1M; 1 USD = €0.92), API cost is **$0.00310 (€0.00285) per photo**, or **€0.0228 (~€0.02) per 8-photo quote**.
  * Adding **€0.47** in estimated hosting, storage, and light QA gives a **total variable cost of €0.50 per quote**.
  * At a **€15.00** price, **contribution margin is €14.50 per quote (96.7%)**.
* **Fixed Costs & Break-Even:** Assuming **€1,200/month** in fixed costs (€600 engineering, €250 cloud/monitoring, €200 sales/support, €150 legal/admin), break-even is **€1,200 / €14.50 = 83 quotes/month** (roughly 10–17 quotes/month across 5–8 SMEs).
* **Cold Start & Go-to-Market:** Offer free/discounted pilots to 3–5 Luxembourg moving companies via direct outreach and live demos (warm interview contacts + local movers) to gather our first 100 quotes and staff corrections. Estimated CAC is **€200 per moving company** (20 founder hours at €35/hr + €100 travel/materials across 4 pilot firms).
* **Competition:** Outperforms **in-person visits** (high travel/wage cost), **manual web forms** (missing cellar items, wrong sizes), **3D scanning apps** (slow scanning, no itemized $\text{m}^3$ quote output), and **freelance estimators** (expensive, limited availability).
* **Key Risks:** Gemini API price/uptime changes (mitigated via retries and model fallback, though Google Gemini remains our main single technical dependency), photo data rights, and GDPR / EU AI Act compliance.
* **Next Steps (3 Months & €50,000):** Allocate €28k engineering, €8k testing/pilots, €6k legal/privacy, €5k cloud/API, and €3k contingency across **Month 1** (cross-photo deduplication, editable items, access inputs, preliminary pricing rule — €17k), **Month 2** (hosted deployment, pilots with 5–8 Luxembourg movers, accuracy tuning — €18k), and **Month 3** (GDPR deletion/AI notices, stability, converting pilots to paid plans — €15k).

---

## 9. AI Tools the Team Used

* **Google Gemini API (`gemini-3.8-flash` & `gemini-3.5-flash-lite`):** Used inside the application to analyze uploaded apartment photos, recognize furniture/boxes, estimate centimeter dimensions, and output structured JSON inventories.
* **Google Gemini (LLM Assistant):** Used during development for coding assistance (Streamlit UI, retry/fallback logic, setup troubleshooting) and drafting/refining documentation and report sections.

---

## 10. Who Did What

| Milestone | Deliverable / Section | Team Member(s) |
| :--- | :--- | :--- |
| **M1** | Problem definition & customer validation (Points 1–2) | Konrad Sarba |
| **M1** | Customer interview & existing alternatives (Point 4) | Oliwer Miller |
| **M1** | Domain expert interview, value proposition & why AI (Points 5–6) | Maurice Segain Kamkoum Tangue |
| **M2** | Candidate approaches comparison & repository experiment (Points 1–2) | Konrad Sarba |
| **M2** | Chosen approach, architecture sketch & first cost estimate (Points 3–5) | Oliwer Miller |
| **M2** | Plan to MVP & repository/documentation setup (Points 6–7) | Maurice Segain Kamkoum Tangue |
| **M3** | Working GitHub MVP (`app.py`, setup instructions) & architecture diagram (Points 1–3) | Konrad Sarba, Oliwer Miller |
| **M3** | Demo video (`dig_tr_demo.mp4`) (Point 4) | Konrad Sarba |
| **M3** | Known bugs and limitations documentation (Point 5) | Oliwer Miller |
| **M4** | Milestone 4 deliverable | Maurice Segain Kamkoum Tangue |
| **M5** | Final repository, `README.md`, report cover/problem/product/screenshots/architecture/business case, backup demo video, report merging & upload | Konrad Sarba |
| **M5** | AI tools used, limitations & known bugs, presentation slides (PDF) | Oliwer Miller |
| **M5** | Privacy, risks, ethics & evaluation sections | Maurice Segain Kamkoum Tangue |
| **All** | Individual reflections (submitted separately on Moodle by each member) | Konrad Sarba, Oliwer Miller, Maurice Segain Kamkoum Tangue |