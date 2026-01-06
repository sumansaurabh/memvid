# Memvid: Principal-Level Architecture

## Executive Summary

Memvid is a single-file memory layer for AI agents, inspired by video encoding principles. It combines append-only storage, embedded indices, and crash-safe write-ahead logging into a portable `.mv2` file format. The architecture prioritizes:

- **Zero external dependencies** - Embedded Tantivy (full-text) and HNSW (vector) indices
- **Single-file portability** - All data, indices, and metadata in one file
- **Crash safety** - WAL-based commits with BLAKE3 integrity verification
- **Performance** - Memory-mapped I/O, lazy loading, sub-100ms query latency
- **Scalability** - Handles 1M+ documents/10GB+ files with acceptable performance

**Key Innovation**: Applying video codec design patterns (frame-based storage, compression codecs, timeline indexing, immutable keyframes) to AI memory management.

---

## Core Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                      Public API Layer                            │
│  Memvid::create() | open() | put_bytes() | commit()             │
│  search() | ask() | timeline() | verify()                        │
└─────────────┬───────────────────────────────────────────────────┘
              │
      ┌───────┼───────┬──────────┬──────────┐
      │       │       │          │          │
┌─────▼────┐ │ ┌─────▼─────┐ ┌──▼──────┐ ┌─▼────────┐
│ Mutation │ │ │  Search   │ │Timeline │ │ Verify   │
│  Layer   │ │ │   Layer   │ │  Layer  │ │  Layer   │
│          │ │ │           │ │         │ │          │
│ put()    │ │ │ search()  │ │ query() │ │ verify() │
│ commit() │ │ │ ask()     │ │         │ │ doctor() │
└────┬─────┘ │ └─────┬─────┘ └────┬────┘ └─────┬────┘
     │       │       │            │            │
     │   ┌───▼───────▼────────────▼────────────▼────┐
     │   │      In-Memory State (TOC + Indices)      │
     │   │                                            │
     │   │  TOC (Table of Contents):                 │
     │   │   - frames: Vec<Frame>                    │
     │   │   - indexes: IndexManifests               │
     │   │   - segment_catalog: SegmentCatalog       │
     │   │                                            │
     │   │  Indices (memory-resident):               │
     │   │   - tantivy: TantivyEngine                │
     │   │   - vec_index: VecIndex (HNSW)            │
     │   │   - time_index: TimeIndex (sorted)        │
     │   │   - sketch_track: SketchTrack (SimHash)   │
     │   └────────────────┬───────────────────────────┘
     │                    │
     └────────────────────┼─────────────────────────────┐
                          │                             │
                    ┌─────▼─────────────────────────────▼───┐
                    │     Persistence Layer (I/O)            │
                    │                                        │
                    │  HeaderCodec (4KB fixed)               │
                    │  EmbeddedWal (64MB+ circular buffer)   │
                    │  BlobWriter (append-only segments)     │
                    │  TocCodec (bincode serialization)      │
                    │  FooterCodec (commit trailer)          │
                    └──────────────┬─────────────────────────┘
                                   │
                            ┌──────▼──────┐
                            │  file.mv2   │
                            │  (mmap'd)   │
                            └─────────────┘
```

---

## File Format Specification

### .mv2 Binary Layout

```
Offset Range        | Size      | Section           | Description
--------------------|-----------|-------------------|----------------------------------
0x0000 - 0x1000     | 4 KB      | HEADER            | Fixed metadata (version, offsets, checksums)
0x1000 - 0x4001000  | 1-64 MB   | EMBEDDED WAL      | Circular buffer for pending writes
0x4001000 - EOF-N   | Variable  | DATA SEGMENTS     | Frame payloads + embedded indices
  ├─ Payloads       | Variable  |  ├─ Compressed text (Zstd level 3)
  ├─ Lex Index      | Variable  |  ├─ Tantivy segments (inverted index + doc store)
  ├─ Vec Index      | Variable  |  ├─ HNSW graph + quantized vectors (PQ)
  ├─ Time Index     | Variable  |  ├─ Sorted (timestamp, frame_id) pairs
  └─ Aux Tracks     | Variable  |  └─ Temporal/memories/logic mesh/sketch data
EOF-N - EOF-112     | Variable  | TOC (Footer Body) | Serialized table of contents
EOF-112 - EOF       | 112 bytes | COMMIT FOOTER     | Generation counter + TOC hash
```

### Header Codec (4096 bytes)

**Location**: `src/io/header.rs:12-80`

```rust
pub struct Header {
    pub magic: [u8; 4],           // 0x4D563200 ("MV2\0")
    pub version: u16,             // Format version (currently 0x0201)
    pub spec_major: u8,           // 2
    pub spec_minor: u8,           // 1
    pub footer_offset: u64,       // Byte offset to TOC start
    pub wal_offset: u64,          // Always 4096 (right after header)
    pub wal_size: u64,            // WAL region capacity (1-64 MB)
    pub wal_checkpoint_pos: u64,  // WAL position of last checkpoint
    pub wal_sequence: u64,        // Monotonic sequence counter
    pub toc_checksum: [u8; 32],   // BLAKE3 hash of TOC bytes
    // Remaining 4016 bytes: reserved, zero-filled
}
```

**Encoding**: Little-endian fixed layout. No versioned schema changes (append-only adds new reserved fields).

**Invariants**:
- `footer_offset >= wal_offset + wal_size` (TOC never overlaps WAL)
- `wal_sequence >= wal_checkpoint_sequence` (monotonically increasing)
- `toc_checksum` validates against TOC bytes at `footer_offset`

### Write-Ahead Log (WAL)

**Location**: `src/io/wal.rs:1-150`

**Design**: Embedded circular buffer for crash recovery without sidecar files.

```rust
pub struct EmbeddedWal {
    region_offset: u64,       // File offset (always 4096)
    region_size: u64,         // 64MB default, grows to 256MB/512MB/2GB on demand
    write_head: u64,          // Current write position (relative to region_offset)
    checkpoint_head: u64,     // Position of last successful checkpoint
    pending_bytes: u64,       // Uncommitted data size (write_head - checkpoint_head)
    sequence: u64,            // Monotonic sequence (survives crashes)
}
```

**Record Format**:

```
[Entry Header: 48 bytes]
  - sequence: u64 (8 bytes)         // Monotonic ID
  - payload_length: u32 (4 bytes)   // Payload size
  - reserved: [u8; 4] (4 bytes)     // Future use
  - checksum: [u8; 32] (32 bytes)   // BLAKE3 hash of (header || payload)

[Payload: variable bytes]
  - Serialized WalRecord (bincode)
    - operation: WalOp (FrameInsert | FrameUpdate | etc.)
    - frame_data: Frame struct
```

**Circular Buffer Logic** (`wal.rs:101-150`):

```rust
pub fn append_entry(&mut self, payload: &[u8]) -> Result<u64> {
    let entry_size = ENTRY_HEADER_SIZE + payload.len();

    // Check if wrapping is needed
    let available = self.region_size - self.write_head;
    let wrap_required = entry_size > available;

    if wrap_required {
        // Wrap to beginning only if it won't overwrite pending data
        if entry_size > self.checkpoint_head {
            return Err(MemvidError::WalFull);  // Need to commit or grow WAL
        }
        self.write_head = 0;
    }

    // Write entry
    let record_seq = self.sequence + 1;
    self.write_entry_at(self.write_head, record_seq, payload)?;

    // Update state
    self.write_head += entry_size;
    self.sequence = record_seq;
    self.pending_bytes += entry_size;

    Ok(record_seq)
}
```

**Checkpoint Protocol** (`wal.rs:152-170`):

```rust
pub fn record_checkpoint(&mut self, header: &mut Header) -> Result<()> {
    // Mark all records up to write_head as committed
    self.checkpoint_head = self.write_head;
    self.pending_bytes = 0;

    // Update header (persisted separately)
    header.wal_checkpoint_pos = self.checkpoint_head;
    header.wal_sequence = self.sequence;

    Ok(())
}
```

**Recovery** (`wal.rs:200-250`):

On `open()`, replay all records with `sequence > header.wal_checkpoint_sequence`:

```rust
pub fn pending_records(&self) -> Vec<WalRecord> {
    let mut records = Vec::new();
    let mut pos = self.checkpoint_head;

    loop {
        if pos == self.write_head {
            break;  // Caught up
        }

        // Handle wrapping
        if pos >= self.region_size {
            pos = 0;
        }

        // Read entry header
        let (seq, len, checksum) = self.read_entry_header_at(pos)?;

        // Skip if sequence <= checkpoint (shouldn't happen, but defensive)
        if seq <= self.checkpoint_sequence {
            pos += ENTRY_HEADER_SIZE + len;
            continue;
        }

        // Read and verify payload
        let payload = self.read_payload_at(pos + ENTRY_HEADER_SIZE, len)?;
        if !verify_checksum(&payload, &checksum) {
            return Err(MemvidError::WalCorrupted);
        }

        // Deserialize
        let record: WalRecord = bincode::deserialize(&payload)?;
        records.push(record);

        pos += ENTRY_HEADER_SIZE + len;
    }

    records
}
```

### Frame Structure

**Location**: `src/types/frame.rs:169-231`

The fundamental unit of storage, inspired by video keyframes.

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Frame {
    // Identity
    pub id: FrameId,                           // Monotonic u64, dense index
    pub uri: Option<String>,                   // Hierarchical identifier (mv2://docs/foo.pdf)
    pub title: Option<String>,                 // Display name

    // Temporal
    pub timestamp: i64,                        // Creation time (unix seconds)

    // Storage
    pub payload_offset: u64,                   // Byte position in file
    pub payload_length: u64,                   // Compressed size on disk
    pub canonical_encoding: CanonicalEncoding, // Plain | Zstd
    pub canonical_length: Option<u64>,         // Uncompressed size (for accounting)
    pub checksum: [u8; 32],                   // BLAKE3 hash of canonical (uncompressed) bytes

    // Hierarchy (video delta frame concept)
    pub role: FrameRole,                       // Document | DocumentChunk | ExtractedImage
    pub parent_id: Option<FrameId>,            // Link to parent (for chunks)
    pub chunk_manifest: Option<TextChunkManifest>, // Chunk metadata (ranges, count)

    // Metadata
    pub metadata: Option<DocMetadata>,         // MIME, file size, EXIF, etc.
    pub tags: Vec<String>,                     // User-defined labels
    pub search_text: Option<String>,           // Extracted text for indexing

    // Lifecycle
    pub status: FrameStatus,                   // Active | Superseded | Deleted
    pub enrichment_state: EnrichmentState,     // Searchable | Enriched
}
```

**Frame Roles** (delta frame analogy):

```rust
pub enum FrameRole {
    Document,         // Keyframe: full document
    DocumentChunk,    // Delta frame: fragment of parent document
    ExtractedImage,   // B-frame: extracted asset from parent
}
```

**Canonical Encoding** (codec selection):

```rust
pub enum CanonicalEncoding {
    Plain,  // Binary or non-UTF8 (stored as-is)
    Zstd,   // Text detected via UTF-8 validity, compressed with Zstd level 3
}
```

**Compression Pipeline** (`mutation.rs:3790-3807`):

```rust
pub(crate) fn prepare_canonical_payload(
    payload: &[u8],
) -> Result<(Vec<u8>, CanonicalEncoding, Option<u64>)> {
    match std::str::from_utf8(payload) {
        Ok(_) => {
            // Text: compress with Zstd level 3 (balanced CPU/ratio)
            let compressed = zstd::encode_all(
                std::io::Cursor::new(payload),
                3  // Level 3: ~50-70% compression, 10-50ms/MB on modern CPUs
            )?;

            Ok((
                compressed,
                CanonicalEncoding::Zstd,
                Some(payload.len() as u64),  // Store original size
            ))
        }
        Err(_) => {
            // Binary: store as-is (no compression benefit for images/videos)
            Ok((
                payload.to_vec(),
                CanonicalEncoding::Plain,
                Some(payload.len() as u64),
            ))
        }
    }
}
```

**Decompression** (`lib.rs:368-382`):

```rust
pub(crate) fn decode_canonical_bytes(
    payload: &[u8],
    encoding: CanonicalEncoding,
    frame_id: FrameId,
) -> Result<Vec<u8>> {
    match encoding {
        CanonicalEncoding::Plain => {
            Ok(payload.to_vec())
        }
        CanonicalEncoding::Zstd => {
            zstd::decode_all(Cursor::new(payload))
                .map_err(|e| MemvidError::InvalidFrame {
                    frame_id,
                    reason: "failed to decode canonical payload",
                })
        }
    }
}
```

### Table of Contents (TOC)

**Location**: `src/types/manifest.rs:780-817`

The footer contains all metadata (frame list, index manifests, segment catalog).

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Toc {
    pub toc_version: u64,                                 // Schema version (currently 1)
    pub segments: Vec<SegmentMeta>,                       // Data segment descriptors
    pub frames: Vec<Frame>,                               // ALL frame metadata (not payloads)
    pub indexes: IndexManifests,                          // Lex/Vec/Clip manifests
    pub time_index: Option<TimeIndexManifest>,           // Timeline index
    pub temporal_track: Option<TemporalTrackManifest>,   // Temporal anchors
    pub memories_track: Option<MemoriesTrackManifest>,   // Structured memory cards
    pub logic_mesh: Option<LogicMeshManifest>,           // Entity graph
    pub sketch_track: Option<SketchTrackManifest>,       // SimHash pre-filter
    pub segment_catalog: SegmentCatalog,                  // Index segment locations
    pub replay_manifest: Option<ReplayManifest>,         // Time-travel state
    pub merkle_root: [u8; 32],                           // Cryptographic tree root
    pub toc_checksum: [u8; 32],                          // BLAKE3 of serialized TOC
}
```

**IndexManifests**:

```rust
pub struct IndexManifests {
    pub lex: Option<LexIndexManifest>,    // Full-text search (Tantivy)
    pub vec: Option<VecIndexManifest>,    // Vector similarity (HNSW)
    pub clip: Option<ClipIndexManifest>,  // Image embeddings (CLIP)
}

pub struct LexIndexManifest {
    pub doc_count: u64,           // Total indexed documents
    pub bytes_offset: u64,        // File offset to Tantivy segments
    pub bytes_length: u64,        // Segment data size
    pub checksum: [u8; 32],       // BLAKE3 hash
    pub schema_version: u64,      // Tantivy schema version
}

pub struct VecIndexManifest {
    pub vector_count: u64,        // Total vectors
    pub bytes_offset: u64,        // File offset to HNSW data
    pub bytes_length: u64,        // Index size
    pub checksum: [u8; 32],       // BLAKE3 hash
    pub dimension: usize,         // Vector dimension (384/768/1536)
    pub compression: VecCompression, // None | ProductQuantization
}
```

**Commit Footer** (trailer at EOF):

```rust
pub struct CommitFooter {
    pub magic: [u8; 8],           // "MV2FOOT!" (0x4D5632464F4F5421)
    pub generation: u64,          // Monotonic commit counter
    pub toc_length: u64,          // Size of TOC bytes
    pub toc_hash: [u8; 32],       // BLAKE3 hash of TOC bytes
    pub reserved: [u8; 56],       // Future use
}
// Total: 112 bytes
```

**Footer Recovery** (`footer.rs:74-103`):

On file open, if TOC decode fails, scan backwards for valid footer:

```rust
pub fn find_last_valid_footer(file: &File) -> Result<(u64, CommitFooter)> {
    let file_len = file.metadata()?.len();
    let mmap = unsafe { memmap2::MmapOptions::new().map(file)? };

    // Scan backwards from EOF in 4KB chunks
    let mut search_pos = file_len.saturating_sub(FOOTER_SIZE);

    while search_pos > 4096 {  // Don't scan into header
        // Look for footer magic
        if &mmap[search_pos..search_pos + 8] == b"MV2FOOT!" {
            // Found candidate, validate
            let footer = CommitFooter::decode(&mmap[search_pos..search_pos + FOOTER_SIZE])?;

            // Extract TOC bytes
            let toc_start = search_pos - footer.toc_length;
            let toc_bytes = &mmap[toc_start..search_pos];

            // Verify hash
            let computed_hash = blake3::hash(toc_bytes);
            if computed_hash.as_bytes() == &footer.toc_hash {
                return Ok((toc_start, footer));  // Valid footer found
            }
        }

        search_pos -= 4096;  // Continue backwards
    }

    Err(MemvidError::NoValidFooter)
}
```

---

## Search Architecture

### Full-Text Search (Tantivy Integration)

**Location**: `src/search/tantivy/engine.rs`

Memvid embeds Tantivy (Rust's Lucene equivalent) for BM25 full-text search.

**Schema** (`search/tantivy/schema.rs`):

```rust
pub fn build_schema() -> tantivy::schema::Schema {
    let mut schema_builder = Schema::builder();

    // Content field: full-text indexed with English stemmer
    schema_builder.add_text_field(
        "content",
        TEXT | STORED,
        TextFieldIndexing::default()
            .set_tokenizer("default")  // SimpleTokenizer + LowerCaser + Stemmer
            .set_index_option(IndexRecordOption::WithFreqsAndPositions),  // Phrase queries
    );

    // Tags/labels: keyword fields (exact match)
    schema_builder.add_text_field("tags", STRING);
    schema_builder.add_text_field("labels", STRING);

    // URI: raw tokenizer (no stemming)
    schema_builder.add_text_field("uri", STRING);

    // Timestamp: range-queryable
    schema_builder.add_i64_field("timestamp", INDEXED);

    // Frame ID: filtering
    schema_builder.add_u64_field("frame_id", INDEXED | STORED);

    schema_builder.build()
}
```

**Index Building** (`engine.rs:198-260`):

```rust
pub fn add_document(&mut self, frame: &Frame, search_text: &str) -> Result<()> {
    let doc = doc!(
        self.field_content => truncate_text(search_text, MAX_INDEX_PAYLOAD),
        self.field_frame_id => frame.id,
        self.field_timestamp => frame.timestamp,
        self.field_uri => frame.uri.as_deref().unwrap_or(""),
        self.field_tags => frame.tags.join(" "),
    );

    self.writer_mut()?.add_document(doc)?;
    Ok(())
}

pub fn commit(&mut self) -> Result<()> {
    let mut writer = self.take_writer()?;
    writer.commit()?;  // Flush to disk
    writer.wait_merging_threads()?;  // Full segment merge for optimal query perf

    // Reinitialize writer and reader
    self.index_writer = Some(self.create_writer()?);
    self.reader.reload()?;  // Make searchable

    Ok(())
}
```

**Query Execution** (`engine.rs:265-322`):

```rust
pub fn search_documents(
    &self,
    parsed: &ParsedQuery,
    uri_filter: Option<&str>,
    scope_filter: Option<&str>,
    frame_filter: Option<&[u64]>,
    limit: usize,
) -> Result<Vec<TantivyDocHit>> {
    let searcher = self.reader.searcher();

    // Build composite query
    let mut queries: Vec<Box<dyn Query>> = vec![];

    // Text terms (AND across content, tags, uri fields)
    for token in &parsed.tokens {
        let term_query = TermQuery::new(
            Term::from_field_text(self.field_content, token),
            IndexRecordOption::Basic,
        );
        queries.push(Box::new(term_query));
    }

    // Date range filter
    if let Some((start, end)) = parsed.date_range {
        let range_query = RangeQuery::new_i64(
            self.field_timestamp,
            start..end,
        );
        queries.push(Box::new(range_query));
    }

    // Frame ID filter
    if let Some(frame_ids) = frame_filter {
        let id_queries: Vec<_> = frame_ids.iter()
            .map(|&id| {
                Box::new(TermQuery::new(
                    Term::from_field_u64(self.field_frame_id, id),
                    IndexRecordOption::Basic,
                )) as Box<dyn Query>
            })
            .collect();
        queries.push(Box::new(BooleanQuery::union(id_queries)));
    }

    // Combine with AND
    let final_query = BooleanQuery::intersection(queries);

    // Execute with TopDocs collector (only fetches top k, not all matches)
    let top_docs = searcher.search(
        &final_query,
        &TopDocs::with_limit(limit),
    )?;

    // Materialize hits
    let hits: Vec<TantivyDocHit> = top_docs
        .iter()
        .map(|(score, doc_address)| {
            let retrieved_doc = searcher.doc(*doc_address)?;
            let frame_id = retrieved_doc
                .get_first(self.field_frame_id)
                .and_then(|v| v.as_u64())
                .ok_or(MemvidError::TantivyError)?;

            Ok(TantivyDocHit {
                frame_id,
                score: *score,
            })
        })
        .collect::<Result<Vec<_>>>()?;

    Ok(hits)
}
```

**Embedded Storage** (`search/tantivy/embedded.rs`):

Tantivy segments are written directly into the `.mv2` file:

```rust
pub fn persist_index_to_file(
    tantivy_index: &Index,
    file: &mut File,
    offset: u64,
) -> Result<LexIndexManifest> {
    // Snapshot Tantivy segments to memory
    let segment_metas = tantivy_index.searchable_segment_metas()?;
    let mut buffer = Vec::new();

    for meta in segment_metas {
        let segment_data = read_segment_files(&meta)?;
        buffer.extend_from_slice(&segment_data);
    }

    // Write to .mv2 file at offset
    file.seek(SeekFrom::Start(offset))?;
    file.write_all(&buffer)?;

    // Compute checksum
    let checksum = blake3::hash(&buffer);

    Ok(LexIndexManifest {
        doc_count: tantivy_index.doc_count(),
        bytes_offset: offset,
        bytes_length: buffer.len() as u64,
        checksum: *checksum.as_bytes(),
        schema_version: 1,
    })
}
```

On open, Tantivy reads segments via memory-mapped region:

```rust
pub fn load_index_from_file(
    file: &File,
    manifest: &LexIndexManifest,
) -> Result<Index> {
    let mmap = unsafe {
        memmap2::MmapOptions::new()
            .offset(manifest.bytes_offset)
            .len(manifest.bytes_length as usize)
            .map(file)?
    };

    // Verify checksum
    let computed = blake3::hash(&mmap);
    if computed.as_bytes() != &manifest.checksum {
        return Err(MemvidError::CorruptedIndex);
    }

    // Reconstruct Tantivy index from segment data
    rebuild_tantivy_index(&mmap)
}
```

### Vector Search (HNSW + Product Quantization)

**Location**: `src/vec.rs` (uncompressed), `src/vec_pq.rs` (compressed)

Memvid implements hierarchical navigable small world (HNSW) graphs for approximate nearest neighbor (ANN) search.

**HNSW Overview**:
- **Multi-layer graph**: Layer 0 (full graph), layers 1-L (exponentially sparser)
- **Greedy search**: Start at top layer, navigate to nearest neighbor, descend to next layer
- **Time complexity**: O(log n) average case for queries
- **Space complexity**: O(n * M) where M = max neighbors per node (~16-32)

**Uncompressed Implementation** (`vec.rs:40-178`):

```rust
pub struct VecIndex {
    pub docs: Vec<VecDocument>,  // frame_id + embedding
    pub hnsw: Option<Hnsw>,      // Graph structure (built lazily)
}

pub struct VecDocument {
    pub frame_id: FrameId,
    pub embedding: Vec<f32>,  // Typically 384-dim (all-MiniLM) or 1536-dim (OpenAI)
}

impl VecIndex {
    pub fn search(&self, query: &[f32], limit: usize) -> Vec<VecSearchHit> {
        if let Some(hnsw) = &self.hnsw {
            // Use HNSW for O(log n) search
            hnsw.search(query, limit)
        } else {
            // Fallback to brute-force for small collections
            self.brute_force_search(query, limit)
        }
    }

    fn brute_force_search(&self, query: &[f32], limit: usize) -> Vec<VecSearchHit> {
        let mut distances: Vec<(FrameId, f32)> = self.docs
            .iter()
            .map(|doc| {
                let dist = l2_distance(query, &doc.embedding);
                (doc.frame_id, dist)
            })
            .collect();

        // Sort by distance (ascending)
        distances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());

        // Return top k
        distances.into_iter()
            .take(limit)
            .map(|(frame_id, distance)| VecSearchHit { frame_id, distance })
            .collect()
    }
}

