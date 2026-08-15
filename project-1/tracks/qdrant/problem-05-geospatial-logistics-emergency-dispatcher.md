# Problem Statement 05: Dynamic Geo-Spatial Logistics & Emergency Resource Dispatcher

## 1. Challenge Overview
* **Track**: Qdrant (High-Performance Vector Search)
* **Challenge ID**: `PS-QDRANT-05`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Logistics / Smart City / Disaster Response / GovTech

---

## 2. Executive Summary & Problem Context
During natural disasters (hurricanes, floods, wildfires) or complex urban emergency dispatches, emergency coordinators face an overwhelming flood of distress reports, voice transcripts, and multi-agency resource databases.

Legacy dispatch software relies on rigid SQL filters and separate GIS servers that struggle because:
1. **Unstructured Need Descriptions**: Distress signals are written in chaotic natural language (e.g., "Elderly couple trapped on 2nd floor with oxygen tank, rising flood water, needs boat + medical oxygen").
2. **Disconnected Geo & Capability Matching**: Matching needs to available rescue assets (boats, helicopters, pediatric paramedics, heavy generators) requires simultaneously evaluating spatial proximity (geo-radius/polygon) and semantic capability fit.
3. **Dynamic Resource State**: Vehicle locations, fuel levels, and onboard inventory update continuously in real time.

### The Opportunity
Build a dynamic emergency response and smart logistics dispatcher powered by **Qdrant's Geo-Payload Filtering**, **Universal Query API**, and **Real-Time Vector Payload Mutation**. The system ingests multimodal 911/emergency feeds, translates distress text into operational need vectors, and matches them to the nearest, best-equipped rescue units using simultaneous geo-spatial radius constraints and capability similarity search.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    EmergencySignal[Distress Call / SOS Report / 911 Transcript] --> NLPProcessor[FastEmbed Need & Severity Vectorizer]
    GPS[Incident GPS Coordinates: lat / lon] --> SpatialFilter[Geo-Spatial Bounding Layer]
    
    subgraph Qdrant Geo-Vector Dispatch Engine
        NLPProcessor --> QueryAPI[Qdrant Query API]
        SpatialFilter --> GeoFilter[Payload Geo Filter: geo_radius & geo_polygon]
        
        GeoFilter --> QueryAPI
        
        UnitsFleet[(Rescue Units Fleet Collection: Vectors + Live Geo-Payloads)] --> QueryAPI
        
        TelemetryStream[Live Vehicle GPS & Inventory Stream] -->|In-Place Update| UnitsFleet
    end
    
    QueryAPI --> MatchRanker[Distance + Semantic Capability Matcher]
    MatchRanker --> DispatchTicket[Automated Dispatch Order with Route & Asset Assignment]
    DispatchTicket --> MapUI[Interactive Emergency Command Center Map]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Fleet Collection with Geo-Payloads**: Create a Qdrant collection of emergency rescue assets (paramedic ambulances, watercraft, air rescue, fire trucks) with capability vectors and indexed `geo_point` payloads.
- [ ] **Distress Signal Vectorization**: Convert unstructured SOS distress requests into semantic requirement vectors using FastEmbed.
- [ ] **Combined Geo-Semantic Search**: Execute single-pass queries that filter by physical radius (e.g., within 15km of incident GPS) while ranking by vector capability match.
- [ ] **Live Telemetry Updates**: Implement real-time payload updates (`set_payload`) to update unit GPS locations and availability status without re-indexing the entire vector.
- [ ] **Command Center Map UI**: Interactive map interface (Leaflet/Mapbox) rendering incident pins, recommended units, and live dispatch assignments.

### Stretch Goals & Advanced Capabilities
- [ ] **Multi-Unit Coordinated Assignment**: Dispatch algorithm that decomposes complex multi-need emergencies (e.g., needing both a fire engine and an ICU ambulance) and reserves both units atomically.
- [ ] **Dynamic Road Network Geo-Polygons**: Filter units using isochrone polygons (drive-time boundaries) rather than simple euclidean radius circles.
- [ ] **Audio SOS Ingestion**: Voice-to-text pipeline transcribing mock 911 phone calls directly into dispatch tickets.

---

## 5. Key Qdrant Capabilities to Leverage
* **`Geo-Filtering (`models.GeoRadius` & `models.GeoPolygon`)`**: Native spatial index traversal integrated with vector search.
* **`In-Place Vector & Payload Updates`**: High-frequency payload mutations for tracking moving vehicles without rebuilding HNSW graph.
* **`FastEmbed`**: Real-time conversion of distress descriptions into dense vectors.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Qdrant Geo-Vector Integration** | 30% | Seamless blending of `geo_point` filters and vector similarity scoring. |
| **Dispatch Accuracy & Speed** | 30% | Correct allocation of specialized equipment to complex emergencies; sub-20ms response time. |
| **Code Architecture & Stream Updates** | 20% | Clean codebase, robust live GPS simulation, and clean data modeling. |
| **Command Center Map UX** | 20% | Clear, responsive emergency dashboard showing live spatial allocations and incident status. |

---

## 7. Starter Guide & Boilerplate Code
```python
from qdrant_client import QdrantClient, models

client = QdrantClient("http://localhost:6333")

# 1. Create Rescue Units Collection with Geo-Index
client.create_collection(
    collection_name="rescue_units",
    vectors_config=models.VectorParams(size=384, distance=models.Distance.COSINE)
)

client.create_payload_index(
    collection_name="rescue_units",
    field_name="location",
    field_schema=models.PayloadSchemaType.GEO
)

# 2. Query for nearest unit equipped for specialized water rescue
results = client.search(
    collection_name="rescue_units",
    query_vector=distress_need_vector,
    query_filter=models.Filter(
        must=[
            models.FieldCondition(
                key="location",
                geo_radius=models.GeoRadius(
                    center=models.GeoPoint(lat=37.7749, lon=-122.4194),
                    radius=15000.0 # 15 km radius
                )
            ),
            models.FieldCondition(
                key="status",
                match=models.MatchValue(value="AVAILABLE")
            )
        ]
    ),
    limit=5
)
```
