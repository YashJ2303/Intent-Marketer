# IntentMarketer

**Privacy-First, Cookieless Intent-Based Ad Intelligence Platform**

IntentMarketer is a full-stack contextual advertising platform that infers real-time user purchase intent from on-session behavioral signals—without third-party cookies, device fingerprinting, or cross-site tracking. It combines an embeddable JavaScript tracking SDK, a Groq LLaMA 3.3 ad-feature extractor, a Python-trained Logistic Regression CTR model, a 3-phase hybrid ad ranking engine, and a role-based React analytics dashboard.

---

## Architecture

```text
+-----------------------------------+
|  Publisher Site + sdk.js          |
|  (Cookieless sessionStorage UUID) |
+-----------------------------------+
   |                          ^
   | POST /api/track (5s)     | GET /api/ads (15s)
   v                          |
+-------------------------------------------------------------------+
|                        Express.js API                             |
|                                                                   |
|  +-----------------------+    +--------------------------------+  |
|  | Intent Engine v2      |    | 3-Phase Hybrid Ad Ranker       |  |
|  | - Category affinity   |--->| 1. Contextual & keyword filter |  |
|  | - Intent velocity     |    | 2. Logistic Regression ML score|  |
|  | - Re-read & depth     |    | 3. Fatigue, CTR & exploration  |  |
|  +-----------------------+    +--------------------------------+  |
|                                  ^                     |          |
|  +-----------------------+       |                     v          |
|  | Groq SDK              |       |          +------------------+  |
|  | llama-3.3-70b         |-------+          | MongoDB /        |  |
|  +-----------------------+                  | In-Memory Store  |  |
|                                             +------------------+  |
+-------------------------------------------------------------------+
   ^                                                     ^
   | REST API + JWT                                      |
   v                                                     |
+-----------------------------------+     +-------------------------+
| React + Recharts Dashboard        |     | Python ML Pipeline      |
| (Admin / Advertiser / Publisher)  |     | (13 features -> JSON)   |
+-----------------------------------+     +-------------------------+
```

---

## Key Features

* **Cookieless Session Tracking (`sdk.js`):** Identifies sessions using ephemeral random UUIDs (`ses_` + `crypto.randomUUID()`) stored in `sessionStorage`. No cookies, no fingerprinting, and no cross-tab or cross-site tracking.
* **Real-Time Intent Engine (`intentEngine.js`):** Computes category affinity, recency-weighted page-type scores (`blog`, `landing`, `comparison`, `product`), intent velocity, and re-read signals to classify sessions into 4 intent stages:
  * `browsing` → `exploring` → `comparison shopper` → `potential buyer`
* **3-Phase Hybrid Ad Ranker (`adRanker.js`):**
  1. **Contextual Filtering:** Scores active ads on current category match, historical category affinity, intent-stage alignment, stemmed keyword/tag matches, and page-type signals.
  2. **ML Click-Probability Scoring:** Evaluates a 13-feature vector per `(session, ad)` pair using a standardized Logistic Regression model (`model.json`), blending `60%` contextual relevance, `25%` ML score, `15%` heuristic score, and keyword bonuses.
  3. **Statistical Adjustments:** Applies a 3-impression hard frequency cap per session, impression fatigue penalties, 7-day historical CTR boosts, intent-velocity boosts, and `±5%` exploration noise, returning human-readable `explanation.reasons`.
* **LLM-Powered Ad Metadata Extraction (`llmService.js`):** Uses Groq (`llama-3.3-70b-versatile`) with JSON-mode output—plus deterministic fallbacks—to extract product name, category, brand, price range, target intent stage, and matching keywords from raw ad copy.
* **Role-Based Analytics Dashboard:**
  * **Admin (`/admin`):** Platform overview, 14-day impression/click timelines, category performance, intent-stage CTR correlation, top-performing ads, Intent Intelligence monitor, and Ad Ranking inspector.
  * **Advertiser (`/adv`):** Campaign creation (with automatic LLM feature extraction) and ad performance analytics.
  * **Publisher (`/pub`):** Publisher earnings/impressions overview, analytics, and one-line SDK integration snippet.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (Dashboard)** | React 19, Vite, Tailwind CSS, Framer Motion, Recharts, React Router DOM |
| **Publisher Demo Site** | React 19, Vite, Tailwind CSS |
| **Backend & API** | Node.js, Express.js, JWT (`jsonwebtoken`), `bcryptjs`, Helmet, CORS, Morgan |
| **Database** | MongoDB, Mongoose ODM, `mongodb-memory-server` (automatic local fallback) |
| **AI & ML** | Groq SDK (`llama-3.3-70b-versatile`), Python (Logistic Regression + z-score scaler) |
| **Client SDK** | Vanilla JavaScript (`backend/sdk/sdk.js`) |

---

## Project Structure