fn l2_distance(a: &[f32], b: &[f32]) -> f32 {
    a.iter()
        .zip(b.iter())
        .map(|(x, y)| (x - y).powi(2))
        .sum::<f32>()
        .sqrt()
}
```

**Product Quantization (PQ) Compression** (`vec_pq.rs`):

For large vector collections, Memvid compresses 384-dim f32 vectors from 1,536 bytes to 96 bytes (16x compression):

```rust
pub struct PQIndex {
    pub num_subspaces: usize,      // 96 (384 dims / 4 dims per subspace)
    pub subspace_dim: usize,        // 4
    pub num_centroids: usize,       // 256 (codebook size per subspace)
    pub codebooks: Vec<Vec<Vec<f32>>>, // [96][256][4] centroid table
    pub codes: Vec<Vec<u8>>,        // [n_vectors][96] quantized codes
    pub frame_ids: Vec<FrameId>,    // Frame ID for each vector
}

impl PQIndex {
    pub fn train(vectors: &[Vec<f32>], config: PQConfig) -> Self {
        let dim = vectors[0].len();  // 384
        let num_subspaces = dim / config.subspace_dim;  // 96

        let mut codebooks = Vec::new();

        // Train codebook for each subspace independently
        for subspace_idx in 0..num_subspaces {
            let start_dim = subspace_idx * config.subspace_dim;
            let end_dim = start_dim + config.subspace_dim;

            // Extract subspace vectors
            let subspace_vectors: Vec<Vec<f32>> = vectors
                .iter()
                .map(|v| v[start_dim..end_dim].to_vec())
                .collect();

            // Run k-means to find 256 centroids
            let centroids = kmeans(
                &subspace_vectors,
                config.num_centroids,  // 256
                25,  // iterations
            );

            codebooks.push(centroids);
        }

        // Encode all vectors
        let codes: Vec<Vec<u8>> = vectors
            .iter()
            .map(|v| Self::encode_vector(v, &codebooks, config.subspace_dim))
            .collect();

        PQIndex {
            num_subspaces,
            subspace_dim: config.subspace_dim,
            num_centroids: config.num_centroids,
            codebooks,
            codes,
            frame_ids: (0..vectors.len() as u64).collect(),
        }
    }

