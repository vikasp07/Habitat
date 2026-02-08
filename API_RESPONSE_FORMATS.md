# 📊 API Response Formats - Complete Guide

## Overview

This document shows the **EXACT** format of data returned by each API endpoint.

---

## 🌤️ 1. Weather API

### Endpoint
```
GET /api/weather?lat=19.076&lon=72.878
```

### Response Format
```json
{
  "success": true,
  "data": {
    "temp": 29.5,              // Temperature in Celsius
    "humidity": 78,            // Humidity percentage (0-100)
    "rainfall": 12.3,          // Rainfall in mm
    "wind": 4.5,               // Wind speed in m/s
    "conditions": "partly cloudy",  // Weather description
    "pressure": 1013,          // Atmospheric pressure in hPa
    "visibility": 10           // Visibility in km
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  data: {
    temp: number;           // float, 1 decimal
    humidity: number;       // integer, 0-100
    rainfall: number;       // float, 1 decimal
    wind: number;          // float, 1 decimal
    conditions: string;    // text description
    pressure: number;      // integer
    visibility: number;    // float
  }
}
```

### Example Values
```json
{
  "success": true,
  "data": {
    "temp": 28.5,
    "humidity": 65,
    "rainfall": 0,
    "wind": 3.2,
    "conditions": "clear sky",
    "pressure": 1012,
    "visibility": 10
  }
}
```

---

## 🌱 2. Soil API

### Endpoint
```
GET /api/soil?lat=19.076&lon=72.878
```

### Response Format
```json
{
  "success": true,
  "data": {
    "clay": 25.3,              // Clay percentage
    "sand": 32.6,              // Sand percentage
    "silt": 42.1,              // Silt percentage
    "pH": 6.8,                 // Soil pH (0-14)
    "nitrogen": 3.2,           // Nitrogen in g/kg
    "organic_carbon": 22.5,    // Organic carbon in g/kg
    "cec": 15.4,               // Cation Exchange Capacity in mmol(c)/kg
    "bulk_density": 1.3        // Bulk density in g/cm³
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  data: {
    clay: number;           // float, 1 decimal, 0-100%
    sand: number;           // float, 1 decimal, 0-100%
    silt: number;           // float, 1 decimal, 0-100%
    pH: number;             // float, 1 decimal, 0-14
    nitrogen: number;       // float, 1 decimal, g/kg
    organic_carbon: number; // float, 1 decimal, g/kg
    cec: number;           // float, 1 decimal, mmol(c)/kg
    bulk_density: number;  // float, 1 decimal, g/cm³
  }
}
```

### Example Values
```json
{
  "success": true,
  "data": {
    "clay": 28.5,
    "sand": 35.2,
    "silt": 36.3,
    "pH": 7.2,
    "nitrogen": 2.8,
    "organic_carbon": 18.6,
    "cec": 12.3,
    "bulk_density": 1.4
  }
}
```

---

## 🦋 3. Species API

### Endpoint
```
GET /api/species?lat=19.076&lon=72.878&radius=50
```

### Response Format
```json
{
  "success": true,
  "data": {
    "total_observations": 1247,      // Total number of observations
    "unique_species": 156,           // Number of unique species
    "observations": [                // Array of species observations
      {
        "scientificName": "Ficus religiosa",
        "commonName": "Sacred Fig",
        "kingdom": "Plantae",
        "family": "Moraceae",
        "count": 45
      },
      {
        "scientificName": "Azadirachta indica",
        "commonName": "Neem",
        "kingdom": "Plantae",
        "family": "Meliaceae",
        "count": 38
      }
    ],
    "plant_species": [               // Array of plant scientific names
      "Ficus religiosa",
      "Azadirachta indica",
      "Mangifera indica"
    ],
    "tree_species": [                // Array of tree scientific names
      "Ficus religiosa",
      "Mangifera indica",
      "Tectona grandis"
    ]
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  data: {
    total_observations: number;    // integer
    unique_species: number;        // integer
    observations: Array<{
      scientificName: string;
      commonName?: string;         // optional
      kingdom: string;
      family?: string;             // optional
      count: number;               // integer
    }>;
    plant_species: string[];       // array of scientific names
    tree_species: string[];        // array of scientific names
  }
}
```

### Example Values
```json
{
  "success": true,
  "data": {
    "total_observations": 856,
    "unique_species": 124,
    "observations": [
      {
        "scientificName": "Ficus religiosa",
        "commonName": "Sacred Fig",
        "kingdom": "Plantae",
        "family": "Moraceae",
        "count": 32
      }
    ],
    "plant_species": [
      "Ficus religiosa",
      "Azadirachta indica"
    ],
    "tree_species": [
      "Ficus religiosa"
    ]
  }
}
```

