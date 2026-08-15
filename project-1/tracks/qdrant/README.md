# Qdrant Hackathon Track: High-Performance Vector Search & AI Retrieval

Welcome to the **Qdrant Track** of the Hidevs Builder Hackathon. This track challenges developers to build next-generation, high-throughput vector search applications leveraging Qdrant's state-of-the-art vector database engine.

---

## 🎯 Track Focus & Vision
Modern AI applications require retrieval engines that scale beyond basic toy vector similarity:
1. **Hybrid Retrieval**: Combining dense semantic vectors with sparse lexical (BM25/SPLADE) vectors and native server-side score fusion (RRF/DBSF).
2. **Tiered Multitenancy**: Seamlessly scaling B2B SaaS architectures with payload-based filtering for thousands of small tenants, and dedicated shard-based routing for enterprise tenants.
3. **Advanced Quantization**: Leveraging Scalar (int8) and Binary (1-bit) Quantization for 40x search speedups and 64x memory compression.
4. **Contextual Discovery**: Using Qdrant's Discovery and Recommendation APIs to explore multi-dimensional vector spaces via positive/negative constraints.

---

## 🚀 Track Problem Statements

| ID | Problem Statement | Domain | Complexity |
|---|---|---|---|
| **PS-QDRANT-01** | [Scalable Multi-Tenant Enterprise Knowledge Hub with Tiered Sharding](./problem-01-scalable-multitenant-rag-tiered-sharding.md) | Enterprise B2B SaaS / RAG | Advanced |
| **PS-QDRANT-02** | [Hybrid Multimodal E-Commerce Discovery & Aesthetic Style Engine](./problem-02-hybrid-multimodal-ecommerce-discovery-engine.md) | Retail / E-Commerce | Advanced |
| **PS-QDRANT-03** | [Real-Time Financial Fraud & Cyber Threat Vector Graph Hunter](./problem-03-realtime-fraud-threat-vector-graph-hunter.md) | Cybersecurity / FinTech | Hardcore |
| **PS-QDRANT-04** | [Ultra-Low-Latency Local-First Edge Semantic Code & AST Search](./problem-04-low-latency-edge-semantic-code-search.md) | Developer Tools | Intermediate |
| **PS-QDRANT-05** | [Dynamic Geo-Spatial Logistics & Emergency Resource Dispatcher](./problem-05-geospatial-logistics-emergency-dispatcher.md) | Logistics / Smart City | Intermediate |

---

## 🛠️ Qdrant Tech Stack & Capabilities to Leverage
- **Qdrant Query API**: Multi-stage prefetching, server-side Reciprocal Rank Fusion (RRF), and custom score fusion.
- **FastEmbed**: Built-in, ONNX-powered lightweight embedding generation (Dense, Sparse, and Multimodal).
- **Quantization Engine**: Binary Quantization (BQ), Scalar Quantization (SQ), and in-RAM oversampling.
- **Payload Indexing & Filtering**: Deep boolean, range, geo-radius, and tenant-id filtering on payloads.
- **Discovery API**: Multi-vector discovery with positive/negative context pairs.

---

## 📦 Starter Quickstart
```bash
# Start Qdrant with Docker
docker run -p 6333:6333 -p 6334:6334 \
    -v $(pwd)/qdrant_storage:/qdrant/storage:z \
    qdrant/qdrant

# Install Client with FastEmbed
pip install "qdrant-client[fastembed]"
```

Explore the problem statements above to start building.