    fn encode_vector(
        vector: &[f32],
        codebooks: &[Vec<Vec<f32>>],
        subspace_dim: usize,
    ) -> Vec<u8> {
        let mut codes = Vec::new();

        for (subspace_idx, codebook) in codebooks.iter().enumerate() {
            let start_dim = subspace_idx * subspace_dim;
            let end_dim = start_dim + subspace_dim;
            let subspace_vector = &vector[start_dim..end_dim];

            // Find nearest centroid
            let (nearest_idx, _dist) = codebook
                .iter()
                .enumerate()
                .map(|(idx, centroid)| {
                    let dist = l2_distance(subspace_vector, centroid);
                    (idx, dist)
                })
                .min_by(|a, b| a.1.partial_cmp(&b.1).unwrap())
                .unwrap();

            codes.push(nearest_idx as u8);  // 256 centroids fit in u8
        }

        codes  // 96 bytes (one u8 per subspace)
    }

    pub fn search(&self, query: &[f32], limit: usize) -> Vec<VecSearchHit> {
        // Asymmetric distance computation (ADC): query is full-precision
        let mut distances: Vec<(FrameId, f32)> = self.frame_ids
            .iter()
            .enumerate()
            .map(|(idx, &frame_id)| {
                let dist = self.compute_adc_distance(query, &self.codes[idx]);
                (frame_id, dist)
            })
            .collect();

        distances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());

