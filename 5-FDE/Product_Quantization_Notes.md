# Product Quantization (PQ) in Vector Databases

## 1. What is Product Quantization?

Product Quantization is a lossy vector compression technique that reduces memory usage by representing an embedding as a sequence of centroid IDs rather than storing all its original floating-point values in the compressed index.

PQ divides vectors into smaller subvectors, learns a shared codebook for each subvector position, and maps each incoming subvector to its nearest centroid.

## 2. Example configuration

Assume we are ingesting 10 documents, each containing 1,000 chunks.

| Parameter | Value |
|---|---:|
| Documents | 10 |
| Chunks per document (assumed) | 1,000 |
| Total chunk embeddings | 10,000 |
| Original embedding dimensions (D) | 8 |
| Dimensions per subvector (D/M) | 2 |
| Subvectors per embedding (M) | 4 |
| Centroids per codebook (K) | 256 |
| Codebooks | 4 |
| Bits per centroid ID | 8 |

## 3. Document ingestion and embedding generation

```mermaid
flowchart TD
    A[10 documents] --> B[Document chunking]
    B --> C[10,000 chunks]
    C --> D[Embedding model]
    D --> E[10,000 eight-dimensional embeddings]
    E --> F[PQ training on representative sample]
    F --> G[Four shared codebooks]
    E --> H[PQ encoding]
    G --> H
    H --> I[Compressed vector index]
```

Each chunk is converted into an 8-dimensional embedding. For example:

```text
Original embedding:
[1.2, 2.3, 4.5, 6.7, 8.1, 9.2, 3.4, 5.6]

Split into four 2-dimensional subvectors:
S1 = [1.2, 2.3]  # Dimensions 1 and 2
S2 = [4.5, 6.7]  # Dimensions 3 and 4
S3 = [8.1, 9.2]  # Dimensions 5 and 6
S4 = [3.4, 5.6]  # Dimensions 7 and 8
```

## 4. PQ training: Learning the shared codebooks

PQ training does not train the LLM or the embedding model. It learns representative centroids from existing embeddings.

Assume all 10,000 embeddings are selected for training:

1. Split each embedding into four subvectors.
2. Collect the first subvector of every embedding into Group 1, the second into Group 2, and so on.
3. Run K-means independently on each group with K = 256.
4. Store the resulting 256 centroids as the codebook for that subvector position.

| Group | Dimensions | Training subvectors | Result |
|---|---|---:|---|
| Group 1 | 1 and 2 | 10,000 | Codebook 1: 256 centroids |
| Group 2 | 3 and 4 | 10,000 | Codebook 2: 256 centroids |
| Group 3 | 5 and 6 | 10,000 | Codebook 3: 256 centroids |
| Group 4 | 7 and 8 | 10,000 | Codebook 4: 256 centroids |

```mermaid
flowchart TD
    A[Training embeddings] --> B[Split into 4 subvector positions]
    B --> C1[Group 1: 10,000 subvectors]
    B --> C2[Group 2: 10,000 subvectors]
    B --> C3[Group 3: 10,000 subvectors]
    B --> C4[Group 4: 10,000 subvectors]
    C1 --> D1[K-means K=256]
    C2 --> D2[K-means K=256]
    C3 --> D3[K-means K=256]
    C4 --> D4[K-means K=256]
    D1 --> E1[Codebook 1]
    D2 --> E2[Codebook 2]
    D3 --> E3[Codebook 3]
    D4 --> E4[Codebook 4]
```

In total, we learn 4 × 256 = 1,024 two-dimensional centroids. These codebooks are stored once and shared by all embeddings within the same trained PQ index.

## 5. PQ encoding: Compressing embeddings

After training, each subvector is assigned to the nearest existing centroid in its corresponding codebook. No new centroids are created during ordinary encoding.

| Subvector | Codebook | Nearest centroid ID (illustrative) |
|---|---|---:|
| [1.2, 2.3] | Codebook 1 | 12 |
| [4.5, 6.7] | Codebook 2 | 87 |
| [8.1, 9.2] | Codebook 3 | 154 |
| [3.4, 5.6] | Codebook 4 | 203 |

```text
Original embedding: [1.2, 2.3, 4.5, 6.7, 8.1, 9.2, 3.4, 5.6]
Compressed PQ code: [12, 87, 154, 203]
```

Each centroid ID ranges from 0 to 255 and requires only 8 bits (1 byte). Each code is an approximate representation of the original vector.

## 6. How does PQ reduce storage?

Assume original embeddings and centroids use float32 (4 bytes per value).

| Component | Calculation | Storage |
|---|---|---:|
| Original vector | 8 × 4 bytes | 32 bytes |
| PQ code per vector | 4 × 1 byte | 4 bytes |
| Four shared codebooks | 4 × 256 × 2 × 4 bytes | 8,192 bytes |
| Original 10,000 vectors | 10,000 × 32 bytes | 320,000 bytes |
| Compressed 10,000 codes | 10,000 × 4 bytes | 40,000 bytes |
| Total PQ codes + codebooks | 40,000 + 8,192 bytes | 48,192 bytes |