---

## 🌲 4. Forest API

### Endpoint
```
GET /api/forest?lat=19.076&lon=72.878
```

### Response Format
```json
{
  "success": true,
  "data": {
    "forest_cover": 67.3,          // Forest cover percentage (0-100)
    "tree_cover_loss": 12.5,       // Tree cover loss in hectares
    "alerts": 2,                   // Number of deforestation alerts
    "deforestation_rate": 0.54,    // Deforestation rate in ha/year
    "protected_areas": false       // Boolean: in protected area
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  data: {
    forest_cover: number;        // float, 1 decimal, 0-100%
    tree_cover_loss: number;     // float, 1 decimal, hectares
    alerts: number;              // integer, count
    deforestation_rate: number;  // float, 2 decimals, ha/year
    protected_areas: boolean;    // true/false
  }
}
```

### Example Values
```json
{
  "success": true,
  "data": {
    "forest_cover": 42.8,
    "tree_cover_loss": 8.3,
    "alerts": 5,
    "deforestation_rate": 0.36,
    "protected_areas": false
  }
}
```

---

## 🌿 5. NDVI API

### Endpoint
```
GET /api/ndvi?lat=19.076&lon=72.878&radius=1
```

### Response Format
```json
{
  "success": true,
  "data": {
    "ndvi": 0.742,                 // NDVI value (-1 to 1)
    "ndmi": 0.456,                 // NDMI value (-1 to 1)
    "evi": 0.623,                  // EVI value (-1 to 3)
    "source": "Sentinel-2 L2A",    // Data source
    "date": "2024-01-15T00:00:00Z", // ISO 8601 date
    "cloud_coverage": 5.2          // Cloud coverage percentage
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  data: {
    ndvi: number;           // float, 3 decimals, -1 to 1
    ndmi: number;           // float, 3 decimals, -1 to 1
    evi: number;            // float, 3 decimals, -1 to 3
    source: string;         // text
    date: string;           // ISO 8601 datetime
    cloud_coverage: number; // float, 2 decimals, 0-100%
  }
}
```

### NDVI Value Interpretation
```
-1.0 to 0.0  = Water, bare soil, rock
 0.0 to 0.2  = Sparse vegetation, urban areas
 0.2 to 0.4  = Grassland, shrubs
 0.4 to 0.6  = Moderate vegetation
 0.6 to 0.8  = Dense vegetation, healthy forest
 0.8 to 1.0  = Very dense vegetation
```

### Example Values
```json
{
  "success": true,
  "data": {
    "ndvi": 0.685,
    "ndmi": 0.423,
    "evi": 0.578,
    "source": "Sentinel-2 L2A",
    "date": "2024-01-12T00:00:00Z",
    "cloud_coverage": 8.5
  }
}
```

---

## 🤖 6. AI Recommendation API

### Endpoint
```
POST /api/ai/recommendation
Content-Type: application/json

{
  "weather": {...},
  "soil": {...},
  "species": {...},
  "forest": {...},
  "ndvi": {...},
  "coordinates": {"lat": 19.076, "lon": 72.878}
}
```

### Response Format
```json
{
  "success": true,
  "data": {
    "summary": "This area shows moderate forest cover with good soil conditions. The NDVI indicates healthy vegetation, but recent deforestation alerts suggest monitoring is needed.",
    "priority_actions": [
      "Implement soil conservation measures",
      "Plant native drought-resistant species",
      "Monitor deforestation alerts closely"
    ],
    "species_recommendations": [
      "Azadirachta indica (Neem)",
      "Ficus religiosa (Sacred Fig)",
      "Tectona grandis (Teak)"
    ],
    "risk_assessment": "Moderate risk due to recent deforestation alerts and seasonal rainfall variability",
    "timeline": "6-12 months for initial restoration phase, 3-5 years for full establishment",
    "confidence": 0.85
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  data: {
    summary: string;                    // 2-3 sentences
    priority_actions: string[];         // array of action items
    species_recommendations: string[];  // array of species names
    risk_assessment: string;            // risk description
    timeline: string;                   // timeline description
    confidence: number;                 // float, 0-1
  }
}
```

