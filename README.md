# LandIQ

**Geospatial land intelligence and preliminary parcel assessment for Nigeria.**

LandIQ is a geospatial decision-support application that helps users interpret survey information and understand selected physical and environmental characteristics of a land parcel. It combines survey-coordinate processing, GIS analysis, rule-based risk assessment and AI-assisted explanations in one workflow.

> **Important:** LandIQ is a preliminary assessment tool. It does not verify ownership or title, replace an official land search, certify a boundary, or replace the work of a registered surveyor, lawyer or other qualified professional. Results depend on the quality, date, coverage and accuracy of the input information and datasets.

## What LandIQ does

A user can provide survey or coordinate information, review the extracted or entered parcel geometry, and generate a report that brings together cadastral computations and available spatial context.

The intended outcome is easier-to-understand information for land buyers, surveyors, property professionals and other people involved in preliminary land assessment.

## Main capabilities in the codebase

### 1. Survey document and coordinate processing

- Accepts coordinate information entered as text, including decimal degrees, degrees-minutes-seconds and UTM-style values.
- Includes extraction workflows for PDF and image documents using OCR.
- Supports KML/KMZ and Shapefile inputs in the coordinate extraction module.
- Includes CSV/XLSX tabular coordinate handling and public Google Sheets CSV input in the cadastral engine.
- Supports COGO traverse input using a starting point, bearings and distances.
- Includes coordinate reference system detection and transformation paths for WGS84, UTM zones 31N, 32N and 33N, and Minna Datum.
- Checks coordinate plausibility, parcel closure and other geometry conditions.

### 2. Cadastral computation

- Builds parcel geometry from tabular coordinates or COGO traverse observations.
- Calculates parcel area and perimeter.
- Calculates traverse misclosure and supports adjustment workflows, including Bowditch adjustment.
- Produces structured cadastral results and technical audit information.
- Includes classification and processing paths for simple parcels, composite subdivision plans, engineering/topographic plans, topographic-only plans and title/registry documents.
- Includes multi-lot/composite parcel processing.

### 3. GIS and site context

The GIS analysis modules are designed to combine parcel geometry with available geographic datasets and derive indicators such as:

- Elevation and terrain slope.
- Distance to mapped rivers and river attributes.
- Flood-proximity indicators.
- Distance to mapped roads and road-access categories.
- Satellite-derived NDVI and NDWI indicators.
- Selected infrastructure, utility-corridor and surrounding-land context.
- Data-source and data-confidence information.

The code references datasets and services including SRTM elevation, HydroRIVERS, Sentinel-derived raster layers and OpenStreetMap. Actual results depend on the datasets configured and available for the location being assessed.

### 4. Risk and suitability assessment

- Applies deterministic, rule-based assessment to selected GIS measurements.
- Produces flood-risk and terrain-suitability classifications.
- Includes development-suitability categories.
- Produces an overall risk score, traffic-light summary and due-diligence prompts.
- Includes land-use, infrastructure-proximity and growth-context analysis.

These are screening indicators, not engineering certification, flood modelling for regulatory use, title verification or a guarantee that a parcel is suitable for development.

### 5. AI-assisted interpretation

- Includes AI-assisted document/plan classification fallback for uncertain cases.
- Provides a visual interpretation workflow through the Visual Intelligence Advisor (VIA).
- Uses AI to help explain technical findings in plain language.
- Keeps key coordinate computations and risk classifications in deterministic Python workflows rather than asking an AI model to calculate or decide spatial measurements.
- Includes a multi-provider AI client with configured provider routing and fallback paths.

AI output may be incomplete or incorrect. It should be treated as supporting explanation, not authoritative evidence.

### 6. Reports and application workflow

The FastAPI backend includes endpoints for:

- Uploading parcel or coordinate information.
- Checking session and processing status.
- Reprojection and map preview.
- Confirming or rejecting processing gates.
- Streaming report progress.
- Retrieving reports and source information.
- Generating PDF reports and summary cards.
- Exporting report data.
- Viewing report history and comparing reports.
- Retrieving navigation-related data.
- Triggering and checking VIA processing.
- Health checks and API documentation.

The React frontend provides the user-facing application experience, including analysis and map/report workflows.

## How the processing is organised

At a high level, the application follows this sequence:

1. **Input:** A user supplies survey information, coordinates or supported spatial files.
2. **Extraction and validation:** Coordinate information is extracted or parsed, checked and associated with a coordinate reference system.
3. **Cadastral processing:** Parcel geometry, traverse computations, closure, area and perimeter are calculated.
4. **GIS analysis:** Available terrain, hydrography, roads, satellite and other spatial data are analysed.
5. **Risk and suitability:** Deterministic rules turn selected measurements into screening indicators.
6. **Interpretation:** AI-assisted components can explain selected findings and visual observations.
7. **Reporting:** The application assembles the results into a structured report and supported exports.

Not every input type or analysis is available for every workflow. Missing data, unsupported formats or unavailable external services may limit the report.

## Technology

