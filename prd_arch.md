Here is the **Zero-Cost, Open-Source Edition** of the BhoomiNode PRD. 

To achieve $0 cost, we have stripped out all paid APIs (OpenAI, Anthropic) and enterprise services. Instead, we are utilizing **Groq's free tier (for lightning-fast Llama 3 & Whisper)**, **Microsoft Planetary Computer (free satellite data)**, **Open-Meteo (free weather)**, and running all infrastructure locally via **Docker**. Also, the blockchain testnet has been updated to **Polygon Amoy** (since Mumbai is deprecated).

---

# BhoomiNode — Crypto for Land
## Product Requirements Document & Technical Stack
**Version 3.0 | Zero-Cost Open-Source & Dockerized Edition | 2026**

---

> **One-line pitch:** "BhoomiNode is the zero-cost trust layer for Indian agriculture — farmers use a voice-controlled app to prove their land for credit, and when they file claims, our locally-hosted AI cross-checks free satellite data to ensure every rupee of payout is real."

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [The Core Loop](#2-the-core-loop)
3. [Zero-Cost System Architecture](#3-zero-cost-system-architecture)
4. [The $0 Tech Stack](#4-the-0-tech-stack)
5. [Dockerized Infrastructure](#5-dockerized-infrastructure)
6. [Free Datasets & Data Sources](#6-free-datasets--data-sources)
7. [Step-by-Step Build Plan](#7-step-by-step-build-plan)
8. [Backend API & Free Agents](#8-backend-api--free-agents)
9. [Frontend Interfaces (Web & Mobile)](#9-frontend-interfaces-web--mobile)
10. [Blockchain Layer (Testnet)](#10-blockchain-layer-testnet)
11. [Demo Flow for Judges](#11-demo-flow-for-judges)

---

## 1. Product Overview

### Two Problems, One Platform

| Problem | Who Suffers | BhoomiNode Solution |
|---|---|---|
| Farmers can't prove land to access credit | 130M smallholder farmers locked out of formal credit | On-chain land ID with ML Land Quality Score |
| Crop insurance fraud (Bundelkhand-style) | Govt and honest farmers lose billions | Satellite NDVI cross-checks every claim automatically |
| Farmers face tech/literacy barriers | Marginal farmers, elderly | **Voice-first regional language Mobile App** |
| Banks manually verify land before every loan | Slow, expensive, bribe-prone | One-click verification via BhoomiNode ID |

---

## 2. The Core Loop

```
Farmer opens Mobile App 📱 → taps Mic 🎤 → speaks in regional language
        ↓
Groq Whisper (Free) transcribes → Llama 3 (Free) extracts Khasra number
        ↓
Backend fetches Land polygon + Soil NPK data + Satellite NDVI (Planetary Computer)
        ↓
Local ML computes Land Quality Score (0–100) → BhoomiNode ID minted on Polygon Amoy
        ↓
Farmer's App updates with "Kisan Passport" QR Code
        ↓
        ├──► Bank scans QR → sees score → approves KCC loan via smart contract
        │
        └──► Farmer uses Voice App to file crop insurance claim
                    ↓
             Llama 3 Fraud Agent fires: Satellite pre/post + Open-Meteo Rainfall check
                    ↓
             ✅ Legitimate → Auto-payout (Testnet MATIC) to Farmer's wallet
             ❌ Fraudulent → Blocked + flagged on blockchain
```

---

## 3. Zero-Cost System Architecture

### Layer Stack

```
┌─────────────────────────────────────────────────────┐
│  LAYER 6 — CLIENTS (FREE HOSTING / LOCAL)            │
│  Web: React Dashboard (Vercel Free Tier or Local)    │
│  Mobile: React Native App (Expo Go - Free)           │
├─────────────────────────────────────────────────────┤
│  LAYER 5 — AI AGENT SWARM ($0 APIs)                  │
│  Groq API (Llama 3 70B + Whisper Large V3)           │
├─────────────────────────────────────────────────────┤
│  LAYER 4 — BLOCKCHAIN TRUST LAYER (FREE TESTNET)     │
│  Polygon Amoy Testnet | Free RPC (Alchemy Free Tier) │
├─────────────────────────────────────────────────────┤
│  LAYER 3 — VERIFICATION ENGINE (LOCAL COMPUTE)       │
│  Scikit-Learn ML | NDVI Compute (Rasterio)           │
├─────────────────────────────────────────────────────┤
│  LAYER 2 — DATABASES (FREE OPEN SOURCE via DOCKER)   │
│  PostGIS (Spatial DB) | Neo4j Community (Graph DB)   │
│  Redis (Message Broker)                              │
├─────────────────────────────────────────────────────┤
│  LAYER 1 — 100% FREE DATA INGESTION                  │
│  Govt Bhulekh | MS Planetary Computer | Open-Meteo   │
└─────────────────────────────────────────────────────┘
```

---

## 4. The $0 Tech Stack

### Mobile App & Frontend
| Component | Technology | Why it's $0 |
|---|---|---|
| Mobile App | React Native (Expo) | Expo Go is free for dev testing |
| Web Admin | React.js + Vite | Runs locally or on Vercel free tier |
| Maps | Leaflet.js + OSM | OpenStreetMap is 100% free |

### Backend API & Agents
| Component | Technology | Why it's $0 |
|---|---|---|
| Server | FastAPI (Python) | Open source |
| Voice Processing | **Groq API (Whisper)** or `faster-whisper` | Groq has a massive free tier; local is free |
| LLM / Agents | **Groq API (Llama 3 70B)** | Blazing fast, free tier perfect for hackathons |
| Local Tunneling | Ngrok | Free tier exposes local backend to Expo mobile app |

### ML, Data & Blockchain
| Component | Technology | Why it's $0 |
|---|---|---|
| Satellite Data | **Microsoft Planetary Computer STAC API** | Free open access to Sentinel-2 (no auth needed) |
| Weather Data | Open-Meteo API | Free, no API key required |
| Databases | PostGIS + Neo4j Community + Redis | Docker images are free |
| Blockchain | **Polygon Amoy Testnet** | Replaces deprecated Mumbai. Uses free testnet MATIC |

---

## 5. Dockerized Infrastructure

Everything runs on your local machine to eliminate cloud hosting costs.

### `docker-compose.yml` (Root Directory)
```yaml
version: '3.8'

services:
  postgres-db:
    image: postgis/postgis:15-3.3
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
      POSTGRES_DB: bhoominode
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data

  redis-broker:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  neo4j-graph:
    image: neo4j:5.12-community
    environment:
      NEO4J_AUTH: neo4j/password
    ports:
      - "7474:7474"
      - "7687:7687"

  fastapi-backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
    ports:
      - "8000:8000"
    env_file: ./backend/.env
    depends_on:
      - postgres-db
      - redis-broker

  celery-worker:
    build:
      context: ./backend
      dockerfile: Dockerfile
    command: celery -A core.tasks worker --loglevel=info
    env_file: ./backend/.env
    depends_on:
      - redis-broker
      - fastapi-backend

  react-web:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "5173:5173"
    environment:
      - VITE_API_URL=http://localhost:8000

volumes:
  pg_data:
```

### `backend/Dockerfile`
```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN apt-get update && apt-get install -y libpq-dev gcc gdal-bin
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
```

### `frontend/Dockerfile`
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host"]
```

---

## 6. Free Datasets & Data Sources

1. **Satellite (Sentinel-2):** Use Microsoft Planetary Computer `pystac-client`. It provides free Python access to Sentinel-2 imagery without needing to wait for Google Earth Engine approvals.
2. **Weather:** Open-Meteo API (`https://api.open-meteo.com/v1/forecast?latitude=X&longitude=Y&daily=precipitation_sum`).
3. **Soil/Land:** Download public CSVs/Shapefiles from data.gov.in or DILRMP and load them into your local PostGIS container.

---

## 7. Step-by-Step Build Plan

**Day 1: Zero-Cost Setup & Local Infrastructure**
1. Get Free Keys: Sign up for **Groq API** (takes 1 minute, free) and **Alchemy** (for Polygon Amoy RPC).
2. Start Docker: `docker-compose up -d postgres-db redis-broker neo4j-graph`.
3. Backend Setup: Create FastAPI skeleton with Groq API integration for Llama 3.
4. Download 1 Shapefile (e.g., Thanjavur district) and load into PostGIS.

**Day 2: AI Agents & Free Blockchain**
1. Write the Python code to fetch Sentinel-2 STAC data via Planetary Computer and calculate NDVI using `rasterio` and `numpy`.
2. Write Solidity Contracts (`LandNFT.sol`, `ClaimRegistry.sol`). Deploy to **Polygon Amoy Testnet** using free faucet MATIC.
3. Build the Groq-powered Agent logic.

**Day 3: Mobile + Web + Ngrok Wiring**
1. Run `ngrok http 8000` to expose your local FastAPI backend to the internet.
2. Build Mobile App (React Native): Hardcode the Ngrok URL. Use `@react-native-voice/voice` to capture audio.
3. Build Web Dashboard: Connect map to backend. Use Server-Sent Events (SSE) for the live AI Agent demo.

---

## 8. Backend API & Free Agents

### Core API Endpoints
| Method | Route | Input | Output |
|---|---|---|---|
| POST | `/api/mobile/voice-intent`| `{ audio_base64 }` | `{ intent, khasra }` (via Groq Whisper/Llama 3) |
| GET  | `/api/land/verify`        | `?khasra=` | `{ score, polygon, bhoomi_id }` |
| POST | `/api/claim/submit`       | `{ bhoomi_id, audio_base64 }`| `{ claim_id, background_job_id }` |
| GET  | `/api/claim/stream`       | `?claim_id=` | SSE stream for Web Dashboard |

### AI Agent Logic (Using Groq Llama-3-70b)
```python
import os
from groq import Groq

client = Groq(api_key=os.environ.get("GROQ_API_KEY"))

def extract_farmer_intent(transcribed_text):
    prompt = f"""
    Extract the following from the farmer's speech: intent (loan or claim), khasra_number.
    Text: {transcribed_text}
    Respond ONLY in valid JSON.
    """
    chat_completion = client.chat.completions.create(
        messages=[{"role": "user", "content": prompt}],
        model="llama3-70b-8192",
    )
    return chat_completion.choices[0].message.content
```

---

## 9. Frontend Interfaces (Web & Mobile)

### Screen 1: The Farmer Mobile App (React Native/Expo)
- **Home Screen:** High contrast, one massive Microphone Button.
- **Recording:** Uses native device microphone to generate a `.wav`/`.m4a` file. Sends via POST to FastAPI.
- **Passport Screen:** Displays the **BhoomiNode QR Code** (rendered locally using `react-native-qrcode-svg`), Land Score, and current polygon map.

### Screen 2: Web Live Fraud Intelligence Map (Admin)
- Full-screen Leaflet OpenStreetMap (Free).
- Heatmap dots drawn using GeoJSON served from PostGIS.

### Screen 3: AI Agent Live Demo (Web)
- Side-by-side terminal UI showing the **Fraud Agent** thinking.
- Streams steps over SSE: Fetching STAC Satellite → Computing NDVI → Checking Open-Meteo weather → Querying Amoy Testnet → Final Verdict.

---

## 10. Blockchain Layer (Testnet)
- **Network:** Polygon Amoy Testnet (RPC via Alchemy Free Tier).
- **Gas:** $0 (Use Amoy Testnet Faucet to fund your wallet).
- **Smart Contracts:** 
  - `LandNFT.sol`: Mints the land parcel.
  - `ClaimRegistry.sol`: Records AI Agent verdicts.
- **Storage:** Store GeoJSON off-chain (or use free Web3.Storage/IPFS) and put the CID in the NFT metadata.

---

## 11. Demo Flow for Judges (4 Minutes)

**Minute 1 — The Mobile App (Farmer Onboarding)**
> *Pull out phone. Open React Native Expo App. Screen mirrored to presentation.*
> "This is Ramesh. He presses this button."
> *Press mic. Speak: "I need to register my land, Khasra number 142."*
> "Our backend routes this to Groq's free tier for instant transcription. Our local ML fetches his boundary, checks soil health, and mints an NFT on the Polygon Amoy testnet for zero cost. Here is his Kisan Passport QR code."

**Minute 2 — The Bank & Map (Admin Web UI)**
> *Switch to Web Dashboard.*
> "Look at this heatmap. Red areas show massive crop failure claims. We generated this entire map using free Open-Meteo data and Microsoft Planetary Computer satellite data."

**Minute 3 — The Fraud Agent Live (Web Terminal)**
> "Someone just filed a drought claim. Let's watch the Llama 3 Fraud Agent verify it live."
> *Trigger SSE Stream.*
> "Step 1: Pulls Sentinel-2 satellite image. Step 2: Computes NDVI locally. Wait—satellite detects bare soil *before* the drought. Step 3: Checks blockchain—he filed the same claim last year."
> *Screen flashes Red: FRAUDULENT.*

**Minute 4 — The Pitch**
> "BhoomiNode is fully containerized, 100% open-source, and costs exactly zero dollars to run. We've replaced paperwork with voice, and manual verification with satellite AI. This is the free, scalable trust layer for Indian agriculture."

---

## Appendix — Quick Setup Commands

```bash
# 1. Start Docker Infrastructure
docker-compose up -d postgres-db redis-broker neo4j-graph

# 2. Get Free APIs
# - Get Groq API key: console.groq.com
# - Get Alchemy Polygon Amoy RPC: alchemy.com

# 3. Expose local API for Mobile App (in a new terminal)
npm install -g ngrok
ngrok http 8000
# (Copy the https URL and paste it into your React Native app's API_URL)

# 4. Start Mobile App
cd mobile-app
npx create-expo-app bhoomi-mobile
npm install @react-native-voice/voice react-native-qrcode-svg axios
npx expo start
```