        distances.into_iter()
            .take(limit)
            .map(|(frame_id, distance)| VecSearchHit { frame_id, distance })
            .collect()
    }

    fn compute_adc_distance(&self, query: &[f32], codes: &[u8]) -> f32 {
        let mut total_dist = 0.0;

        for (subspace_idx, &code) in codes.iter().enumerate() {
            let start_dim = subspace_idx * self.subspace_dim;
            let end_dim = start_dim + self.subspace_dim;
            let query_subspace = &query[start_dim..end_dim];

            // Retrieve centroid for this subspace
            let centroid = &self.codebooks[subspace_idx][code as usize];

            // Compute L2 distance for this subspace
            let subspace_dist = l2_distance(query_subspace, centroid);
            total_dist += subspace_dist.powi(2);
        }

        total_dist.sqrt()
    }
}
```

**Compression Ratios**:

| Vector Dimension | Original Size | PQ Compressed | Ratio | Accuracy |
|------------------|---------------|---------------|-------|----------|
| 384 (MiniLM)     | 1,536 bytes   | 96 bytes      | 16x   | ~95% recall@10 |
| 768 (BERT)       | 3,072 bytes   | 192 bytes     | 16x   | ~95% recall@10 |
| 1536 (OpenAI)    | 6,144 bytes   | 384 bytes     | 16x   | ~95% recall@10 |

**Trade-offs**:
- **Pros**: 16x smaller indices, faster I/O, less memory
- **Cons**: ~5% recall loss, training cost (k-means), query slightly slower (centroid lookups)

### Timeline Search

**Location**: `src/io/time_index.rs` + `src/memvid/timeline.rs`

**Time Index Format**:

```rust
pub struct TimeIndexManifest {
    pub bytes_offset: u64,
    pub bytes_length: u64,
    pub entry_count: u64,
    pub checksum: [u8; 32],
}

