# Problem Statement 02: Hybrid Multimodal E-Commerce Discovery & Aesthetic Style Engine

## 1. Challenge Overview
* **Track**: Qdrant (High-Performance Vector Search)
* **Challenge ID**: `PS-QDRANT-02`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: E-Commerce / Fashion & Home Decor / Visual Search

---

## 2. Executive Summary & Problem Context
E-commerce search is undergoing a generational shift. Shoppers no longer search for simple keywords like "blue shirt." Instead, they seek aesthetic vibes ("minimalist Scandinavian ceramic dinnerware," "cyberpunk techwear rain jacket"), upload inspirational TikTok/Pinterest photos, and interact dynamically by liking or disliking items.

Traditional e-commerce search engines fail because:
1. **Keyword-Only Mismatches**: Exact text search fails on vague, visual, or stylistic concepts.
2. **Disconnected Multimodality**: Text search and image search exist in separate silos, preventing hybrid queries (e.g., [Upload Image of a sofa] + "Show me something with this wooden texture but in mid-century modern style under $800").
3. **Static Recommendations**: Traditional collaborative filtering ignores real-time session feedback (e.g., "I like this jacket's cut, but NOT this color/fabric").

### The Opportunity
Build a real-time, multimodal visual discovery engine powered by **Qdrant's Discovery API**, **Universal Query API (Hybrid Multimodal Search)**, and **FastEmbed**. The application will allow shoppers to search via combined text and images, filter by metadata (price, stock, size, brand), and dynamically refine their aesthetic feed using positive and negative vector context constraints in real time.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    User[Shopper Input: Text / Uploaded Image / Real-Time Clicks] --> Gateway[Multimodal Vectorizer]
    
    subgraph FastEmbed Ingestion & Embedding
        Gateway -->|Image| CLIPImage[FastEmbed: Qdrant/clip-ViT-B-32-visual]
        Gateway -->|Text Description| CLIPText[FastEmbed: Qdrant/clip-ViT-B-32-text]
        Gateway -->|Keywords / SKU| SparseBM25[FastEmbed: Sparse BM25 Vector]
    end
    
    subgraph Qdrant Discovery & Search Engine
        CLIPImage --> QueryEngine[Qdrant Universal Query API]
        CLIPText --> QueryEngine
        SparseBM25 --> QueryEngine
        
        SessionHistory[User Session: Positive Likes & Negative Dislikes] --> DiscoveryAPI[Qdrant Discovery / Context API]
        
        DiscoveryAPI --> QueryEngine
        QueryEngine --> Filters[Payload Filters: Price, In-Stock, Category, Geo-Warehouse]
        Filters --> SearchExecution[Multi-Stage Prefetch & RRF Fusion]
    end
    
    SearchExecution --> Results[Personalized Aesthetic Product Feed]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Multimodal Catalog Ingestion**: Index an e-commerce catalog (1,000+ items) containing product images, descriptions, categories, prices, and stock status using FastEmbed (CLIP / text embeddings).
- [ ] **Hybrid Multimodal Search**: Support queries combining text prompts, reference images, and keyword filters (e.g., SKU/Brand).
- [ ] **Interactive Discovery API Loop**: Implement real-time session discovery where clicking "More like this" (positive vector) or "Less like this" (negative vector) reshapes the candidate recommendation space using Qdrant's Discovery API.
- [ ] **Strict Payload Filtering**: Apply real-time business constraints (price range, in-stock boolean, rating threshold, delivery speed).
- [ ] **Sub-50ms Response Time**: Maintain smooth, real-time interactive search and discovery.

### Stretch Goals & Advanced Capabilities
- [ ] **Aesthetic Cluster Visualizer**: 2D/3D visual projection (t-SNE/UMAP) of the product vector space showing how positive/negative constraints shift the active search coordinate.
- [ ] **Multi-Vector Product Representation**: Store separate named vectors per product (`image_vector`, `text_vector`, `style_vector`) and apply weighted multi-vector queries.
- [ ] **Mobile-Responsive Fashion Discovery Web App**: Fluid, swipeable card interface (Tinder-style like/dislike for fashion exploration).

---

## 5. Key Qdrant Capabilities to Leverage
* **`Discovery API`**: Context-based search using positive and negative vector pairs to navigate aesthetic manifolds.
* **`Universal Query API`**: Seamless blending of image vectors, text embeddings, and sparse SKU tokens.
* **`FastEmbed Multimodal`**: Native ONNX-powered CLIP image and text embeddings.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Qdrant Discovery & Vector Depth** | 30% | Sophisticated use of Discovery API context pairs, named multi-vectors, and FastEmbed. |
| **Search Relevance & Discovery UX** | 30% | Clear aesthetic coherence in results; instant adaptation to positive/negative feedback. |
| **Code Architecture & Speed** | 20% | Clean full-stack architecture, optimized image pipeline, and sub-50ms retrieval. |
| **Product Experience & Polish** | 20% | Modern, responsive e-commerce discovery UI with seamless visual search interactions. |

---

## 7. Starter Guide & Boilerplate Code
```python
from qdrant_client import QdrantClient, models

client = QdrantClient("http://localhost:6333")

# Discovery Query: Find products in the context of positive likes and negative dislikes
discovery_results = client.discover(
    collection_name="fashion_catalog",
    target=positive_style_vector, # Target style vector from image
    context=[
        models.ContextExamplePair(
            positive=liked_item_id_1,
            negative=disliked_item_id_1
        )
    ],
    query_filter=models.Filter(
        must=[
            models.FieldCondition(key="in_stock", match=models.MatchValue(value=True)),
            models.FieldCondition(key="price", range=models.Range(lte=150.0))
        ]
    ),
    limit=10
)
```
