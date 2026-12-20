#  PhishGuard

**It is an AI-Powered Phishing Detection & Threat Intelligence Platform. It detects suspicious URLs, analyzes QR codes, identifies impersonation attempts, and understands phishing threats in English and Hindi.**

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Detection and Risk Scoring](#detection-and-risk-scoring)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Docker Deployment](#docker-deployment)
- [Steps to Reproduce](#steps-to-reproduce)
- [API Documentation](#api-documentation)
- [Security and Privacy](#security-and-privacy)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)

---

## Overview

PhishGuard is a full-stack cybersecurity platform designed to help users identify phishing websites, fraudulent payment requests, suspicious QR codes, and social engineering attempts.

The platform combines domain intelligence, natural language pattern matching, browser-based analysis, redirect tracing, and AI-assisted explanations to produce an interpretable risk assessment.

PhishGuard focuses particularly on phishing scenarios relevant to Indian users, including banking impersonation, fraudulent KYC requests, UPI scams, fake government notifications, and OTP-related fraud.

Each URL analysis produces a risk score, a threat classification, and supporting evidence that helps users understand why a link may be suspicious.

### Live Application

**[https://phishguard1-one.vercel.app](https://phishguard1-one.vercel.app/)**

---

## Key Features

### 1. URL and Domain Intelligence

- WHOIS-based domain age analysis.
- Typosquatting detection using Levenshtein distance.
- Brand impersonation detection.
- Suspicious subdomain identification.
- Domain comparison against known legitimate websites.
- Optional VirusTotal integration for domain reputation checks.

### 2. Natural Language Analysis

Analyzes accompanying message text for common social engineering patterns.

- Fake account suspension warnings.
- Urgent KYC verification requests.
- OTP and password sharing requests.
- Fraudulent rewards and lottery messages.
- Government and banking impersonation.
- Payment urgency and legal threats.
- English and Hindi urgency keywords.

### 3. AI-Assisted Threat Analysis

Uses Groq's Llama 3.3 70B model to generate understandable phishing assessments.

- Context-aware risk explanations.
- English and Hindi verdicts.
- Identification of social engineering tactics.
- Explanations of potential scam scenarios.
- Rule-based scoring constraints.
- Heuristic fallback when AI services are unavailable.

### 4. Browser-Based Security Analysis

Uses Playwright and Chromium to examine website behavior in a controlled analysis environment.

- Page rendering and screenshot capture.
- DOM-based security signals.
- Redirect observation.
- Suspicious network activity analysis.
- Optional containerized browser isolation.
- Network traffic monitoring through mitmproxy in the sandbox service.

### 5. QR Code and UPI Analysis

Uses OpenCV to extract and analyze QR code contents.

- QR image uploads.
- URL extraction and phishing analysis.
- UPI payment request analysis.
- Payee identity and payment address comparison.
- Preconfigured payment amount detection.
- Image preprocessing for improved QR recognition.

### 6. Redirect Chain Analysis

- Tracks HTTP redirects.
- Displays intermediate URLs and destination domains.
- Identifies suspicious redirect behavior.
- Incorporates browser-observed redirects when available.
- Records redirect response codes and timing.

### 7. Threat Intelligence Feed

- Displays recently identified suspicious domains.
- Stores high-risk analysis results using Redis.
- Maintains up to 50 recent threat entries.
- Displays risk scores and detected tactics.

### 8. Bilingual Support

Users can switch between English and Hindi verdicts to better understand the detected risks.

---

## Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS, Framer Motion |
| UI Components | Radix UI, Lucide React |
| State and Data Management | TanStack Query |
| Routing | Wouter |
| Backend | Python, FastAPI, Uvicorn |
| Data Validation | Pydantic |
| AI Integration | Groq API, Llama 3.3 70B |
| Browser Automation | Playwright, Chromium, Selenium |
| Network Analysis | mitmproxy, HTTPX |
| Domain Intelligence | WHOIS, tldextract, Levenshtein |
| QR Processing | OpenCV, NumPy, Pillow |
| Caching | Redis |
| Containerization | Docker, Docker Compose |
| Reverse Proxy | Nginx |
| Deployment | Vercel, Render |

---

## Detection and Risk Scoring

PhishGuard combines multiple independent signals to generate a phishing risk score ranging from **0 to 100**.

### URL Risk Classification

| Score | Risk Level | Interpretation |
|------:|------------|----------------|
| 0–39 |  Safe | Limited suspicious signals detected |
| 40–69 | Suspicious | Multiple indicators require caution |
| 70–100 | Dangerous | Strong indicators of potential phishing |

### Scoring Components

| Component | Maximum Contribution |
|-----------|---------------------:|
| Domain Intelligence | 60 |
| NLP and Social Engineering Detection | 35 |
| Visual and Browser Analysis | 30 |

The initial composite score is calculated using the following formula.

```text
Composite Score = min(
    Domain Score + NLP Score + Visual Score,
    100
)
```

The AI-generated score can adjust the composite score by up to 10 points in either direction. Certain security events detected by the sandbox can increase the final score further, subject to a maximum of 100.

Known legitimate domains have a separate processing path.

UPI payment QR codes use their own scoring rules and classification thresholds.

> A low risk score does not guarantee that a website or payment request is trustworthy. PhishGuard is intended to support informed security decisions.

---

## Project Structure

```text
PhishGuard/
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                   # FastAPI application entry point
│   │   ├── config.py                 # Environment configuration
│   │   ├── database.py               # Redis caching and threat feed
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── schemas.py            # Request and response schemas
│   │   │
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── analyze.py            # URL analysis and risk scoring
│   │   │   ├── qr.py                 # QR and UPI analysis
│   │   │   ├── report.py             # Reporting module
│   │   │   └── sandbox_live.py       # Live browser WebSocket route
│   │   │
│   │   └── services/
│   │       ├── __init__.py
│   │       ├── domain_service.py      # Domain intelligence
│   │       ├── llm_service.py         # AI-generated explanations
│   │       ├── nlp_service.py         # Message pattern detection
│   │       ├── redirect_service.py    # Redirect chain analysis
│   │       ├── sandbox_service.py     # Browser analysis integration
│   │       ├── telegram_service.py    # Telegram integration module
│   │       └── requirements.txt
│   │
│   ├── Dockerfile
│   └── requirements.txt              # Backend Python dependencies
│
├── frontend/
│   ├── client/
│   │   ├── index.html
│   │   └── src/
│   │       ├── components/
│   │       │   ├── ui/               # Reusable UI components
│   │       │   ├── LiveSandbox.tsx    # Browser visualization
│   │       │   └── RedirectChain.tsx  # Redirect visualization
│   │       │
│   │       ├── hooks/                # Custom React hooks
│   │       │
│   │       ├── lib/
│   │       │   ├── api.ts            # API and WebSocket configuration
│   │       │   ├── queryClient.ts     # Query client configuration
│   │       │   └── utils.ts
│   │       │
│   │       ├── pages/
│   │       │   ├── Home.tsx          # Main analysis dashboard
│   │       │   ├── ThreatFeed.tsx    # Threat intelligence feed
│   │       │   └── not-found.tsx
│   │       │
│   │       ├── App.tsx               # Application routing
│   │       ├── main.tsx              # React entry point
│   │       └── index.css             # Global styling
│   │
│   ├── Dockerfile
│   ├── nginx.conf                    # Reverse proxy configuration
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── vercel.json
│
├── sandbox/
│   ├── app.py                        # Browser analysis microservice
│   ├── mitm_addon.py                 # Network monitoring module
│   ├── gen_cert.py                    # Sandbox certificate setup
│   ├── dockerfile                     # Sandbox container definition
│   └── requirements.txt
│
├── extension/                         # Browser extension placeholders
│   ├── manifest.json
│   └── content.js
│
├── docker/
│   └── docker-compose.yml             # Additional Compose configuration
│
├── docker-compose.yml                 # Root container orchestration
├── vercel.json
├── .gitignore
├── LICENSE
└── README.md
```

---

## Getting Started

PhishGuard can be run locally for development or using Docker Compose for a multi-service environment.

### Prerequisites

| Software | Recommended Version |
|----------|---------------------|
| Python | 3.11 or 3.12 |
| Node.js | 22.12+ or 24 LTS |
| npm | 10+ |
| Git | Latest stable version |
| Redis | 7+ (optional for basic development) |
| Docker | Latest stable version (optional) |
| Docker Compose | V2 (optional) |

### Step 1. Clone the Repository

```bash
git clone https://github.com/mkumar1205/PhishGuard.git
cd PhishGuard
```

To reproduce the revision used for this documentation, optionally check out the following commit.

```bash
git checkout d6a80f9
```

### Step 2. Set Up the Backend

Navigate to the backend directory.

```bash
cd backend
```

Create a Python virtual environment.

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Install the Python dependencies.

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Install Chromium for Playwright.

```bash
python -m playwright install chromium
```

On supported Linux distributions, browser system dependencies can also be installed using:

```bash
python -m playwright install --with-deps chromium
```

### Step 3. Configure Environment Variables

Create a `.env` file in the **root directory** of the repository.

```text
PhishGuard/
├── .env
├── backend/
├── frontend/
├── sandbox/
└── docker-compose.yml
```

Add the following configuration.

```env
GROQ_API_KEY=
VIRUSTOTAL_API_KEY=

REDIS_URL=redis://localhost:6379
CACHE_TTL_SECONDS=3600
```

The application can start without API keys. Configure them to enable the corresponding external services.

### Step 4. Start Redis (Optional)

Redis enables result caching and the threat intelligence feed.

If Docker is installed, run:

```bash
docker run -d --name phishguard-redis \
  -p 127.0.0.1:6379:6379 redis:7-alpine
```

Verify the Redis connection.

```bash
docker exec phishguard-redis redis-cli ping
```

Expected output:

```text
PONG
```

The backend can still start if Redis is unavailable, but caching and persistent threat feed functionality will be limited.

### Step 5. Start the Backend Server

From the `backend` directory with the virtual environment activated:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The following endpoints should now be available.

| Service | URL |
|---------|-----|
| Backend API | http://127.0.0.1:8000 |
| Swagger Documentation | http://127.0.0.1:8000/docs |
| ReDoc Documentation | http://127.0.0.1:8000/redoc |

Verify the backend by opening the root endpoint.

Expected response:

```json
{
  "message": "PhishGuard API is running "
}
```

### Step 6. Set Up the Frontend

Open a second terminal and navigate to the frontend directory from the repository root.

```bash
cd frontend
```

Install dependencies.

```bash
npm ci
```

Start the development server.

```bash
npm run dev -- --host 127.0.0.1
```

Open the application in your browser.

```text
http://127.0.0.1:5000
```

The Vite development server proxies analysis requests to the backend on port `8000`.

### Step 7. Build the Frontend

To generate a production build:

```bash
npm run build
```

The generated static files will be available inside:

```text
frontend/dist/
```

To preview the production build:

```bash
npm run preview
```

A production frontend deployment requires a configured API URL or a reverse proxy to the backend.

---

## Environment Variables

### Backend Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `GROQ_API_KEY` | Optional | Enables AI-assisted verdict generation |
| `VIRUSTOTAL_API_KEY` | Optional | Enables external domain reputation checks |
| `REDIS_URL` | Optional | Redis connection URL |
| `CACHE_TTL_SECONDS` | Optional | Cache expiration time in seconds, default 3600 |
| `SANDBOX_URL` | Optional | External sandbox service URL when supplied as a process environment variable |

### Frontend Configuration

If the frontend and backend run on different hosts or ports, configure the following variables in `frontend/client/.env.local`.

```env
VITE_API_URL=http://127.0.0.1:8000
VITE_WS_URL=ws://127.0.0.1:8000
```

Restart the frontend after changing environment variables.

### Obtaining API Keys

| Service | Link |
|---------|------|
| Groq | [Groq Console](https://console.groq.com/keys) |
| VirusTotal | [VirusTotal](https://www.virustotal.com/) |

> Never commit API keys, credentials, or private environment files. Variables prefixed with `VITE_` are exposed to the browser and must never contain secrets.

---

## Docker Deployment

The root Docker Compose configuration defines four services.

| Service | Internal Port | Responsibility |
|---------|--------------:|----------------|
| Nginx | 80 | Frontend hosting and API reverse proxy |
| Backend | 8000 | FastAPI analysis engine |
| Redis | 6379 | Caching and threat feed storage |
| Sandbox | 8001 | Browser-based analysis service |

### Network Architecture

```text
                  User / Browser
                        │
                        ▼
                 ┌─────────────┐
                 │    Nginx    │
                 │   Port 80   │
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │   FastAPI   │
                 │  Port 8000  │
                 └──────┬──────┘
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
      ┌─────────────┐       ┌─────────────┐
      │    Redis    │       │   Sandbox   │
      │  Port 6379  │       │  Port 8001  │
      └─────────────┘       └──────┬──────┘
                                   │
                                   ▼
                          Browser Analysis
```

### 1. Prepare the Configuration

Create the root `.env` file as described in the environment configuration section.

### 2. Check Dockerfile Naming

At revision `d6a80f9`, the sandbox Dockerfile is named `sandbox/dockerfile`, while the root Compose configuration references `Dockerfile`.

On case-sensitive operating systems, update the sandbox build configuration in the root `docker-compose.yml` to match the actual filename.

```yaml
sandbox:
  build:
    context: ./sandbox
    dockerfile: dockerfile
```

Keep the remaining sandbox configuration unchanged.

### 3. Validate the Configuration

Run the following command from the repository root.

```bash
docker compose config --services
```

The output should include:

```text
redis
sandbox
backend
nginx
```

### 4. Build and Start the Services

```bash
docker compose up --build -d
```

### 5. Check Container Status

```bash
docker compose ps
```

View service logs.

```bash
docker compose logs -f
```

### 6. Access the Application

```text
http://localhost
```

### 7. Stop the Services

```bash
docker compose down
```

> **Deployment note:** The current Nginx configuration proxies `/analyze/` requests and blocks `/sandbox` routes. The live sandbox WebSocket view is therefore unavailable through the default Nginx configuration. The complete containerized workflow requires separate integration testing.

---

## Steps to Reproduce

The following examples provide a repeatable way to verify the application's core functionality.

### Test 1. Verify Backend Availability

With the backend running:

```bash
curl http://127.0.0.1:8000/
```

Expected response:

```json
{
  "message": "PhishGuard API is running "
}
```

### Test 2. Generate a Sample QR Code

From the `backend` directory, activate the Python virtual environment and create a file named `test_qr.py`.

```python
import cv2

encoder = cv2.QRCodeEncoder_create()
qr = encoder.encode("PhishGuard demo")

qr = cv2.resize(
    qr,
    None,
    fx=10,
    fy=10,
    interpolation=cv2.INTER_NEAREST
)

cv2.imwrite("demo-qr.png", qr)

print("Sample QR code generated successfully.")
```

Run the script.

```bash
python test_qr.py
```

This generates a harmless QR image named `demo-qr.png` containing plain text.

### Test 3. Verify QR Code Analysis

Upload the generated image using the API.

```bash
curl -X POST "http://127.0.0.1:8000/analyze/qr" \
  -F "file=@demo-qr.png"
```

Expected response:

```json
{
  "qr_results": [
    {
      "type": "text",
      "decoded": "PhishGuard demo",
      "risk": "unknown",
      "note": "Not a URL or UPI string"
    }
  ],
  "count": 1
}
```

Alternatively, test through the frontend.

1. Open `http://127.0.0.1:5000`.
2. Select **Upload QR**.
3. Upload `demo-qr.png`.
4. Click **Analyze File**.
5. Verify that the decoded text appears on the dashboard.

Expected output:

```text
QR decoded (text): PhishGuard demo
```

### Test 4. Verify the Threat Feed

```bash
curl http://127.0.0.1:8000/analyze/threat-feed
```

Expected response when no threats have been recorded:

```json
{
  "feed": [],
  "count": 0
}
```

The threat feed is also available through the frontend at:

```text
http://127.0.0.1:5000/threats
```

### Test 5. Verify Message Pattern Detection

From the backend directory, create a file named `test_nlp.py`.

```python
import asyncio
from app.services.nlp_service import analyze_nlp

async def main():
    message = "Your KYC update is pending."

    result = await analyze_nlp(message)

    print("Score:", result.score)
    print("Flags:", result.flags)
    print("Confidence:", result.confidence)

asyncio.run(main())
```

Run the script.

```bash
python test_nlp.py
```

The result should contain a non-zero risk score and an urgency-related flag.

This test exercises the local NLP detection logic without requiring a browser, Redis, or an external AI API.

---

## API Documentation

FastAPI automatically generates interactive API documentation.

```text
http://127.0.0.1:8000/docs
```

### Available Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Backend availability check |
| POST | `/analyze/` | Analyze a URL with optional message context |
| POST | `/analyze/qr` | Decode QR images and inspect UPI requests |
| GET | `/analyze/threat-feed` | Retrieve recent threat intelligence |
| GET | `/analyze/screenshot` | Request a webpage screenshot |
| WebSocket | `/sandbox/live` | Live browser visualization |
| GET | `/docs` | Interactive Swagger documentation |
| GET | `/redoc` | ReDoc API documentation |

### URL Analysis Request Schema

```json
{
  "url": "https://example.com/",
  "message": "Optional message accompanying the URL"
}
```

### Analysis Response Fields

| Field | Description |
|-------|-------------|
| `score` | Final phishing risk score |
| `risk_level` | Safe, suspicious, or dangerous classification |
| `verdict_en` | English explanation |
| `verdict_hi` | Hindi explanation |
| `tactics` | Detected social engineering techniques |
| `domain_signals` | Domain intelligence findings |
| `nlp_signals` | Message analysis findings |
| `visual_signals` | Browser analysis findings |
| `screenshot_b64` | Optional encoded webpage screenshot |
| `redirect_chain` | Redirect history and destination details |
| `mitm_summary` | Optional sandbox traffic analysis summary |
| `scam_arc` | Optional AI-generated scam scenario explanation |
| `cached` | Indicates whether a cached result was returned |

---

## Security and Privacy

PhishGuard processes potentially untrusted input and should be used responsibly.

- Use only authorized and controlled test environments.
- Never submit real passwords, OTPs, banking credentials, or financial information.
- Avoid opening suspicious websites directly on your personal machine.
- Keep API credentials exclusively on the backend.
- Avoid submitting URLs containing private session tokens.
- Be aware that submitted URLs and message context may be processed by third-party services.
- Restrict network access and apply appropriate isolation before handling untrusted websites.
- Treat automated risk classifications as advisory.

The local development mode can run Chromium directly on the host. Use benign test data when developing locally.

---

## Troubleshooting

| Problem | Possible Solution |
|---------|-------------------|
| Backend fails to start | Verify Python version and install dependencies from `backend/requirements.txt` |
| Redis connection refused | Start Redis or continue without caching |
| Chromium executable missing | Run `python -m playwright install chromium` |
| Frontend cannot reach backend | Verify backend port and `VITE_API_URL` |
| AI verdict unavailable | Check the Groq API key and service availability |
| QR code not detected | Upload a clear, high-resolution image |
| Dockerfile not found | Check the capitalization of `sandbox/dockerfile` |
| Port 80 already in use | Change the Nginx host port mapping |
| Threat feed is empty | Verify Redis connectivity and available scan history |

---

## Future Improvements

- [ ] Complete browser extension integration.
- [ ] Integrate additional threat intelligence providers.
- [ ] Expand multilingual phishing detection.
- [ ] Add automated unit and integration testing.
- [ ] Improve sandbox isolation and resource monitoring.
- [ ] Introduce persistent threat intelligence analytics.
- [ ] Add downloadable analysis reports.
- [ ] Implement user authentication and private scan history.
- [ ] Improve QR-based payment fraud detection.
- [ ] Add CI/CD pipelines for automated validation.

---
## License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2026 Manya Kumar.

---

<div align="center">

</div>