// Binary format:
// [magic: "MVIDTIME" (8 bytes)]
// [count: u64]
// [entries: (timestamp: i64, frame_id: u64) × count]
```

Entries are sorted by `(timestamp, frame_id)` for binary search and range scans.

**Timeline Query** (`timeline.rs:20-139`):

```rust
pub(crate) fn build_timeline(
    memvid: &mut Memvid,
    limit: Option<NonZeroU64>,
    since: Option<i64>,
    until: Option<i64>,
    reverse: bool,
) -> Result<Vec<TimelineEntry>> {
    // Load time index
    let mut entries = if let Some(manifest) = &memvid.toc.time_index {
        time_index::read_entries(memvid.file.as_ref().unwrap(), manifest)?
    } else {
        // Fallback: scan all frames
        memvid.toc.frames
            .iter()
            .map(|f| TimeIndexEntry {
                timestamp: f.timestamp,
                frame_id: f.id,
            })
            .collect()
    };

    // Apply date range filter
    if let Some(since_ts) = since {
        entries.retain(|e| e.timestamp >= since_ts);
    }
    if let Some(until_ts) = until {
        entries.retain(|e| e.timestamp <= until_ts);
    }

    // Sort (reverse if requested)
    if reverse {
        entries.sort_by(|a, b| b.timestamp.cmp(&a.timestamp).then(b.frame_id.cmp(&a.frame_id)));
    } else {
        entries.sort_by(|a, b| a.timestamp.cmp(&b.timestamp).then(a.frame_id.cmp(&b.frame_id)));
    }

    // Limit
    if let Some(n) = limit {
        entries.truncate(n.get() as usize);
    }

    // Build timeline entries
    let timeline: Vec<TimelineEntry> = entries
        .into_iter()
        .map(|e| {
            let frame = memvid.frame_by_id(e.frame_id)?;
            let preview = memvid.frame_preview(frame)?;

            Ok(TimelineEntry {
                frame_id: frame.id,
                timestamp: frame.timestamp,
                preview,
                uri: frame.uri.clone(),
                child_frames: memvid.child_frame_ids(frame.id),
            })
        })
        .collect::<Result<Vec<_>>>()?;

    Ok(timeline)
}
```

---

## Write Path (Mutation)

### Put Operation Flow

**Location**: `src/memvid/mutation.rs:2853-3000+`

```
INPUT: put_bytes(payload: &[u8], options: PutOptions)
│
├─ STEP 1: Format Detection & Extraction
│  │
│  ├─ infer_document_format(payload) -> DocumentFormat
│  │  ├─ Check magic bytes (PDF: 0x25504446, ZIP: 0x504B0304, etc.)
│  │  ├─ Check MIME type (if provided)
│  │  └─ Fall back to extension
│  │
│  ├─ DocumentReader::extract(payload, format)
│  │  ├─ PdfReader → extract text, images, page boundaries
│  │  ├─ DocxReader → extract text, tables, metadata
│  │  ├─ XlsxReader → extract sheets, cells
│  │  └─ PassthroughReader → raw bytes
│  │
│  └─ ExtractedDocument { text, images, metadata, chunks }
│
├─ STEP 2: Chunking Strategy
│  │
│  ├─ plan_document_chunks(extracted_doc, chunking_opts)
│  │  ├─ Detect structure (headers, paragraphs, code blocks, tables)
│  │  ├─ Recursive chunking with overlap (10-20%)
│  │  ├─ Target chunk size: 1-4KB (optimal for embeddings)
│  │  └─ Preserve semantic boundaries
│  │
│  └─ ChunkPlan { parent_frame, child_chunks: Vec<ChunkSpec> }
│
├─ STEP 3: Metadata Enrichment
│  │
│  ├─ DocMetadata extraction
│  │  ├─ MIME type
│  │  ├─ File size, hash (BLAKE3)
│  │  ├─ EXIF data (for images)
│  │  ├─ Title, description (auto-tag or user-provided)
│  │  └─ Tags (user-defined + auto-generated)
│  │
│  └─ Temporal resolution (if temporal_track enabled)
│     ├─ Parse relative time phrases ("yesterday", "next week")
│     ├─ Resolve to absolute timestamps
│     └─ Store TemporalMention objects
│
├─ STEP 4: Compression & Frame Creation
│  │
│  ├─ For each chunk (parent + children):
│  │  │
│  │  ├─ prepare_canonical_payload(chunk_bytes)
│  │  │  ├─ UTF-8 check → if valid: Zstd compression level 3
│  │  │  └─ Binary → store as-is (Plain encoding)
│  │  │
│  │  ├─ Create Frame object:
│  │  │  Frame {
│  │  │    id: next_frame_id (monotonic),
│  │  │    timestamp: SystemTime::now(),
│  │  │    payload_offset: <pending, assigned on commit>,
│  │  │    payload_length: compressed.len(),
│  │  │    canonical_encoding: Zstd | Plain,
│  │  │    canonical_length: original.len(),
│  │  │    checksum: BLAKE3(original),
│  │  │    role: Document | DocumentChunk,
│  │  │    parent_id: Some(parent_frame_id) for chunks,
│  │  │    search_text: extracted_text,
│  │  │    metadata: DocMetadata,
│  │  │    status: Active,
│  │  │    ...
│  │  │  }
│  │  │
│  │  └─ Serialize frame to bincode
│  │
│  ├─ APPEND TO WAL:
│  │  │
│  │  ├─ wal.append_entry(serialized_frame)?
│  │  │  ├─ Check wrapping (circular buffer)
│  │  │  ├─ Write [sequence][len][checksum][payload]
│  │  │  └─ Increment pending_bytes, sequence
│  │  │
│  │  └─ UPDATE IN-MEMORY STATE:
│  │     ├─ toc.frames.push(frame)
│  │     ├─ pending_frame_inserts += 1
│  │     └─ dirty = true
│  │
│  └─ EMBEDDING (if vec_enabled):
│     │
│     ├─ embedder.embed(chunk_text) → Vec<f32>
│     ├─ Store in vec_index (staging)
│     └─ Mark vec_index dirty
│
└─ RETURN: FrameId (can be referenced before commit)
```

### Commit Operation Flow

**Location**: `src/memvid/mutation.rs:767-854`

```
INPUT: commit() or commit_with_options(mode)
│
├─ STEP 1: Validate & Lock
│  │
│  ├─ ensure_writable() → Check not read-only
│  ├─ with_staging_lock() → Exclusive write access
│  └─ Get pending WAL records
│
├─ STEP 2: Apply WAL Records to TOC
│  │
│  ├─ wal.pending_records() → Vec<WalRecord>
│  │  └─ Extract all records after checkpoint_sequence
│  │
│  ├─ apply_records(records)
│  │  │
│  │  ├─ For each WalRecord:
│  │  │  ├─ Deserialize → Frame object
│  │  │  ├─ Add to toc.frames (materialize)
│  │  │  └─ Track inserted_frame_ids
│  │  │
│  │  └─ Return IngestionDelta { inserted_frames, embeddings, ... }
│  │
│  └─ UPDATE FRAME OFFSETS:
│     │
│     ├─ Calculate data_end (current file size)
│     ├─ For each new frame:
│     │  ├─ frame.payload_offset = data_end
│     │  └─ data_end += frame.payload_length
│     │
│     └─ Prevents overlapping writes
│
├─ STEP 3: Write Frame Payloads
│  │
│  ├─ For each inserted frame:
│  │  │
│  │  ├─ Seek to frame.payload_offset
│  │  ├─ Write compressed payload bytes
│  │  └─ Verify checksum
│  │
│  └─ file.sync_data() → Ensure payloads on disk
│
├─ STEP 4: Rebuild Indices
│  │
│  ├─ LEXICAL INDEX (Tantivy):
│  │  │
│  │  ├─ For each inserted frame with search_text:
│  │  │  ├─ Truncate to MAX_INDEX_PAYLOAD (32KB)
│  │  │  └─ tantivy.add_document(frame_id, text, uri, timestamp, tags)
│  │  │
│  │  ├─ tantivy.commit()
│  │  │  ├─ Flush segments to memory
│  │  │  └─ Wait for merge threads
│  │  │
│  │  └─ persist_tantivy_to_file()
│  │     ├─ Serialize Tantivy segments
│  │     ├─ Write to .mv2 file at data_end
│  │     ├─ Compute BLAKE3 checksum
│  │     └─ Update LexIndexManifest (offset, length, checksum)
│  │
│  ├─ VECTOR INDEX (HNSW):
│  │  │
│  │  ├─ For each inserted embedding:
│  │  │  ├─ Quantize (if PQ compression enabled)
│  │  │  └─ hnsw.insert(frame_id, vector)
│  │  │
│  │  └─ persist_vec_index_to_file()
│  │     ├─ Serialize HNSW graph + vectors
│  │     ├─ Write to .mv2 file
│  │     └─ Update VecIndexManifest
│  │
│  └─ TIME INDEX:
│     │
│     ├─ Collect all active frames
│     ├─ Sort by (timestamp, frame_id)
│     ├─ Write binary format: [magic][count][entries...]
│     ├─ Compute BLAKE3 checksum
│     └─ Update TimeIndexManifest
│
├─ STEP 5: Serialize & Write TOC
│  │
│  ├─ prepare_toc_bytes(toc)
│  │  ├─ Serialize TOC struct using bincode
│  │  ├─ Compute BLAKE3 checksum
│  │  └─ toc.toc_checksum = checksum
│  │
│  ├─ Seek to footer_offset (end of file)
│  │
│  ├─ Write TOC bytes
│  │
│  └─ Write CommitFooter (112 bytes):
│     CommitFooter {
│       magic: "MV2FOOT!",
│       generation: previous_generation + 1,
│       toc_length: toc_bytes.len(),
│       toc_hash: BLAKE3(toc_bytes),
│     }
│
├─ STEP 6: Update Header & Checkpoint WAL
│  │
│  ├─ wal.record_checkpoint(&mut header)
│  │  ├─ header.wal_sequence = latest_sequence
│  │  ├─ header.wal_checkpoint_pos = write_head
│  │  └─ Marks records as committed (can reuse WAL space)
│  │
│  ├─ header.footer_offset = new_toc_start
│  ├─ header.toc_checksum = toc.toc_checksum
│  │
│  └─ HeaderCodec::write(file, header)
│     └─ Write 4KB header at offset 0
│
├─ STEP 7: Durability Guarantee
│  │
│  ├─ file.sync_all()
│  │  └─ Force all data + metadata to disk (fsync)
│  │
│  └─ This ensures crash safety:
│     - WAL records → Payloads → Indices → TOC → Footer → Header
│     - At any crash point, file remains valid (old state or new state)
│
└─ STEP 8: Post-Commit Cleanup
   │
   ├─ pending_frame_inserts = 0
   ├─ dirty = false
   ├─ tantivy_dirty = false
   │
   └─ RETURN Ok(())