### Example Values
```json
{
  "success": true,
  "data": {
    "summary": "The location has excellent soil pH and organic matter content, supporting diverse vegetation. Current NDVI of 0.68 indicates healthy forest cover.",
    "priority_actions": [
      "Maintain existing forest cover",
      "Introduce native species for biodiversity",
      "Establish monitoring stations"
    ],
    "species_recommendations": [
      "Mangifera indica (Mango)",
      "Terminalia arjuna (Arjun)",
      "Dalbergia sissoo (Rosewood)"
    ],
    "risk_assessment": "Low risk with stable conditions and no recent alerts",
    "timeline": "3-6 months for planning, 1-2 years for implementation",
    "confidence": 0.92
  }
}
```

---

## 🎯 7. Full Report API (MASTER ENDPOINT)

### Endpoint
```
GET /api/report/full?lat=19.076&lon=72.878
```

### Complete Response Format
```json
{
  "success": true,
  "timestamp": "2024-01-15T10:30:45.123Z",
  "coordinates": {
    "lat": 19.076,
    "lon": 72.878
  },
  "processing_time_ms": 4523,
  "data": {
    "weather": {
      "temp": 29.5,
      "humidity": 78,
      "rainfall": 12.3,
      "wind": 4.5,
      "conditions": "partly cloudy",
      "pressure": 1013,
      "visibility": 10
    },
    "soil": {
      "clay": 25.3,
      "sand": 32.6,
      "silt": 42.1,
      "pH": 6.8,
      "nitrogen": 3.2,
      "organic_carbon": 22.5,
      "cec": 15.4,
      "bulk_density": 1.3
    },
    "species": {
      "total_observations": 1247,
      "unique_species": 156,
      "observations": [
        {
          "scientificName": "Ficus religiosa",
          "commonName": "Sacred Fig",
          "kingdom": "Plantae",
          "family": "Moraceae",
          "count": 45
        }
      ],
      "plant_species": ["Ficus religiosa", "Azadirachta indica"],
      "tree_species": ["Ficus religiosa", "Mangifera indica"]
    },
    "forest": {
      "forest_cover": 67.3,
      "tree_cover_loss": 12.5,
      "alerts": 2,
      "deforestation_rate": 0.54,
      "protected_areas": false
    },
    "ndvi": {
      "ndvi": 0.742,
      "ndmi": 0.456,
      "evi": 0.623,
      "source": "Sentinel-2 L2A",
      "date": "2024-01-15T00:00:00Z",
      "cloud_coverage": 5.2
    },
    "ai_recommendation": {
      "summary": "This area shows moderate forest cover...",
      "priority_actions": [
        "Implement soil conservation measures",
        "Plant native drought-resistant species"
      ],
      "species_recommendations": [
        "Azadirachta indica (Neem)",
        "Ficus religiosa (Sacred Fig)"
      ],
      "risk_assessment": "Moderate risk due to recent alerts",
      "timeline": "6-12 months for initial phase",
      "confidence": 0.85
    }
  },
  "metadata": {
    "sources": {
      "weather": "OpenWeatherMap",
      "soil": "SoilGrids (ISRIC)",
      "species": "GBIF",
      "forest": "Global Forest Watch",
      "ndvi": "Sentinel Hub (Sentinel-2)",
      "ai": "OpenAI GPT-4"
    },
    "data_quality": "REAL",
    "fallback_used": false
  }
}
```

### Data Types
```typescript
{
  success: boolean;
  timestamp: string;              // ISO 8601 datetime
  coordinates: {
    lat: number;
    lon: number;
  };
  processing_time_ms: number;     // integer, milliseconds
  data: {
    weather: WeatherData;
    soil: SoilData;
    species: SpeciesData;
    forest: ForestData;
    ndvi: NDVIData;
    ai_recommendation: AIRecommendation;
  };
  metadata: {
    sources: {
      weather: string;
      soil: string;
      species: string;
      forest: string;
      ndvi: string;
      ai: string;
    };
    data_quality: "REAL" | "SIMULATED";
    fallback_used: boolean;
  };
}
```

---

## ❌ Error Response Format

### All Endpoints Return Errors in This Format

```json
{
  "success": false,
  "error": "Error message describing what went wrong"
}
```

### Common Error Examples

#### Missing Parameters
```json
{
  "success": false,
  "error": "Missing required parameters: lat and lon"
}
```

#### Invalid Coordinates
```json
{
  "success": false,
  "error": "Invalid coordinates. Lat must be -90 to 90, lon must be -180 to 180"
}
```

#### Missing API Key
```json
{
  "success": false,
  "error": "OPENWEATHER_API_KEY is not configured. Please add it to .env file."
}
```

#### API Call Failed
```json
{
  "success": false,
  "error": "Failed to fetch weather data: OpenWeather API error: Unauthorized"
}
```

#### No Data Available
```json
{
  "success": false,
  "error": "No forest cover data available for this location"
}
```

---

## 📋 Quick Reference Table