| Area | Main technologies found in the repository |
|---|---|
| Backend/API | Python, FastAPI, Uvicorn, Pydantic |
| Geospatial processing | GeoPandas, Shapely, PyProj, Fiona, Rasterio, NumPy, SciPy |
| Document and image handling | Tesseract OCR integration, PyMuPDF, pypdf, Pillow |
| AI integration | Google GenAI and OpenAI-compatible provider clients |
| Frontend | React, TypeScript, Vite |
| Mapping/UI | React Leaflet and related frontend libraries |
| Testing | Pytest and pytest-asyncio |

## Repository layout

The repository contains the following main areas:

- `main.py` — FastAPI application and API routes.
- `agents/` — coordinate extraction, plan classification, cadastral computation, GIS analysis, risk assessment, suitability, visual intelligence and report generation.
- `core/` — shared schemas, data loading, AI client and supporting application logic.
- `tests/` — automated tests and evaluation assets.
- `frontend/Land-Intelligence/artifacts/landiq/` — React, TypeScript and Vite frontend.
- `requirements.txt` — Python dependencies.

The repository structure may evolve as development continues.

## Running locally

The following is a starting point for local development. Some GIS data sources, environment variables and external services require separate configuration.

### Requirements

- Python 3.11 or later.
- Node.js and npm compatible with the frontend project.
- Git.
- Any required GIS datasets and provider credentials for the features being tested.

### Backend

From the repository root:

```bash
python -m venv .venv

# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

When the backend is running, the FastAPI documentation is available at:

- Swagger UI: http://127.0.0.1:8000/docs
- OpenAPI schema: http://127.0.0.1:8000/openapi.json
- Health check: http://127.0.0.1:8000/api/health

### Frontend

In a second terminal:

```bash
cd frontend/Land-Intelligence/artifacts/landiq
npm install
npm run dev
```

Use the local URL printed by Vite. Confirm that the frontend API configuration points to the backend address you are running.

## Configuration and external services

LandIQ can use external AI providers and external or locally stored geospatial data. Configure credentials through environment variables or the deployment platform's secret manager. Never commit real credentials.

The current AI client references configuration such as:

- `NVIDIA_API_KEY`
- `NVIDIA_BASE_URL`
- `OPENROUTER_API_KEY`
- `OPENROUTER_BASE_URL`
- `MODEL_PROXY_URL`
- `MODEL_PROXY_API_KEY`
- `LLM_DEFAULT`

Model-routing variables are also supported in the AI client. Check `core/ai_client.py` for the current routing and defaults before configuring a deployment.

The availability of an AI provider does not determine whether deterministic cadastral or GIS calculations can run. Some optional interpretation features may be unavailable when provider credentials or network access are missing.

Geospatial processing also depends on the data files, caches, service access and geographic coverage configured for the environment. Do not assume that every source is installed or available by default.

## Testing

The repository includes Pytest-based tests and a golden-test evaluation structure.

Run the tests from the repository root:

```bash
pytest
```

A passing test suite only demonstrates that the included test cases pass in that environment. It does not establish survey-grade accuracy or validate every geographic dataset, coordinate reference system, document type or deployment configuration.

For professional or pilot use, test against independently checked reference coordinates and survey computations. Record the source, coordinate reference system, expected result, tolerance and reviewer for each test case.

## Current development stage

LandIQ is an existing working prototype moving towards deeper technical review, independent validation and controlled pilot testing.

Current priorities include:

- Independent review of coordinate extraction, datum transformations and traverse computations.
- Validation of area, perimeter and closure results against trusted reference cases.
- Review of GIS source quality, geographic coverage and update dates.
- Testing flood, terrain, satellite and infrastructure indicators.
- Review of AI provider reliability, cost, fallback behaviour and output quality.
- Security, privacy and deployment review.
- Structured testing with surveying and property professionals.

A feature being present in the source code does not mean it has been independently validated or is ready for production use.

## Limitations and responsible use

- LandIQ does not establish legal ownership, title validity, encumbrances or government acquisition status.
- LandIQ is not an official land registry or government verification service.
- A computed parcel polygon is not a substitute for a boundary survey or professional survey certification.
- GIS indicators are limited by the resolution, accuracy, date and coverage of their source datasets.
- Flood-proximity and terrain indicators are preliminary screening outputs, not a detailed hydrological or engineering study.
- AI-generated explanations can be wrong and must be checked against the underlying data.
- Users should consult appropriately qualified surveyors, lawyers, planners and engineers before making land, legal or development decisions.

## Contributing and collaboration

LandIQ is currently maintained as a founder-led product. Technical mentorship, code review or contributions should be discussed and agreed with the project maintainer before work begins.

Do not assume that submitting code, opening an issue or participating in a discussion grants rights to the product or its intellectual property. Any approved contribution should have clear written terms covering attribution, ownership and permitted use.

Please do not submit private survey documents, personal information, API keys or other confidential data in public issues.

## Ownership and licence

Copyright and usage terms for the original LandIQ project materials are described in [LICENSE.md](LICENSE.md).

Third-party packages, datasets, APIs, fonts, maps and other external materials remain subject to their respective licences and terms. The LandIQ project licence does not replace or override those terms.

---

**LandIQ — making land-related spatial information easier to understand.**