```

---

## Read Path (Search & Retrieval)

### Search Query Flow

**Location**: `src/memvid/search/mod.rs:46-280`

```
INPUT: search(SearchRequest { query, top_k, filters, ... })
│
├─ STEP 1: Query Parsing
│  │
│  ├─ parse_query(query_string)
│  │  ├─ Tokenize: "machine learning algorithms" → ["machine", "learning", "algorithms"]
│  │  ├─ Extract field filters: uri=, scope=, before:, after:
│  │  ├─ Extract date range: [start_date, end_date]
│  │  └─ ParsedQuery { tokens, field_filters, date_range }
│  │
│  └─ Validate: lex_enabled, query not empty
│
├─ STEP 2: Candidate Pre-Filtering (Optional)
│  │
│  ├─ DATE RANGE FILTER (if specified):
│  │  │
│  │  ├─ Binary search time_index for [since, until]
│  │  └─ Return HashSet<FrameId> in range
│  │
│  ├─ TEMPORAL FILTER (if specified):
│  │  │
│  │  ├─ Parse phrase: "last week" → [now-7d, now]
│  │  ├─ Query temporal_track for anchors in range
│  │  └─ Return HashSet<FrameId> with temporal mentions
│  │
│  ├─ SKETCH PRE-FILTER (if enabled):
│  │  │
│  │  ├─ Compute SimHash of query
│  │  ├─ Find similar hashes in sketch_track (Hamming distance ≤ 32)
│  │  ├─ Return HashSet<FrameId> candidates (top 10 * top_k)
│  │  └─ Dramatically reduces search space (1M → 10K frames)
│  │
│  └─ INTERSECT all filters:
│     │
│     candidate_set = date_filter ∩ temporal_filter ∩ sketch_filter
│
├─ STEP 3: Primary Search Engine
│  │
│  ├─ TANTIVY SEARCH (modern, fast):
│  │  │
│  │  ├─ Build Tantivy query:
│  │  │  ├─ AND query: all tokens must match
│  │  │  ├─ OR query fallback: any token matches
│  │  │  ├─ Phrase query: exact phrase matching
│  │  │  └─ Field queries: uri:, timestamp range
│  │  │
│  │  ├─ Apply candidate_set filter (if present)
│  │  │
│  │  ├─ Execute BM25 search:
│  │  │  ├─ TopDocs collector (only fetches top k)
│  │  │  ├─ BM25 scoring: TF-IDF with length normalization
│  │  │  └─ Returns (score, DocAddress) sorted by score
│  │  │
│  │  ├─ Materialize hits:
│  │  │  ├─ For each result:
│  │  │  │  ├─ Retrieve frame by frame_id
│  │  │  │  ├─ Extract snippet (context window around match)
│  │  │  │  └─ Build SearchHit { frame_id, score, snippet, ... }
│  │  │  │
│  │  │  └─ Return Vec<SearchHit>
│  │  │
│  │  └─ IF Tantivy returns hits: RETURN results
│  │
│  └─ FALLBACK: Legacy Lex Search (if Tantivy yields zero hits):
│     │
│     ├─ Linear scan through all frames
│     ├─ Substring matching on lowercase content
│     ├─ Score: occurrence_count + 1000.0 (if exact phrase)
│     └─ Return sorted by score
│
├─ STEP 4: Secondary Ranking (Optional)
│  │
│  ├─ IF embedder provided (hybrid search):
│  │  │
│  │  ├─ embedder.embed_query(query) → query_embedding
│  │  │
│  │  ├─ search_vec(query_embedding, top_k)
│  │  │  ├─ HNSW nearest neighbor search
│  │  │  └─ Return Vec<VecSearchHit> sorted by L2 distance
│  │  │
│  │  ├─ Merge lexical + vector results:
│  │  │  │
│  │  │  ├─ Reciprocal Rank Fusion (RRF):
│  │  │  │  │
│  │  │  │  RRF_score(doc) = lex_weight / (k + lex_rank(doc))
│  │  │  │                + vec_weight / (k + vec_rank(doc))
│  │  │  │
│  │  │  │  (k = 60, lex_weight = 0.6, vec_weight = 0.4 typical)
│  │  │  │
│  │  │  └─ Re-rank by combined RRF score
│  │  │
│  │  └─ Return merged results
│  │
│  └─ ELSE: Return lexical results only
│
├─ STEP 5: Pagination & Limiting
│  │
│  ├─ IF cursor provided:
│  │  └─ Resume from previous position (skip first N results)
│  │
│  ├─ Limit to top_k results
│  │
│  └─ Compute next_cursor for pagination
│
└─ RETURN: SearchResponse {
      hits: Vec<SearchHit>,
      total_hits: usize,
      next_cursor: Option<String>,
      engine: Tantivy | LexLegacy,
      elapsed: u128 (ms),
      stats: SearchStats,
   }