| Endpoint | Method | Parameters | Response Time | Cache Duration |
|----------|--------|------------|---------------|----------------|
| `/api/weather` | GET | lat, lon | 300-800ms | 30 min |
| `/api/soil` | GET | lat, lon | 500-1000ms | 24 hours |
| `/api/species` | GET | lat, lon, radius | 600-1200ms | 7 days |
| `/api/forest` | GET | lat, lon | 400-900ms | 24 hours |
| `/api/ndvi` | GET | lat, lon, radius | 2-4 seconds | 24 hours |
| `/api/ai/recommendation` | POST | body (all data) | 1-3 seconds | No cache |
| `/api/report/full` | GET | lat, lon | 4-8 seconds | 1 hour |

---

## 🔍 Data Field Descriptions

### Weather Fields
- **temp**: Current temperature in Celsius
- **humidity**: Relative humidity percentage
- **rainfall**: Precipitation in millimeters
- **wind**: Wind speed in meters per second
- **conditions**: Human-readable weather description
- **pressure**: Atmospheric pressure in hectopascals
- **visibility**: Visibility distance in kilometers

### Soil Fields
- **clay**: Clay content percentage (affects water retention)
- **sand**: Sand content percentage (affects drainage)
- **silt**: Silt content percentage (affects fertility)
- **pH**: Soil acidity/alkalinity (7 = neutral)
- **nitrogen**: Nitrogen content in grams per kilogram
- **organic_carbon**: Organic carbon content in g/kg
- **cec**: Cation Exchange Capacity (nutrient holding)
- **bulk_density**: Soil compaction in g/cm³

### NDVI Fields
- **ndvi**: Normalized Difference Vegetation Index (-1 to 1)
- **ndmi**: Normalized Difference Moisture Index (-1 to 1)
- **evi**: Enhanced Vegetation Index (-1 to 3)
- **source**: Satellite data source
- **date**: Date of satellite image
- **cloud_coverage**: Cloud coverage percentage

### Forest Fields
- **forest_cover**: Percentage of area covered by trees
- **tree_cover_loss**: Hectares of forest lost
- **alerts**: Number of recent deforestation alerts
- **deforestation_rate**: Annual deforestation rate
- **protected_areas**: Whether location is protected

---

## 💻 Usage Examples

### JavaScript/TypeScript
```typescript
// Fetch full report
const response = await fetch(
  'http://localhost:3000/api/report/full?lat=19.076&lon=72.878'
);
const data = await response.json();

if (data.success) {
  console.log('Temperature:', data.data.weather.temp);
  console.log('Forest Cover:', data.data.forest.forest_cover);
  console.log('NDVI:', data.data.ndvi.ndvi);
  console.log('AI Summary:', data.data.ai_recommendation.summary);
} else {
  console.error('Error:', data.error);
}
```

### React Component
```tsx
const { data, loading, error } = useQuery({
  queryKey: ['report', lat, lon],
  queryFn: async () => {
    const res = await fetch(`/api/report/full?lat=${lat}&lon=${lon}`);
    return res.json();
  }
});

if (loading) return <div>Loading...</div>;
if (error) return <div>Error: {error.message}</div>;

return (
  <div>
    <h2>Temperature: {data.data.weather.temp}°C</h2>
    <h2>Forest Cover: {data.data.forest.forest_cover}%</h2>
    <h2>NDVI: {data.data.ndvi.ndvi}</h2>
  </div>
);
```

### Python
```python
import requests

response = requests.get(
    'http://localhost:3000/api/report/full',
    params={'lat': 19.076, 'lon': 72.878}
)

data = response.json()

if data['success']:
    print(f"Temperature: {data['data']['weather']['temp']}°C")
    print(f"Forest Cover: {data['data']['forest']['forest_cover']}%")
    print(f"NDVI: {data['data']['ndvi']['ndvi']}")
else:
    print(f"Error: {data['error']}")
```

---

## ✅ Response Validation

### Check Response Structure
```typescript
function isValidFullReport(data: any): boolean {
  return (
    data.success === true &&
    typeof data.timestamp === 'string' &&
    typeof data.coordinates === 'object' &&
    typeof data.data === 'object' &&
    typeof data.data.weather === 'object' &&
    typeof data.data.soil === 'object' &&
    typeof data.data.species === 'object' &&
    typeof data.data.forest === 'object' &&
    typeof data.data.ndvi === 'object' &&
    typeof data.data.ai_recommendation === 'object' &&
    data.metadata.data_quality === 'REAL'
  );
}
```

---

**This is the complete, exact format of all API responses. Use this as your reference for integration!**