```text
Intent Marketer/
├── backend/
│   ├── config/db.js              # MongoDB connection with in-memory fallback
│   ├── middleware/auth.js        # JWT auth & role-based access control
│   ├── ml/
│   │   ├── generate_dataset.py   # Exports MongoDB impressions or generates 5,000 synthetic rows
│   │   ├── train_model.py        # Trains Logistic Regression & exports model.json + features.json
│   │   ├── model.json            # Exported weights, intercept, scaler mean/scale, and metrics
│   │   └── features.json         # Ordered list of 13 model features
│   ├── models/                   # Mongoose schemas (Ad, AdMetric, Interaction, Session, User)
│   ├── routes/                   # Express routes (auth, track, ads, analytics, publisher, advertiser, retrain)
│   ├── sdk/sdk.js                # Embeddable cookieless publisher SDK
│   ├── seeds/seedAds.js          # Auto-seeding script for sample ads
│   ├── services/
│   │   ├── adRanker.js           # 3-phase hybrid ad ranking engine
│   │   ├── feedbackLoop.js       # Impression & click recording + AdMetric aggregation
│   │   ├── intentEngine.js       # Real-time session intent scoring
│   │   └── llmService.js         # Groq LLaMA 3.3 feature extraction + fallback
│   └── server.js                 # Express app entry point
├── frontend/                     # Admin, Advertiser & Publisher React dashboard (port 5173)
└── publisher-site/               # Sample publisher site embedding sdk.js (port 5174)
```

---

## ML Pipeline & Features

The CTR prediction model in `backend/ml/` uses **13 behavioral and contextual features**:

`pages_visited`, `time_spent`, `scroll_depth`, `category_match`, `intent_score`, `comparison_count`, `product_views`, `intent_velocity`, `reread_score`, `engagement_depth`, `hover_rate`, `max_scroll_depth`, `category_affinity_strength`

* **Data Generation (`generate_dataset.py`):** Connects to local MongoDB (`intentmarketer.interactions`) and exports real impression/click records when `50+` records exist; otherwise falls back to generating **5,000 synthetic samples** (`synthetic_data.csv`).
* **Training (`train_model.py`):** Standardizes features (z-score), splits `80/20` train/test, trains a **Logistic Regression** classifier (`lr=0.05`, `epochs=500`), and exports weights, scaler parameters, and evaluation metrics to `model.json`.
* **Live Retraining:** `POST /api/retrain` triggers dataset generation, model training, and hot-reloads `model.json` into `adRanker.js`.

---

## Getting Started

### Prerequisites
* **Node.js** (v18+ recommended)
* **Python 3.x** (only required if running or triggering the ML retraining pipeline; `pymongo` optional for real MongoDB export)
* **MongoDB** (optional—if local MongoDB at `127.0.0.1:27017` is unavailable, the backend automatically starts `mongodb-memory-server`)

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (optional defaults are provided for local dev):

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/intentmarketer
JWT_SECRET=your-secret-key
GROQ_API_KEY=your-groq-api-key   # Optional: falls back to heuristic extraction if omitted
```

Start the backend server (auto-seeds sample ads on an empty database):

```bash
npm run dev
```

* API & Health Check: `http://localhost:5000/api/health`
* Embeddable SDK: `http://localhost:5000/sdk.js`

### 2. Frontend Dashboard Setup

```bash
cd frontend
npm install
npm run dev
```

Runs at `http://localhost:5173`.

### 3. Publisher Demo Site Setup

```bash
cd publisher-site
npm install
npm run dev
```

Runs at `http://localhost:5174` and embeds `<script src="http://localhost:5000/sdk.js" data-api="http://localhost:5000" async></script>`.

### 4. (Optional) Regenerate Dataset & Retrain ML Model

```bash
cd backend
npm run generate-data
npm run train-model
```

---

## Key API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health and version check |
| `POST` | `/api/auth/signup`, `/api/auth/login` | User registration & JWT authentication (`admin`, `advertiser`, `publisher`) |
| `POST` | `/api/track` | Ingests cookieless SDK session events & updates intent state |
| `GET` | `/api/ads` | Returns top-ranked ads for a `session_id` with explanation reasons |
| `POST` | `/api/ads` | Creates a new ad and extracts structured features via Groq LLM |
| `GET` | `/api/analytics/overview` | Platform-wide impressions, clicks, CTR, active sessions, and active ads |
| `GET` | `/api/analytics/timeline` | Daily time-series impressions, clicks, and CTR |
| `GET` | `/api/analytics/by-category` | Performance breakdown across ad categories |
| `GET` | `/api/analytics/intent-ctr` | Impressions, clicks, and CTR segmented by intent stage |
| `GET` | `/api/analytics/intent-distribution` | Session count and average intent score per stage |
| `GET` | `/api/analytics/top-ads` | Top-performing ads by clicks and CTR |
| `POST` | `/api/retrain` | Runs `generate_dataset.py` + `train_model.py` and reloads `model.json` |

---

## Embedding the SDK

Add the script tag and an ad container to any publisher page:

```html
<div id="ad-slot"></div>
<script src="http://localhost:5000/sdk.js" data-api="http://localhost:5000" async></script>
```
