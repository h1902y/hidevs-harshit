# Problem Statement 04: Ultra-Low-Latency Local-First Edge Semantic Code & AST Search

## 1. Challenge Overview
* **Track**: Qdrant (High-Performance Vector Search)
* **Challenge ID**: `PS-QDRANT-04`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Developer Tools / Local AI / IDE Extensions

---

## 2. Executive Summary & Problem Context
Developers working in massive monorepos (millions of lines of code) waste hours navigating unfamiliar codebases, finding duplicate logic, or searching for how a specific pattern is implemented. Cloud-based code indexing solutions suffer from strict IP/privacy concerns (enterprises refusing to upload source code to third-party servers) and high latency.

Existing local search tools struggle because:
1. **Lexical Regex Limitations**: Grep/ripgrep require knowing exact symbol names; they fail on conceptual searches (e.g., "Where do we validate JWT tokens and refresh expired cookies?").
2. **Resource Footprint**: Heavy Python embedding frameworks with PyTorch eat gigabytes of developer laptop RAM.
3. **Loss of Code Hierarchy**: Pure text chunking cuts functions in half and destroys Abstract Syntax Tree (AST) context (class inheritance, docstrings, signature types).

### The Opportunity
Build a lightweight, offline-first semantic code search engine and IDE companion powered by **Qdrant Embedded / Local Docker**, **Scalar Quantization (int8)**, and **FastEmbed ONNX**. The tool parses source files into AST-aware chunks, generates dense code embeddings locally, indexes rich syntactic metadata (file, language, AST node type, imports), and enables instant semantic code navigation with zero cloud dependencies.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    Repo[Local Git Repository / Workspace Files] --> ASTParser[Tree-Sitter AST Code Parser]
    
    subgraph Local Extraction Pipeline
        ASTParser --> Chunks[AST-Aware Function & Class Chunks]
        Chunks --> FastEmbedEncoder[FastEmbed: BAAI/bge-code or all-MiniLM-L6-v2 ONNX]
        Chunks --> MetadataExtractor[Payload Metadata: Language, Scope, Imports, Commit Hash]
    end
    
    subgraph Qdrant Local Vector Engine
        FastEmbedEncoder --> LocalQdrant[(Local Qdrant Instance with Scalar Quantization)]
        MetadataExtractor --> LocalQdrant
        
        LocalQdrant --> SQIndex[int8 Scalar Quantization Index]
        SQIndex --> PayloadIndex[Indexed Payloads: lang, node_type, path]
    end
    
    DevQuery[Developer Query in IDE / CLI] --> SearchEngine[Hybrid FastEmbed & Qdrant Search]
    SearchEngine --> LocalQdrant
    LocalQdrant --> RankedSnippets[Syntax-Highlighted Code Snippets with Line Numbers]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **AST-Aware Code Parser**: Parse multi-language repositories (Python, TypeScript, Go, Rust) using tree-sitter or regex parsers to create function-level chunks.
- [ ] **FastEmbed Local Embedding**: Embed code chunks locally using FastEmbed without any external API calls or PyTorch installation.
- [ ] **Scalar Quantization (int8)**: Configure Qdrant with `ScalarQuantization` to minimize local memory consumption to $<200\text{MB}$.
- [ ] **Syntactic Payload Filtering**: Support structured filtering alongside semantic queries (e.g., search query: "database connection pooling" + filter: `lang == "go" AND node_type == "function"`).
- [ ] **CLI / Interactive Web Interface**: Sleek terminal UI (TUI) or web app displaying search results with syntax highlighting and direct file jumping.

### Stretch Goals & Advanced Capabilities
- [ ] **Semantic Code Deduplication**: Scan the repository for semantically identical code blocks that have different variable names or syntax (refactoring assistant).
- [ ] **Semantic Git Diff Analysis**: Index git commit diffs to enable searching commit history semantically (e.g., "Find the commit where we changed rate limiter thresholds").
- [ ] **VS Code Extension Prototype**: Lightweight extension connecting the IDE editor directly to the local Qdrant engine.

---

## 5. Key Qdrant Capabilities to Leverage
* **`Scalar Quantization (SQ)`**: 4x RAM reduction, enabling large codebases to be indexed on developer laptops without memory pressure.
* **`FastEmbed ONNX`**: Instant, high-speed embedding generation on local CPU/Apple Silicon.
* **`Deep Payload Indexing`**: Fast filtering across file paths, programming languages, and AST node types.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Qdrant Local Depth & Performance** | 30% | Proper configuration of Scalar Quantization, FastEmbed, and payload schemas. |
| **Code Retrieval Relevance** | 30% | High precision in finding conceptual code patterns without exact keyword matches. |
| **Local-First & Resource Efficiency** | 20% | Zero cloud dependencies; minimal RAM/CPU consumption during idle and search. |
| **Developer Experience & UI/CLI** | 20% | Beautiful TUI or web interface with instant response and syntax highlighting. |

---

## 7. Starter Guide & Boilerplate Code
```python
from qdrant_client import QdrantClient, models
from fastembed import TextEmbedding

# 1. Initialize local Qdrant client
client = QdrantClient(path="./qdrant_code_db") # Embedded mode or "http://localhost:6333"

# 2. Configure collection with Scalar Quantization (int8)
client.create_collection(
    collection_name="codebase_index",
    vectors_config=models.VectorParams(size=384, distance=models.Distance.COSINE),
    quantization_config=models.ScalarQuantization(
        scalar=models.ScalarQuantizationConfig(
            type=models.ScalarType.INT8,
            always_ram=True
        )
    )
)
```