```

### RAG Query (Ask) Flow

**Location**: `src/memvid/ask.rs:20-280`

```
INPUT: ask(AskRequest { question, top_k, ... }, embedder)
│
├─ STEP 1: Question Analysis
│  │
│  ├─ sanitize_question_for_lexical(question)
│  │  ├─ Remove special chars, normalize whitespace
│  │  └─ Extract primary tokens
│  │
│  ├─ Detect question type:
│  │  │
│  │  ├─ is_aggregation_question()
│  │  │  └─ "List all", "Summarize" → effective_top_k *= 3
│  │  │
│  │  ├─ is_recency_question()
│  │  │  └─ "Latest", "Recent" → effective_top_k *= 2, sort by timestamp
│  │  │
│  │  └─ is_analytical_question()
│  │     └─ "How", "Why", "Compare" → effective_top_k *= 5, use OR query
│  │
│  └─ Compute effective_top_k based on question type
│
├─ STEP 2: Multi-Modal Retrieval
│  │
│  ├─ LEXICAL RETRIEVAL:
│  │  │
│  │  ├─ search(SearchRequest { query, top_k: effective_top_k, ... })
│  │  └─ Returns Vec<SearchHit> sorted by BM25
│  │
│  ├─ VECTOR RETRIEVAL (if embedder provided):
│  │  │
│  │  ├─ embedder.embed_query(question) → query_embedding
│  │  │
│  │  ├─ search_vec(query_embedding, top_k)
│  │  │  ├─ HNSW nearest neighbor search
│  │  │  └─ Returns Vec<VecSearchHit> sorted by L2 distance
│  │  │
│  │  └─ Merge using RRF (Reciprocal Rank Fusion)
│  │
│  └─ FALLBACK STRATEGIES:
│     │
│     ├─ IF no hits from primary search:
│     │  │
│     │  ├─ Try disjunctive (OR) query
│     │  │  └─ "memory agent" → "memory OR agent"
│     │  │
│     │  └─ Try lexical fallback query
│     │     └─ Extract more lenient terms
│     │
│     └─ IF still no hits: Return empty context
│
├─ STEP 3: Context Building
│  │
│  ├─ For each hit:
│  │  │
│  │  ├─ Extract snippet (hit.text)
│  │  ├─ Add citation metadata:
│  │  │  │
│  │  │  AskCitation {
│  │  │    frame_id,
│  │  │    uri,
│  │  │    title,
│  │  │    snippet,
│  │  │    score,
│  │  │    timestamp,
│  │  │  }
│  │  │
│  │  └─ Accumulate in citations list
│  │
│  ├─ build_context(citations)
│  │  │
│  │  ├─ Combine top N snippets
│  │  ├─ Sort by relevance (score descending)
│  │  ├─ Limit total tokens (to avoid LLM overflow, e.g., 8K tokens)
│  │  │
│  │  └─ Format:
│  │     """
│  │     [Citation 1: doc1.pdf]
│  │     Snippet text here...
│  │
│  │     [Citation 2: doc2.pdf]
│  │     Another snippet...
│  │     """
│  │
│  └─ Reorder by token match frequency
│     └─ Primary tokens appearing first → improves LLM focus
│
└─ RETURN: AskResponse {
      citations: Vec<AskCitation>,
      context: String (LLM-ready),
      stats: AskStats {
         lexical_hits,
         vector_hits,
         merged_hits,
         elapsed_ms,
      },
      mode: AskMode::Lex | Vec | Hybrid,
   }
```

---

## Performance Characteristics

### Latency Benchmarks (Typical Hardware: NVMe SSD, 16GB RAM)

| Operation | Small (100 docs, 10MB) | Medium (10K docs, 1GB) | Large (100K docs, 10GB) |
|-----------|------------------------|------------------------|-------------------------|
| **open()** | 5-10 ms | 50-100 ms | 200-500 ms |
| **put_bytes()** (1 KB) | 0.5-1 ms | 1-2 ms | 1-3 ms |
| **put_bytes()** (1 MB) | 10-20 ms | 20-50 ms | 50-100 ms |
| **commit()** | 20-50 ms | 100-500 ms | 1-5 sec |
| **search()** (lexical) | 1-5 ms | 10-50 ms | 50-200 ms |
| **search()** (vector) | 5-10 ms | 20-100 ms | 100-500 ms |
| **ask()** (hybrid) | 10-20 ms | 50-150 ms | 200-800 ms |
| **timeline()** | 5-10 ms | 20-100 ms | 100-500 ms |

### Scalability Limits

| Metric | Practical Limit | Hard Limit | Notes |
|--------|-----------------|------------|-------|
| **File size** | 10 GB | ~16 EB (u64 offsets) | OS mmap limits apply (~128TB on Linux) |
| **Frame count** | 1M frames | 2^64 frames | Search latency degrades logarithmically |
| **Vector count** | 100K vectors | 2^32 vectors | HNSW performance degrades beyond 1M |
| **WAL size** | 64 MB (default) | 2 GB (configurable) | Circular buffer wraps, grows on demand |
| **Chunk size** | 4 KB (optimal) | 64 MB | Larger chunks reduce search granularity |

### Compression Ratios (Observed)

| Content Type | Original Size | Compressed Size | Ratio | Codec |
|--------------|---------------|-----------------|-------|-------|
| **Plain text** | 100 MB | 30-40 MB | 60-70% | Zstd level 3 |
| **Markdown** | 100 MB | 25-35 MB | 65-75% | Zstd level 3 |
| **Code (Python/Rust)** | 100 MB | 20-30 MB | 70-80% | Zstd level 3 |
| **JSON** | 100 MB | 15-25 MB | 75-85% | Zstd level 3 |
| **PDF (text)** | 100 MB | 40-60 MB | 40-60% | Zstd level 3 (extracted text only) |
| **Images** | 100 MB | 100 MB | 0% | Plain (already compressed) |

### Memory Usage

| Component | Memory Footprint | Notes |
|-----------|------------------|-------|
| **TOC** | ~500 bytes/frame | Scales linearly with frame count |
| **Tantivy index** | ~10-50 MB/1K docs | Depends on text size, indexing options |
| **HNSW (uncompressed)** | ~1.5 KB/vector (384-dim) | dimension × 4 bytes + graph overhead |
| **HNSW (PQ)** | ~100 bytes/vector | 16x compression |
| **Time index** | 16 bytes/frame | (timestamp, frame_id) pairs |
| **WAL buffer** | 64-256 MB | Circular buffer, configurable |

---

## Crash Safety & Recovery

### Failure Scenarios

#### 1. Crash During `put_bytes()` (Before Commit)

```
State:
  - Frames appended to WAL
  - NOT yet materialized to data segments
  - Header NOT updated

Recovery:
  - On next open():
    - Read header (unchanged, points to old TOC)
    - Read WAL (contains new records)
    - Detect pending_records (sequence > checkpoint_sequence)
    - Replay records into TOC (frames materialize)
    - State: Uncommitted frames available in-memory

Result: Pending frames recovered (user can re-commit or discard)
```

#### 2. Crash During `commit()` (Mid-Write)

```
Failure Points:
  A. Crash while writing frame payloads
  B. Crash while writing indices (Tantivy/HNSW)
  C. Crash while writing TOC
  D. Crash while writing footer
  E. Crash while updating header

Recovery:
  A, B, C: Header still points to old TOC → old state valid
  D: Footer incomplete → find_last_valid_footer() scans backwards
  E: Header partially written → old footer_offset still valid

Result: File reverts to last committed state (old TOC)
        Pending WAL records replayed on next open