Per-vector compression: 87.5% reduction (8× smaller).

Total vector-representation storage reduction, including shared codebooks: approximately 84.94%.

These calculations exclude document text, metadata, vector IDs, other index overhead, and any full-precision vectors retained by the database for reranking or rebuilding.

## 7. When does PQ stop training and start encoding?

**There is no universal document or chunk number at which PQ training stops.** It depends on the vector index implementation and its training configuration.

There are two separate decisions:

- Which embeddings are selected as the training dataset, and when training is triggered.
- When K-means finishes learning the codebooks, normally according to a convergence condition or iteration limit.

### Approach A: Explicit training (e.g., FAISS)

The developer selects a representative training sample before adding vectors to the PQ index.

For our example, we could train using embeddings from all 10 documents, then encode and insert every embedding. Training and ingestion into the compressed index are separate operations.

```mermaid
flowchart TD
    A[Generate 10,000 embeddings from documents 1 to 10] --> B[Select representative training embeddings]
    B --> C[Train K-means for 4 codebooks]
    C --> D[Training complete: codebooks ready]
    D --> E[Encode and store all 10,000 embeddings]
    E --> F[New documents 11, 12, 13...]
    F --> G[Encode with existing codebooks and store]
```

Conceptual Python example using FAISS:

```python
import faiss

# D=8 dimensions, M=4 subvectors, nbits=8 (256 centroids)
index = faiss.IndexPQ(8, 4, 8)

# Representative 8-dimensional float32 training embeddings
index.train(training_embeddings)

# Encode and insert all original chunk embeddings
index.add(document_embeddings)

# Future document ingestion: reuse the learned codebooks
index.add(new_embeddings)
```

- `train()` learns the shared codebooks.
- `add()` encodes and stores vectors in the trained index.
- The training sample can include all documents or a representative subset. It need not be the first consecutive documents.
- `IndexPQ` is a vector index, not a complete document database. Text, IDs and metadata require separate handling as appropriate.

### Approach B: Automatic training

Some implementations manage training internally, using their own thresholds and index-building policies.

Assume a hypothetical automatic threshold of 5,000 vectors:

| Incoming documents | Action |
|---|---|
| Docs 1 to 5 (5,000 chunks) | Accumulate embeddings and trigger codebook training. |
| After training | Encode the accumulated 5,000 vectors. |
| Docs 6 to 10 (5,000 chunks) | Encode new vectors using existing codebooks. |
| Future documents | Continue encoding with the existing codebooks. |

The threshold of 5,000 is illustrative, not a universal database setting. Some systems may temporarily store full-precision vectors or defer PQ index creation while collecting enough training data.

For K = 256, standard K-means needs at least 256 training subvectors per group to learn 256 centroids, and a much larger representative sample is preferable for good quantization quality.

## 8. Can different documents share the same codebook?

Yes. All chunks within the same trained PQ index share its four codebooks, regardless of the documents they come from.

Similar embeddings can even have identical PQ codes:

| Chunk ID | Source document | PQ code |
|---|---|---|
| A1 | Document A | [12, 87, 154, 203] |
| B1 | Document B | [12, 87, 154, 203] |
| C1 | Document C | [32, 10, 75, 45] |

PQ does not merge these records. Each chunk retains its own identity and associated content or metadata. PQ compresses individual vector representations; deduplication reduces the number of distinct stored records.

## 9. What happens when a new document is very different?

The new embedding is still mapped to the nearest centroids in the existing codebooks. PQ encoding does not ordinarily create new centroids.

If new embeddings have a significantly different distribution from the training samples, quantization error can increase and retrieval quality can degrade. Retraining the codebooks on representative data and rebuilding or re-encoding the affected vector index may then be appropriate.

## 10. Training vs encoding

| Feature | PQ training | PQ encoding |
|---|---|---|
| Purpose | Learn representative centroids | Compress individual vectors |
| Algorithm | K-means clustering | Nearest centroid assignment |
| Input | Representative sample of embeddings | Individual embedding |
| Output | Shared codebooks | Sequence of centroid IDs |
| Frequency | Initial training or retraining | Every vector insertion into a trained PQ index |
| New centroids created? | Yes | No |

## 11. Key formulas

- Number of subvectors: `M = D / subvector_dimensions` (for equal-sized subdivisions).
- Number of codebooks: `M`.
- Total centroids: `M × K`.
- Possible PQ code combinations: `K^M` (not necessarily all observed in the dataset).
- Bits per centroid ID: `ceil(log2(K))`.
- Compressed vector size in bits: `M × ceil(log2(K))` with packed codes.
- Float32 codebook storage in bytes: `M × K × (D/M) × 4 = K × D × 4`.

### Key takeaway

**PQ training learns a shared dictionary of centroids from representative embeddings. PQ encoding reuses that dictionary to compress each existing or future embedding. The boundary between training and encoding is determined by the index implementation and configuration, not by a universal number of documents.**
