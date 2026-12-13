# SiteAudit AI

**AI-Powered Construction, Property & Insurance Inspection Assistant**

SiteAudit AI is a zero-build, single-file web application (`index.html`) designed for **contractors, home inspectors, safety officers, and insurance adjusters**. Upload a jobsite or property photograph and receive a structured defect assessment—complete with severity ratings, root-cause engineering analysis, remediation steps, and estimated repair cost ranges—within seconds.

---

## Business Value

- **Faster Field Reporting:** Converts raw jobsite photos into structured, client-ready inspection summaries in seconds instead of hours.
- **Standardized Risk Triage:** Categorizes findings into `Critical`, `Moderate`, and `Minor` severities with a `0–100` Condition/Safety Score and USD cost ranges.
- **Zero-Friction Deployment:** Built strictly with HTML, Tailwind CSS (CDN), and vanilla JavaScript—no `node_modules`, build pipelines, or backend servers required.
- **Privacy-First Architecture:** Your Google Gemini API key is stored locally in your browser (`localStorage`) and requests go directly from your browser to Google's API.

---

## Key Features

1. **Industrial Dark-Slate & Safety-Amber UI:** High-contrast field-ready interface optimized for desktop and tablet workflows.
2. **Three Specialized Inspection Modes:**
   - **Pre-Purchase Home Inspection** (structural cracks, moisture intrusion, foundations, roofs, electrical)
   - **Construction Safety & OSHA Audit** (scaffolding guardrails, fall protection, temporary power/GFCI, rebar hazards)
   - **Insurance Storm/Water Damage Claim** (wind uplift, flashing failure, drywall saturation, secondary mold risk)
3. **Instant Demo Mode (No API Key Required):** Click **Load Demo Sample** or run without a key to inspect a realistic simulated audit (e.g., *Foundation Shear Crack & Moisture Intrusion*) with a dynamically generated sample photo.
4. **Live Vision AI via Gemini 2.5 Flash:** Enter a Google Gemini API key to analyze any uploaded JPG, PNG, or WEBP photo using `gemini-2.5-flash` with strict JSON schema output.
5. **Drag-and-Drop Image Upload:** Instant preview with file metadata.
6. **Client Report Export:**
   - **Export `.TXT`**: Downloads a formatted plain-text inspection summary.
   - **Print / Save PDF**: Uses dedicated `@media print` styling to produce a clean, light-background formal report.

---

## Quick Start

### Option 1: Run Locally
Simply open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).

### Option 2: Live AI Analysis
1. Obtain a free or paid API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Paste the key into the **Gemini API Key** field in the top bar (saved automatically in `localStorage`).
3. Select an **Inspection Type**, drop a site photo into the upload zone, and click **Run AI Inspection**.

### Option 3: Instant Static Hosting
Deploy directly from this repository with zero build steps:
- **GitHub Pages:** Push `index.html` and `README.md` to a repository, then enable **Settings → Pages → Deploy from branch (`main` / `root`)**.
- **Render:** Create a new **Static Site**, point it to the repository, leave the build command blank, and set the publish directory to `.`.

---

## Project Structure

```text
SiteAudit_AI/
├── index.html   # Complete single-file web application (HTML + Tailwind CDN + Vanilla JS)
└── README.md    # Project documentation
```

> **Disclaimer:** SiteAudit AI is an assistive field tool. All structural, electrical, insurance, and OSHA compliance findings should be verified by a licensed professional.
