# Problem Statement 01: Scalable Multi-Tenant Enterprise Knowledge Hub with Tiered Sharding

## 1. Challenge Overview
* **Track**: Qdrant (High-Performance Vector Search)
* **Challenge ID**: `PS-QDRANT-01`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Enterprise B2B SaaS / Multi-Tenant RAG

---

## 2. Executive Summary & Problem Context
B2B SaaS companies serving thousands of enterprise clients face a critical vector database dilemma:
1. **The "Noisy Neighbor" & Scale Dilemma**: Creating a separate collection for every small tenant creates extreme resource overhead (file descriptors, memory fragmentation, cluster limits). Conversely, putting all tenants in one flat collection causes high-volume enterprise accounts to degrade search latency for small tenants.
2. **Strict Data Segregation**: A single vector leaked across tenant boundaries constitutes a catastrophic GDPR/SOC2 compliance breach.
3. **Hybrid Search Needs**: Enterprise documents contain specific alphanumeric jargon (e.g., invoice IDs, SKU `TX-9082`, legal statute references) that pure dense embeddings fail to retrieve.

### The Opportunity
Build an enterprise multi-tenant Retrieval-Augmented Generation (RAG) platform powered by **Qdrant's Tiered Multitenancy** and **Universal Query API (Hybrid Search)**. The system dynamically isolates small tenants using indexed payload filters within shared shards, while seamlessly auto-promoting heavy enterprise tenants to dedicated shards—delivering zero-leakage security, sub-15ms hybrid retrieval, and automated tenant lifecycle management.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    Client[Multi-Tenant SaaS Users & API Requests] --> Gateway[Tenant Router & Auth Gateway]
    
    subgraph Qdrant Tiered Multitenancy Cluster
        Gateway -->|Tenant ID & JWT| Router{Tenant Tier Classifier}
        
        Router -->|Free / Standard Tier| SharedShard["Shared Shard Pool (Payload Filtered: tenant_id)"]
        Router -->|Enterprise Heavy Tier| DedicatedShard["Dedicated Tenant Shards (Isolated Core/RAM)"]
        
        subgraph Hybrid Search Engine
            FastEmbedDense[FastEmbed: BAAI/bge-small-en-v1.5]
            FastEmbedSparse[FastEmbed: Qdrant/bm25 or SPLADE]
            
            SharedShard --> QueryAPI[Qdrant Query API: Server-Side RRF Fusion]
            DedicatedShard --> QueryAPI
            FastEmbedDense --> QueryAPI
            FastEmbedSparse --> QueryAPI
        end
    end
    
    QueryAPI --> Reranker[FastEmbed Cross-Encoder Reranker]
    Reranker --> LLM[Enterprise RAG Answer Generator]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Dual Isolation Setup**: Implement Qdrant collection supporting:
  - Payload-based isolation with payload indexes on `tenant_id`, `department_id`, and `access_level`.
  - Shard-key based routing for high-traffic enterprise tenants.
- [ ] **Hybrid Dense + Sparse Search**: Integrate FastEmbed to generate both dense vectors and sparse BM25/SPLADE vectors in a single ingestion pipeline.
- [ ] **Server-Side Fusion**: Execute hybrid searches using Qdrant's `models.Prefetch` and `Reciprocal Rank Fusion (RRF)` or `DBSF`.
- [ ] **Tenant Migration Engine**: Script/API endpoint that seamlessly migrates a tenant from shared payload space to a dedicated shard without query downtime.
- [ ] **Data Leakage Test Suite**: Automated verification script proving 0.00% cross-tenant data leakage across 1,000 concurrent synthetic queries.

### Stretch Goals & Advanced Capabilities
- [ ] **Dynamic Quantization Switching**: Automatically enable Binary Quantization (BQ) for cold tenant archives while maintaining full float32/int8 precision for active tenants.
- [ ] **Real-Time Tenant Telemetry Dashboard**: Web UI displaying per-tenant QPS, query latency (p50/p95/p99), vector count, and shard allocation.
- [ ] **Role-Based Access Control (RBAC) Filtering**: Vector payload filtering matching user group permissions within the tenant.

---

## 5. Key Qdrant Capabilities to Leverage
* **`Tiered Multitenancy`**: Shard-key routing and payload filtering inside a unified collection.
* **`FastEmbed`**: Native generation of dense and sparse vectors directly in Python without PyTorch bloat.
* **`Query API & Server-Side RRF`**: High-performance multi-stage prefetch and reciprocal rank fusion.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Qdrant Architecture Depth** | 30% | Proper implementation of Tiered Multitenancy, Shard Keys, Hybrid RRF, and FastEmbed. |
| **Security & Tenant Isolation** | 30% | 100% tenant isolation under high-concurrency fuzz testing; zero data bleed. |
| **Performance & Latency** | 20% | Sub-15ms p95 retrieval latency across hybrid queries; optimized memory footprint. |
| **Developer Experience & Admin UI** | 20% | Clear API docs, working seed scripts, and intuitive tenant management dashboard. |

---

## 7. Starter Guide & Boilerplate Code
```python
from qdrant_client import QdrantClient, models
from fastembed import TextEmbedding, SparseTextEmbedding

client = QdrantClient("http://localhost:6333")

# 1. Create Multi-Tenant Collection with Shard Key Support
client.create_collection(
    collection_name="tenant_knowledge_base",
    vectors_config={
        "dense": models.VectorParams(size=384, distance=models.Distance.COSINE)
    },
    sparse_vectors_config={
        "sparse": models.SparseVectorParams()
    },
    shard_number=4,
    sharding_method=models.ShardingMethod.CUSTOM # Enables shard keys for tenant routing
)

# 2. Index payload for standard tenants
client.create_payload_index(
    collection_name="tenant_knowledge_base",
    field_name="tenant_id",
    field_schema=models.PayloadSchemaType.KEYWORD
)
```
