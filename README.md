# 🌲 Habitat - Adaptive Reforestation Platform

<div align="center">

![Habitat Banner](https://img.shields.io/badge/🌲_Habitat-Reforestation_Platform-228B22?style=for-the-badge&labelColor=0d1117)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![AI Powered](https://img.shields.io/badge/AI_Powered-FF6F61?style=for-the-badge&logo=openai&logoColor=white)

### 🌍 **A GIS-powered intelligent reforestation planning and monitoring platform**

_🏆 Built for TSec Hacks Hackathon_

[🚀 Features](#-key-features) • [🏗️ Architecture](#️-system-architecture) • [📸 Screenshots](#-screenshots--demo) • [🛠️ Setup](#-quick-start)

---

### 🌟 **Transform Deforested Lands into Thriving Ecosystems**

</div>

---

## 📸 Screenshots & Demo

<div align="center">

### 🗺️ **Main Dashboard - Planning Phase**

_Interactive map view with India-centric focus, forest zone overlays, and sector analysis_

![Planning Phase - Main Dashboard](Images/Screenshot%202026-02-05%20102515.png)

> 📍 **What's happening here?**  
> The main dashboard shows an interactive Leaflet map centered on India. Users can click anywhere on the map to analyze that location. The left panel displays the map with forest zone overlays (Western Ghats, Eastern Ghats, Central Highlands shown in different colors). The right panel shows sector analysis controls where users can input coordinates and radius for detailed analysis.

---

### 📊 **Ecosystem Monitoring Dashboard**

_Real-time health metrics, NDVI analysis, and environmental indicators_

![Monitoring Dashboard](Images/Screenshot%202026-02-05%20102756.png)

> 📈 **What's happening here?**  
> After selecting a location, the monitoring phase displays a comprehensive ecosystem health score (0-100) calculated using a weighted formula. Six key metrics are shown: NDVI (vegetation), Moisture Index, Temperature, Air Quality Index (AQI), Forest Cover %, and Soil pH. Each metric card shows current values with color-coded status indicators and impact warnings when values are outside optimal ranges.

---

### 📉 **Historical Trends & Analysis**

_12-month historical data visualization with trend charts_

![Trends and Historical Analysis](Images/Screenshot%202026-02-05%20102923.png)

> 📊 **What's happening here?**  
> This view shows historical ecosystem data over 12 months using Recharts visualization. The trends chart helps users identify patterns in NDVI, moisture, temperature, and other metrics over time. This historical context is crucial for understanding seasonal variations and detecting long-term degradation or improvement in ecosystem health.

---

### ⚠️ **Risk Advisory & Species Recommendations**

_AI-powered risk assessment with drought/flood predictions and species suggestions_

![Risk Advisory Panel](Images/Screenshot%202026-02-05%20103045.png)

> 🌡️ **What's happening here?**  
> The Risk Advisory panel analyzes current conditions to predict potential risks (drought, flood, heat wave). Based on the analysis, the system recommends suitable tree species for reforestation with suitability scores. For example, Neem might show 92% suitability for drought-prone areas. The panel also suggests actionable solutions like irrigation methods and soil management techniques.

---

### 🔬 **Calamity Simulation**

_Model the impact of natural disasters on your reforestation plans_

![Calamity Simulator](Images/Screenshot%202026-02-05%20103115.png)

> 🌪️ **What's happening here?**  
> The Simulation phase allows users to model "what-if" scenarios. Select a calamity type (drought, flood, heat wave, frost, or pest outbreak), set severity (0-100%), and duration (weeks). The system simulates the impact on planted species, showing survival rates, recovery time estimates, and mitigation recommendations. This helps planners prepare contingency strategies.

---

### 🤖 **AI Chat Assistant**

_Natural language interface for ecosystem queries and recommendations_

![AI Chat Interface](Images/Screenshot%202026-02-05%20103501.png)

> 💬 **What's happening here?**  
> The AI Chat assistant (powered by OpenAI GPT-4 or Google Gemini) provides a conversational interface. Users can ask questions like "What trees should I plant here?" or "What's the current NDVI for this region?". The AI has tool-calling capabilities to fetch real-time data and provide context-aware, actionable recommendations.

</div>

---

## 📋 Table of Contents

| #   | Section                                          | Description                        |
| --- | ------------------------------------------------ | ---------------------------------- |
| 1   | [🎯 Overview](#-overview)                        | What is Habitat and why it matters |
| 2   | [✨ Key Features](#-key-features)                | All platform capabilities          |
| 3   | [🏗️ System Architecture](#️-system-architecture) | Technical design & data flow       |
| 4   | [🚀 User Journey](#-user-journey-flow)           | Step-by-step usage guide           |
| 5   | [📊 Phase Details](#-phase-breakdown)            | Deep dive into each phase          |
| 6   | [🔌 API Reference](#-api-endpoints)              | All available endpoints            |
| 7   | [🛠️ Tech Stack](#️-tech-stack)                   | Technologies used                  |
| 8   | [⚡ Quick Start](#-quick-start)                  | Get running in minutes             |
| 9   | [🔑 API Keys](#-api-keys-setup)                  | External service configuration     |

---

## 🎯 Overview

**Habitat** is an intelligent, GIS-powered adaptive reforestation platform that helps environmental planners, researchers, and organizations make data-driven decisions for ecosystem restoration in India.

The platform combines **real-time satellite imagery**, **weather data**, **soil analysis**, and **AI-powered recommendations** to provide comprehensive reforestation planning, monitoring, and prediction capabilities.

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                           🌲 HABITAT PLATFORM 🌲                               ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║   📍 SELECT LOCATION      →     📊 ANALYZE DATA      →     🌱 PLAN & MONITOR  ║
║   ═════════════════           ═══════════════            ════════════════    ║
║   • Click on map              • Satellite imagery        • View health score  ║
║   • Enter coordinates         • Weather data             • Track metrics      ║
║   • Define radius             • Soil composition         • Get AI advice      ║
║                               • Forest cover             • Simulate scenarios ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

### 💡 Why Habitat?

| Problem                          | Habitat's Solution                |
| -------------------------------- | --------------------------------- |
| 🌍 Unplanned reforestation fails | 📊 Data-driven site selection     |
| 🌡️ No real-time monitoring       | 📡 Live satellite & weather feeds |
| 🌪️ Unprepared for calamities     | 🔬 Simulation & risk prediction   |
| 🤔 Species selection guesswork   | 🤖 AI-powered recommendations     |

---

## ✨ Key Features

### 🗺️ **Phase 1: Planning**

| Feature              | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| 🗺️ Interactive Map   | India-centric Leaflet map with click-to-analyze             |
| 🟢 Forest Overlays   | GeoJSON layers for Western/Eastern Ghats, Central Highlands |
| 📍 Location Analysis | Instant data fetch for any coordinates                      |
| 🌲 Species Selection | AI-recommended trees based on conditions                    |
| 📌 Site Marking      | Mark and track afforestation sites                          |

### 📊 **Phase 2: Monitoring**

| Feature            | Description                                 |
| ------------------ | ------------------------------------------- |
| 💚 Health Score    | Weighted ecosystem score (0-100)            |
| 📈 6 Key Metrics   | NDVI, Moisture, Temp, AQI, Forest Cover, pH |
| ⚠️ Impact Warnings | Color-coded alerts for out-of-range values  |
| 📉 12-Month Trends | Historical visualization with Recharts      |
| 🚨 Risk Advisory   | Drought/Flood/Heat predictions              |

### 🔬 **Phase 3: Simulation**

| Feature            | Description                                     |
| ------------------ | ----------------------------------------------- |
| 🌪️ Calamity Types  | Drought, Flood, Heat Wave, Frost, Pest Outbreak |
| 📉 Impact Modeling | Species survival rate predictions               |
| ⏱️ Recovery Time   | Estimated recovery periods                      |
| 💡 Mitigation Tips | Actionable recommendations                      |

### 🔮 **Phase 4: Prediction**

| Feature           | Description                            |
| ----------------- | -------------------------------------- |
| 🔮 AI Forecasts   | Machine learning ecosystem predictions |
| 📈 NDVI Trends    | 3-12 month vegetation forecasts        |
| ⚠️ Risk Factors   | Seasonal risk analysis                 |
| 🌳 Carbon Capture | 5-20 year sequestration estimates      |

### 🤖 **AI Assistant**

| Feature             | Description                       |
| ------------------- | --------------------------------- |
| 💬 Natural Language | Chat in plain English/Hindi       |
| 🔧 Tool Calling     | Real-time data fetching           |
| 🎯 Context Aware    | Location-specific recommendations |

---

## 🏗️ System Architecture

### 🔄 High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph Frontend["🖥️ FRONTEND (Next.js App Router)"]
        UI["⚛️ React Components"]
        Map["🗺️ Leaflet Map Canvas"]
        Charts["📊 Recharts Visualization"]

        UI --> Map
        UI --> Charts
    end

    subgraph APIRoutes["⚡ NEXT.JS API ROUTES"]
        Monitoring["📊 /api/monitoring"]
        Satellite["🛰️ /api/satellite"]
        Weather["🌤️ /api/weather"]
        Soil["🌱 /api/soil"]
        Species["🌲 /api/species"]
        Predictions["🔮 /api/predictions"]
        Chat["🤖 /api/chat"]
        Sector["📍 /api/sector"]
    end

    subgraph ExternalAPIs["🌐 EXTERNAL DATA SOURCES"]
        Sentinel["🛰️ Sentinel Hub<br/>(NDVI/NDMI Satellite)"]
        OpenWeather["⛅ OpenWeather API<br/>(Weather Data)"]
        SoilGrids["🌱 SoilGrids API<br/>(Soil Composition)"]
        GFW["🌳 Global Forest Watch<br/>(Deforestation Alerts)"]
        OpenAI["🤖 OpenAI/Gemini<br/>(AI Chat)"]
    end

    Frontend --> APIRoutes
    APIRoutes --> ExternalAPIs
```

---

## 🚀 User Journey Flow

```mermaid
flowchart LR
    subgraph Start["🏠 START"]
        A[👤 User Opens App]
    end

    subgraph Planning["📍 PLANNING PHASE"]
        B[🗺️ View India Map]
        C[📍 Click Location]
        D[🔍 Analyze Sector]
    end

    subgraph Monitoring["📊 MONITORING PHASE"]
        G[💚 View Health Score]
        H[📈 Check Metrics]
        K[🚨 Risk Advisory]
    end

    subgraph Simulation["🔬 SIMULATION"]
        L[🌪️ Select Calamity]
        N[▶️ Run Simulation]
    end

    subgraph Prediction["🔮 PREDICTION"]
        Q[🔮 AI Forecasts]
        S[📋 Plan Actions]
    end

    A --> B --> C --> D
    D --> G --> H --> K
    K --> L --> N
    N --> Q --> S
```

---

## 🔄 Data Flow

### 📡 Data Flow Sequence

```mermaid
sequenceDiagram
    participant 👤 as User
    participant 🖥️ as Frontend
    participant ⚡ as API Routes
    participant 🌤️ as OpenWeather
    participant 🌱 as SoilGrids
    participant 🛰️ as Sentinel Hub
    participant 🌳 as Global Forest Watch

    👤->>🖥️: Click on map location
    🖥️->>⚡: GET /api/monitoring?lat=X&lng=Y

    par 📡 Parallel API Calls
        ⚡->>🌤️: Fetch weather data
        ⚡->>🌱: Fetch soil composition
        ⚡->>🛰️: Fetch NDVI/NDMI
        ⚡->>🌳: Fetch forest cover
    end

    🌤️-->>⚡: Temperature, humidity, rainfall
    🌱-->>⚡: pH, nitrogen, phosphorus
    🛰️-->>⚡: Vegetation index
    🌳-->>⚡: Deforestation alerts

    ⚡->>⚡: 🧮 Calculate health score
    ⚡->>⚡: ⚠️ Calculate risk advisory
    ⚡->>⚡: 🌲 Generate recommendations

    ⚡-->>🖥️: Complete monitoring data
    🖥️-->>👤: Display dashboard
```

**Health Score Formula:** `NDVI×25% + Moisture×20% + Temp×15% + AQI×10% + Forest×20% + Soil×10%`

---

## 📋 Phase Breakdown

### 📍 Phase 1: Planning

| Feature               | Icon | Description                                                 |
| --------------------- | ---- | ----------------------------------------------------------- |
| **Map View**          | 🗺️   | Interactive Leaflet map centered on India                   |
| **Forest Overlays**   | 🌳   | GeoJSON layers for Western/Eastern Ghats, Central Highlands |
| **Location Analysis** | 📍   | Click-to-analyze with instant data fetch                    |
| **Species Selection** | 🌲   | AI-recommended species based on conditions                  |
| **Site Marking**      | 📌   | Mark and track afforestation sites                          |

### 📊 Phase 2: Monitoring

| Metric              | Weight | Source       | Status Thresholds  |
| ------------------- | ------ | ------------ | ------------------ | ---------- | ---------- |
| 🌿 **NDVI**         | 25%    | Sentinel Hub | 🔴 < 0.3           | 🟡 0.3-0.6 | 🟢 > 0.6   |
| 💧 **Moisture**     | 20%    | Calculated   | 🔴 < 30% / > 80%   | 🟡 30-40%  | 🟢 40-70%  |
| 🌡️ **Temperature**  | 15%    | OpenWeather  | 🔴 < 15°C / > 35°C | 🟡 15-20°C | 🟢 20-30°C |
| 💨 **AQI**          | 10%    | OpenWeather  | 🔴 > 150           | 🟡 100-150 | 🟢 < 100   |
| 🌳 **Forest Cover** | 20%    | GFW          | 🔴 < 20%           | 🟡 20-40%  | 🟢 > 40%   |
| 🌱 **Soil pH**      | 10%    | SoilGrids    | 🔴 < 5.5 / > 8.0   | 🟡 5.5-6.0 | 🟢 6.0-7.5 |

### 🔬 Phase 3: Simulation

| Calamity Type     | Icon | Impact Factors                                 |
| ----------------- | ---- | ---------------------------------------------- |
| **Drought**       | ☀️   | -40% survival, extended recovery, water stress |
| **Flood**         | 🌊   | Root rot risk, soil erosion, nutrient washout  |
| **Heat Wave**     | 🔥   | Leaf scorch, transpiration stress, growth halt |
| **Frost**         | ❄️   | Cell damage, dormancy trigger, tip burn        |
| **Pest Outbreak** | 🐛   | Defoliation, bark damage, disease spread       |

### 🔮 Phase 4: Prediction

| Prediction Type          | Icon | Timeframe   | Methodology                           |
| ------------------------ | ---- | ----------- | ------------------------------------- |
| **NDVI Trend**           | 📈   | 3-12 months | Historical pattern + climate forecast |
| **Risk Factors**         | ⚠️   | Seasonal    | Weather models + historical events    |
| **Carbon Sequestration** | 🌍   | 5-20 years  | Growth models + species factors       |

---

## 🔌 API Endpoints

| Endpoint           | Method | Icon | Description                            |
| ------------------ | ------ | ---- | -------------------------------------- |
| `/api/monitoring`  | GET    | 📊   | Full ecosystem metrics + risk advisory |
| `/api/satellite`   | GET    | 🛰️   | NDVI/NDMI satellite analysis           |
| `/api/weather`     | GET    | 🌤️   | Current weather + forecast             |
| `/api/soil`        | GET    | 🌱   | Soil composition data                  |
| `/api/species`     | GET    | 🌲   | Species recommendations                |
| `/api/predictions` | GET    | 🔮   | AI-powered forecasts                   |
| `/api/sector`      | POST   | 📍   | Comprehensive sector analysis          |
| `/api/simulation`  | POST   | 🔬   | Calamity impact simulation             |
| `/api/chat`        | POST   | 🤖   | AI chat assistant                      |
| `/api/report`      | GET    | 📄   | Generate PDF report                    |

---

## 🛠️ Tech Stack

| Category             | Technology                   | Description                     |
| -------------------- | ---------------------------- | ------------------------------- |
| ⚛️ **Framework**     | Next.js 16                   | React framework with App Router |
| 📝 **Language**      | TypeScript                   | Type-safe JavaScript            |
| 🎨 **Frontend**      | React 19 + Tailwind CSS      | Modern UI development           |
| 🧩 **UI Components** | shadcn/ui + Radix UI         | Accessible component library    |
| 🗺️ **Mapping**       | Leaflet.js + React-Leaflet   | Interactive maps                |
| 📊 **Charts**        | Recharts                     | Data visualization              |
| 🤖 **AI**            | OpenAI GPT-4 / Google Gemini | Intelligent recommendations     |
| 🛰️ **Satellite**     | Sentinel Hub API             | NDVI/NDMI imagery               |
| 🌤️ **Weather**       | OpenWeather API              | Real-time weather data          |
| 🌱 **Soil Data**     | SoilGrids API                | Soil composition analysis       |
| 🌳 **Forest Data**   | Global Forest Watch API      | Deforestation monitoring        |

---

## ⚡ Quick Start

### 📋 Prerequisites

| Requirement           | Version   | Check Command    |
| --------------------- | --------- | ---------------- |
| 📦 Node.js            | 18+       | `node --version` |
| 📦 pnpm (recommended) | Latest    | `pnpm --version` |
| 🔑 API Keys           | See below | -                |

### 🚀 Installation Steps

```bash
# 1️⃣ Clone repository
git clone https://github.com/vikasp07/hack-i.git
cd hack-i

# 2️⃣ Install dependencies
pnpm install

# 3️⃣ Configure environment
cp .env.example .env
# 📝 Edit .env with your API keys (see below)

# 4️⃣ Run development server
pnpm dev
```

### 🌐 Open in Browser

```
http://localhost:3000
```

### 🏗️ Production Build

```bash
# Build for production
pnpm build

# Start production server
pnpm start
```

---

## 🔑 API Keys Setup

### 📋 Required Services

| Service                    | Purpose               | Required           | Get Key                                                     |
| -------------------------- | --------------------- | ------------------ | ----------------------------------------------------------- |
| 🛰️ **Sentinel Hub**        | Satellite NDVI/NDMI   | ✅ Yes             | [sentinel-hub.com](https://www.sentinel-hub.com/)           |
| 🌤️ **OpenWeather**         | Weather data          | ✅ Yes             | [openweathermap.org](https://openweathermap.org/api)        |
| 🤖 **OpenAI**              | AI chat               | ✅ Yes (or Gemini) | [platform.openai.com](https://platform.openai.com/)         |
| 🤖 **Google AI**           | AI chat (alternative) | ⚪ Optional        | [ai.google.dev](https://ai.google.dev/)                     |
| 🌳 **Global Forest Watch** | Forest data           | ⚪ Optional        | [globalforestwatch.org](https://www.globalforestwatch.org/) |

### 📝 Environment Variables

Create a `.env` file:

```env
# Required
SENTINELHUB_CLIENT_ID=your_client_id
SENTINELHUB_CLIENT_SECRET=your_client_secret
OPENWEATHER_API_KEY=your_api_key
OPENAI_API_KEY=your_api_key

# Optional
GOOGLE_AI_API_KEY=your_gemini_key
GFW_API_KEY=your_gfw_key
AI_PROVIDER=openai  # or "gemini"
```

---

## 🧮 Health Score

**Formula:** `NDVI×25% + Moisture×20% + Temp×15% + AQI×10% + Forest×20% + Soil×10%`

| Score | Status | Meaning |
|-------|--------|---------|
| **70-100** | 🟢 Excellent | Healthy ecosystem |
| **40-69** | 🟡 Moderate | Needs monitoring |
| **0-39** | 🔴 Critical | Urgent action needed |

---

## 📁 Project Structure

```
🌲 Habitat/
├── 📱 app/              # Next.js App Router + API routes
├── 🧩 components/
│   ├── habitat/        # Health gauge, Map, Charts, AI Chat
│   └── ui/             # shadcn/ui components
├── 📚 lib/              # API clients, utilities, types
├── 📸 Images/           # Screenshots
└── 📖 README.md
```

---

## 📜 License

MIT License - see [LICENSE](LICENSE) for details.

---

<div align="center">

### Built with ❤️ for **🏆 TSec Hacks Hackathon**

🌲 **Making the world greener, one data point at a time.** 🌲

**[⬆️ Back to Top](#-habitat---adaptive-reforestation-platform)**

</div>
