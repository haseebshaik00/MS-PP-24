# LLM Hallucinations, Basic RAG and Advanced RAG

## 1. Why Do LLMs Hallucinate?

1. **Probabilistic generation:** LLMs predict tokens based on learned patterns rather than inherently verifying whether every generated statement is factually correct.
2. **Incomplete or outdated training knowledge:** The model may lack relevant facts, recent information or private business-specific knowledge and generate plausible but unsupported answers.
3. **Ambiguous or insufficient context:** Unclear queries or missing information can lead the model to make incorrect assumptions instead of abstaining or asking for clarification.
4. **Context overload:** Long, noisy or contradictory input can cause the model to overlook relevant information, including the lost-in-the-middle problem.
5. **Reasoning and instruction-following failures:** The model may misinterpret evidence, combine facts incorrectly or fail to follow instructions to avoid unsupported claims.

## 2. How Basic RAG Reduces Hallucinations

1. **External knowledge retrieval:** Fetches relevant information from external sources instead of relying entirely on knowledge encoded in model weights (parametric knowledge).
2. **Access to private and updated information:** Allows the LLM to answer business-specific questions using company documents and refreshed knowledge bases without retraining.
3. **Semantic search:** Uses embeddings and similarity search to retrieve chunks relevant to the user's query, including conceptually related information.
4. **Context augmentation and grounding:** Supplies retrieved text alongside the user query, giving the LLM factual evidence and reducing the need to make assumptions.
5. **Verifiability and abstention:** Retrieved sources can support citations and enable the application to instruct the LLM to acknowledge insufficient evidence rather than invent an answer.

> RAG supplements the LLM's parametric knowledge with retrieved, non-parametric knowledge. It does not disable the model's existing knowledge or guarantee zero hallucinations. Citation and abstention behavior require appropriate implementation.

## 3. Problems with RAG (Retrieval and Generation)

### 3.1 Retrieval Failure

The relevant information exists in the knowledge base, but the retrieval system does not return sufficient or correct evidence.

| Problem | Explanation |
|---|---|
| Poor chunking | Fixed boundaries may split related information, losing the context required to answer a question. |
| Semantic mismatch | The embedding model may fail to represent the relevance between a query and a document. |
| Keyword mismatch | Semantic search alone may miss exact product IDs, error codes and rare technical terms. |
| Incorrect Top-K | Too few chunks may omit necessary facts; too many may introduce irrelevant information. |
| Irrelevant or stale retrieval | Results may be semantically similar but belong to the wrong product, category, policy version or time period. |
| Redundant chunks | Similar or duplicate chunks occupy the Top-K budget, reducing information diversity. |
| Poor ranking | More useful chunks may be ranked below less relevant ones. |
| Multi-hop queries | A question requires connecting evidence scattered across multiple documents or topics. |
| Approximate search or quantization error | ANN search or lossy vector compression (e.g., PQ) may miss relevant vectors or distort their ranking. |
| Incomplete knowledge base | Relevant documents may be missing, not indexed or not accessible to the current user. This is a coverage failure rather than a ranking failure. |

### 3.2 Generation Failure

Relevant information is retrieved, but the LLM produces an incorrect, incomplete or unsupported answer.

| Problem | Explanation |
|---|---|
| Ungrounded hallucination | The LLM introduces claims from its pre-trained knowledge or invents details not supported by retrieved evidence. |
| Context overload | Excessive or irrelevant chunks distract the model from the information needed to answer. |
| Lost in the middle | Relevant evidence in the middle of a long context may receive less effective attention. |
| Conflicting context | Multiple retrieved documents contain contradictory facts, policies or versions. |
| Poor prompt engineering | Instructions do not clearly specify evidence requirements, source priority or when to abstain. |
| Reasoning failure | The LLM misinterprets facts, performs incorrect calculations or combines evidence incorrectly. |
| Incomplete answer | The LLM omits an important part of the retrieved information or the user's question. |
| Unsupported citations | Citations may be fabricated, or real sources may be cited without actually supporting the associated claims. |

## 4. How Can We Solve RAG Problems? (Retrieval and Generation)

### 4.1 Improving Retrieval

| Problem | Solution | How it helps |
|---|---|---|
| Poor chunking | Structural chunking, semantic chunking and chunk overlap | Preserves meaningful boundaries and contextual relationships. |
| Semantic mismatch | Domain-appropriate embedding models and query rewriting | Improves representation of the query and the documents. |
| Keyword mismatch | Hybrid search: dense semantic search + lexical search (BM25 or sparse retrieval) | Captures both conceptual similarity and exact terminology. |
| Combining retrieval rankings | Reciprocal Rank Fusion (RRF) | Merges ranked lists without requiring comparable raw similarity scores. |
| Incorrect Top-K | Tune candidate Top-K and final context size using evaluation | Balances retrieval coverage against noise and context cost. |
| Irrelevant or stale retrieval | Similarity thresholds, metadata filtering and version-aware retrieval | Filters results based on relevance, product, category, dates, permissions and other attributes. |
| Redundant chunks | Exact or semantic deduplication, diversity-aware retrieval (MMR) | Reduces repetition and preserves diverse evidence. |
| Poor ranking | Cross-encoder reranking | Scores query-chunk pairs jointly and promotes more relevant candidates. |
| Multi-hop queries | Query decomposition, iterative retrieval and graph-based retrieval | Retrieves evidence for multiple subquestions and connects related information. |
| ANN or PQ accuracy loss | Tune index parameters, compression settings and optionally rerank using full-precision vectors | Improves retrieval recall and ranking accuracy at a potential memory or latency cost. |
| Incomplete knowledge base | Coverage checks, document ingestion monitoring and index refresh | Ensures required information is present, current and accessible. |