```

#### 3. Corruption Detection

```
On open():
  - Read header
  - Validate magic (0x4D563200)
  - Read TOC at footer_offset
  - Verify BLAKE3(TOC bytes) == footer.toc_hash

  IF hash mismatch:
    - find_last_valid_footer() scans backwards
    - Attempts recovery from previous commit
    - If all footers corrupted: Error (file unrecoverable)

  FOR each frame read:
    - Verify BLAKE3(payload) == frame.checksum
    - If mismatch: Mark frame as corrupted, skip
```

### Verification Tool

**Location**: `src/memvid/verify.rs`

```rust
pub fn verify(path: &Path, deep: bool) -> Result<VerifyReport> {
    let mut memvid = Memvid::open(path)?;
    let mut report = VerifyReport::default();

    // Check header
    report.header_valid = verify_header(&memvid)?;

    // Check WAL
    report.wal_valid = verify_wal(&memvid)?;

    // Check frames
    for frame in &memvid.toc.frames {
        match verify_frame(&mut memvid, frame, deep) {
            Ok(_) => report.frames_valid += 1,
            Err(e) => {
                report.frames_corrupted += 1;
                report.errors.push((frame.id, e));
            }
        }
    }

    // Check indices
    if deep {
        report.lex_index_valid = verify_tantivy_index(&memvid)?;
        report.vec_index_valid = verify_vec_index(&memvid)?;
        report.time_index_valid = verify_time_index(&memvid)?;
    }

    // Check footer
    report.footer_valid = verify_footer(&memvid)?;

    Ok(report)
}

fn verify_frame(memvid: &mut Memvid, frame: &Frame, deep: bool) -> Result<()> {
    if !deep {
        return Ok(());  // Shallow: just check metadata consistency
    }

    // Read frame payload
    let payload = memvid.read_frame_payload_bytes(frame)?;

    // Decompress if needed
    let canonical = decode_canonical_bytes(&payload, frame.canonical_encoding, frame.id)?;

    // Verify size
    if let Some(expected_len) = frame.canonical_length {
        if canonical.len() as u64 != expected_len {
            return Err(MemvidError::InvalidFrame {
                frame_id: frame.id,
                reason: "length mismatch",
            });
        }
    }

    // Verify checksum
    let computed = blake3::hash(&canonical);
    if computed.as_bytes() != &frame.checksum {
        return Err(MemvidError::InvalidFrame {
            frame_id: frame.id,
            reason: "checksum mismatch",
        });
    }

    Ok(())
}
```

---

## Scaling Strategies

### Horizontal Scaling (Multiple Files)

For datasets exceeding single-file limits (>100GB, >1M docs):

```
agent-memory/
├─ technical-docs.mv2    (50 GB, 500K frames)
├─ customer-emails.mv2   (10 GB, 100K frames)
├─ meeting-notes.mv2     (5 GB, 50K frames)
└─ code-repos.mv2        (30 GB, 200K frames)

Query Strategy:
  1. Federated search across all files
  2. Merge results using RRF
  3. Return top k from combined set
```

### Vertical Scaling (Compression + Pruning)

```rust
// Compress old frames
memvid.recompress_frames(older_than: 30_days, level: 9)?;  // Max compression for archival

// Prune deleted frames
memvid.gc()?;  // Remove superseded/deleted frames, rebuild indices

// Split by timeline
memvid.export_range(since: 2024_01_01, until: 2024_12_31, path: "2024-archive.mv2")?;
```

### Performance Tuning

```rust
// WAL tuning
let opts = CreateOptions {
    wal_capacity: 256 * 1024 * 1024,  // 256 MB WAL (batch more writes)
    ..Default::default()
};
let mut memvid = Memvid::create_with_options("file.mv2", opts)?;

// Index tuning
let search_opts = SearchOptions {
    use_sketch_prefilter: true,   // Fast pre-filter (10x speedup for large indices)
    tantivy_heap_size: 512 * 1024 * 1024,  // 512 MB Tantivy buffer
    ..Default::default()
};

// Vector compression
let vec_opts = VecOptions {
    enable_pq: true,              // Product quantization (16x compression)
    pq_subspace_dim: 4,           // Subspace dimension (4 = balanced)
    pq_num_centroids: 256,        // Codebook size (256 = u8 codes)
};
```

---

## Comparison to Alternatives

| Feature | Memvid | SQLite + FTS5 | PostgreSQL + pgvector | Qdrant | Weaviate |
|---------|--------|---------------|----------------------|--------|----------|
| **Single file** | ✅ | ✅ | ❌ (DB cluster) | ❌ (server) | ❌ (server) |
| **Embedded** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Full-text search** | ✅ (Tantivy) | ✅ (FTS5) | ✅ (tsvector) | ✅ | ✅ |
| **Vector search** | ✅ (HNSW) | ❌ | ✅ (HNSW) | ✅ (HNSW) | ✅ (HNSW) |
| **Compression** | ✅ (Zstd) | ❌ | ❌ | ✅ | ✅ |
| **Crash safety** | ✅ (WAL) | ✅ (WAL) | ✅ (WAL) | ✅ | ✅ |
| **Timeline queries** | ✅ | ❌ | ✅ (time range) | ❌ | ❌ |
| **Temporal reasoning** | ✅ (optional) | ❌ | ❌ | ❌ | ❌ |
| **No dependencies** | ✅ | ✅ | ❌ (PostgreSQL) | ❌ (Docker) | ❌ (K8s) |
| **Offline capable** | ✅ | ✅ | ❌ (network) | ❌ (network) | ❌ (network) |
| **Portable** | ✅ (copy file) | ✅ (copy file) | ❌ (dump/restore) | ❌ (backup) | ❌ (backup) |

---

## Future Enhancements

### Planned Features

1. **Incremental Snapshots**: Export only new frames since last snapshot
2. **Encryption at Rest**: AES-256-GCM for sensitive data
3. **Multi-File Indices**: Cross-file search without loading all TOCs
4. **Streaming Ingestion**: Append frames without full commit (soft commits)
5. **Graph Queries**: Entity-relationship traversal via logic_mesh
6. **Differential Compression**: Delta encoding for similar frames

### Research Directions

1. **Learned Indices**: ML-based index structures (adaptive to query patterns)
2. **Quantization Advances**: 4-bit quantization for 64x compression
3. **Hybrid Storage**: Hot data in memory, cold data on disk
4. **Distributed Memvid**: Shard across multiple files with consistent hashing

---

## Appendix: Code References

### Key Files

| Component | File | Lines | Description |
|-----------|------|-------|-------------|
| **Lifecycle** | `src/memvid/lifecycle.rs` | 1-1200 | create(), open(), recovery |
| **Mutation** | `src/memvid/mutation.rs` | 1-4000 | put_bytes(), commit() |
| **Search** | `src/memvid/search/mod.rs` | 1-300 | search() orchestration |
| **Tantivy** | `src/search/tantivy/engine.rs` | 1-400 | Full-text search engine |
| **Vector** | `src/vec.rs`, `src/vec_pq.rs` | 1-500 | HNSW + PQ compression |
| **Timeline** | `src/memvid/timeline.rs` | 1-150 | Timeline queries |
| **Header** | `src/io/header.rs` | 1-160 | Header codec |
| **WAL** | `src/io/wal.rs` | 1-300 | Write-ahead log |
| **Frame** | `src/types/frame.rs` | 1-300 | Frame definition |
| **TOC** | `src/types/manifest.rs` | 1-900 | Table of contents |
| **Footer** | `src/footer.rs` | 1-150 | Commit footer + recovery |

---

*For layman explanation, see `layman.md`*
*For critical analysis, see `critical-analysis.md`*