### 4.2 Improving Generation

| Problem | Solution | How it helps |
|---|---|---|
| Ungrounded hallucination | Strict grounding prompts and abstention when evidence is insufficient | Encourages answers to remain supported by retrieved evidence rather than unsupported assumptions. |
| Context overload | Context engineering, filtering and context compression | Supplies high-value evidence within the available token budget. |
| Lost in the middle | Context ordering and focused evidence selection | Places and prioritizes relevant information where the model can use it effectively. |
| Conflicting context | Source prioritization, version metadata and explicit conflict handling | Favors authoritative, current sources or communicates unresolved conflicts. |
| Poor prompt engineering | Structured system prompts with explicit source and output requirements | Clarifies response behavior and grounding expectations. |
| Reasoning failure | Query decomposition, deterministic tools and claim verification | Delegates exact calculations or checks to reliable code and validates factual claims. |
| Incomplete answers | Structured output schemas and completeness checks | Helps ensure all requested fields or subquestions are addressed. |
| Unsupported citations | Claim-level citation verification and faithfulness evaluation | Checks whether cited text actually supports the associated claim. |

### Advanced RAG Pipeline

```mermaid
flowchart TD
    subgraph A["Document Ingestion And Indexing"]
        A1["Document Corpus"] --> A2["Document Parsing And Preprocessing"]
        A2 --> A3["Advanced Chunking"]
        A3 --> A4["Metadata Extraction"]
        A4 --> A5["Bi-Encoder Embedding Model"]
        A5 --> A6["Dense Vector Index"]
        A4 --> A7["Tokenization And Inverted Indexing"]
        A7 --> A8["Sparse Lexical Index"]
    end

    subgraph B["Query Processing And Hybrid Retrieval"]
        B1["User Query"] --> B2["Query Rewriting Or Decomposition"]
        B2 --> B3["Bi-Encoder Embedding Model"]
        B3 --> B4["Dense Retrieval (Semantic Search)"]
        B2 --> B5["Best Matching 25 (BM25) Algorithm"]
        B5 --> B6["Sparse Retrieval (Keyword Search)"]
        A6 --> B4
        A8 --> B6
        B7["Metadata Filtering"] -.-> B4
        B7 -.-> B6
        B4 --> B8["Similarity Threshold Filtering (Optional)"]
        B8 --> B9["Reciprocal Rank Fusion (RRF)"]
        B6 --> B9
        B9 --> B10["Deduplication"]
        B10 --> B11["Top-K Candidate Selection"]
    end

    subgraph C["Reranking And Context Selection"]
        B11 --> C1["Cross-Encoder Reranking Model"]
        B1 --> C1
        C1 --> C2["Top-N Context Selection (N < K)"]
    end

    subgraph D["Context Engineering"]
        C2 --> D1["Context Expansion"]
        D1 --> D2["Context Compression And Noise Filtering"]
        D2 --> D3["Context Ordering"]
        D3 --> D4["Token Budget Management"]
        D4 --> D5["Prompt Augmentation And Citation Injection"]
    end

    subgraph E["Answer Generation And Validation"]
        D5 --> E1["Large Language Model (LLM) With Grounding Instructions"]
        B1 --> E1
        E1 --> E2["Grounded Answer Generation"]
        E2 --> E3["Claim Verification And Citation Validation"]
        E3 --> E4["Final Answer Or Abstention"]
    end

    subgraph F["Retrieval-Augmented Generation (RAG) Evaluation"]
        F1["Retrieval Evaluation: Precision, Recall, MRR, NDCG"]
        F2["Reranking Evaluation: Precision@N, Recall@N, NDCG"]
        F3["Generation Evaluation: Faithfulness, Relevance, Correctness"]
        F4["End-To-End Evaluation: Latency, Cost, Task Success Rate"]
    end

    B11 -.-> F1
    C2 -.-> F2
    E4 -.-> F3
    E4 -.-> F4
```

The pipeline is illustrative: not every application needs every technique. Metadata and permission filters should be enforced during retrieval, and the sequencing should be chosen based on measured quality, latency and cost.

### How to Evaluate Both Stages

| Stage | Example metrics |
|---|---|
| Retrieval | Recall@K, Precision@K, MRR, nDCG@K, context coverage |
| Generation | Faithfulness, answer correctness, answer relevance, completeness and citation accuracy |

Evaluate retrieval and generation independently to identify the actual source of a wrong answer. A faithful answer can still be factually incorrect if the retrieved source is incorrect or outdated.

**Key takeaway:** Basic RAG reduces hallucinations by providing external evidence, but retrieval relevance does not guarantee answer correctness. Advanced RAG improves evidence selection and response grounding through better retrieval techniques, context engineering and validation. These mechanisms reduce errors but cannot universally guarantee zero hallucinations.
