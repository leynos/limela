# Limela: the constellation atlas

**Status:** Proposed design for review (2026-12-27).

**Scope:** Historical email replay and interactive semantic exploration for a
v0.1.0-alpha1 demonstrator; a reusable visualization boundary for the eventual
Limela dashboard.

**Audience:** Limela and Chutoro developers, visualization engineers, and
reviewers.

**Governing documents:** [Pipeline design](limela-pipeline-design.md),
[roadmap](roadmap.md), and
[ADR 0001](adrs/adr-0001-eckg-v0-implementation-with-oxigraph-triple-store.md).
The accepted knowledge graph storage decision remains in force. This document
proposes a demonstrator, not a replacement for the production architecture.

## 1. Product thesis and scope

An inbox presents events in receipt order. Limela presents relationships in
semantic space, then lets the observer rewind that space through time.

The atlas replays an email corpus in chronological order, discovers
constellations with Chutoro's FISHDBC (Flexible, Incremental, Scalable,
Hierarchical Density-Based Clustering) implementation, and visualizes the
formation, persistence, and reorganization of topics. It must answer three
questions without requiring knowledge of clustering:

- What is the correspondence about at the selected date?
- Which topics attracted new correspondence, and how did their membership
  change?
- Which observed messages or model relationships support that interpretation?

The design combines the legibility of a scientific star atlas with the depth,
colour, and luminosity of a long-exposure astronomical photograph. It does
not depict actual astronomical phenomena. Every analytical mark has a defined
meaning. Attractive noise must not masquerade as evidence.

### 1.1. Deliverables

- A reproducible, offline Enron email replay with a synthetic smoke corpus.
- An independently testable snapshot exporter and consumer contract.
- A Three.js atlas with playback, seek, cumulative and active views, drill-down,
  selection, relationship inspection, and an accessible tabular equivalent.
- A measured comparison of incremental and fresh-batch clustering, including
  quality, latency, and resource use.
- A progression from provisional snapshot-local groups to persistent
  constellation lineage as Chutoro supplies the corresponding APIs.

### 1.2. Non-goals

- Production IMAP/JMAP ingestion, mailbox write-back, distributed gRPC
  orchestration, ColBERT re-ranking, Oxigraph, and Telephone inference do not
  block this demonstrator. The application consumes an offline projection of
  the pipeline, not an alternative production knowledge graph.
- The atlas does not reconstruct corporate intent, establish culpability, or
  prove that a topic caused an event.
- Real-time replacement of arbitrary emails, automatic topic naming with a
  large language model, and web-based processing of raw mail are out of scope.
- The first release does not require WebGPU, physically accurate scattering,
  volumetric simulation, or a separate VFX engine.

## 2. Semantic model and visual grammar

An email is the clustering unit, not an employee, mailbox, thread, or
attachment. Threads and people are relationship and inspection facets. A
constellation is the set of emails assigned to a selected density-based
cluster at a published snapshot. It is neither a social community nor a
claim about an organization's structure.

A snapshot is an immutable result at an event-time cutoff. A constellation
identity links memberships across snapshots; a numerical clustering label
identifies a group only within one snapshot unless the clusterer explicitly
provides stable identity.

| Mark                   | Meaning                                                         | Rendering                                                           |
| ---------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------- |
| Star core              | One deduplicated email eligible at the cutoff                   | Small, crisp point with a bounded screen-space footprint            |
| Star hue               | Stable constellation identity, or current group in preview mode | Persistent palette keyed by identity; neutral for unresolved labels |
| Star halo              | Recent activity or explicit selection                           | Smooth radial falloff; fixed-scale legend and selection ring        |
| Constellation envelope | Smoothed occupancy of assigned stars in projected space         | Low-opacity coloured gas, confined to measured density              |
| Diffuse cloud          | Smoothed occupancy of explicitly unassigned stars               | Neutral gas; distinct legend entry; never an inferred topic         |
| Filament               | An explicit reply link or high-similarity relation              | Solid for replies, dashed for model similarity; inspectable         |
| Annotation             | Cluster-level topic description, count, and activity            | Screen-aligned text, bounded by label collision policy              |
| Lineage connector      | Supported continuity, split, or merge across snapshots          | Separate lineage panel, optionally highlighted in the sky           |

_Table 1: Visual encodings._

Do not encode importance, culpability, confidence, rank, or sender seniority
in star size. Do not infer membership probabilities from cluster density or
projected position. If a future Chutoro API provides a stability-derived
score, display the named measure in the inspector with its limitations; do
not call it a calibrated probability of topic membership.

Selection overrides the activity floor, not the assignment. Labels, patterns,
and textual state complement colour. Hue collisions between unrelated
constellations are possible; labels and persistent identifiers disambiguate
them. A cluster's colour never changes merely because its ordinal label
changes.

Use a restrained near-black navy background (initial token `#080D18`),
warm-white point cores, and a colour-vision-tested categorical palette of
muted cyan, gold, lavender, coral, and green; expand or recycle hues with
textual identifiers rather than attempting hundreds of distinguishable
colours. Prefer sparse callouts, hairline filaments, and generous dark
space over a rainbow of equally saturated marks. Set text and controls in
the normal application UI typeface, with tabular numerals for times and
counts. Treat these colours as starting design tokens; test text and
non-text contrast separately from artistic gas.

The default scene contains no decorative stars. Decorative dust, if adopted,
must be non-interactive, switchable, and visually distinct from data. The
analytical mode disables decorative dust, glow, and gas while preserving
selection, all data marks allowed by the current level of detail, and the
legend.

## 3. Observation and interaction

The first screen identifies the corpus, selected timestamp, observation mode,
and whether the view uses provisional labels. Playback and the timeline remain
visible whilst the observer navigates the map.

```plaintext
 Limela / Enron replay                 Cumulative | Active     Search
 +---------------------------------------------------+----------------+
 |                                                   | Constellation  |
 |                  semantic sky                     | Topic          |
 |                       .     .                     | Count / change |
 |                .  .  : :  .                       | Exemplars      |
 |              .  .   label     .                   | Relationships  |
 |                       .              .            | Provenance     |
 |                                                   |                |
 +---------------------------------------------------+----------------+
 |  Pause  |  <  |  2001-08-06 UTC     |  >  |  Speed  |  Reset view   |
 |  [ volume chart with scrubber and lineage-event markers ]           |
 +--------------------------------------------------------------------+
```

_Figure 1: Desktop observation layout. The map is the dominant element; the
timeline controls time and the inspector explains the selected mark._

On narrow screens the inspector becomes a dismissible bottom sheet and
playback controls remain reachable. The atlas provides an orthographic 3D
camera with orbit, pan, and zoom; a fixed-orientation 2D view; focus on a
constellation; and a reset that restores a known view. The 2D view uses the
same coordinates projected onto the first two display axes. An orthographic
camera avoids perspective-dependent size exaggeration in the overview.

The timeline supports drag-to-seek, previous/next snapshot, play/pause,
bounded speed controls, and direct date entry. Selecting a date between
snapshots selects the latest published snapshot not later than that date.
The displayed cutoff is the selected snapshot's actual cutoff, not the
requested date. Playback follows event time, not the number of snapshots:
irregular intervals cannot make low-volume periods look shorter. Playback
pauses when the observer inspects evidence unless explicitly resumed.

Two observation modes share the same clustering:

- **Cumulative:** every observed message stays eligible. All stars have a
  readable minimum brightness; activity adds a halo.
- **Active:** recency attenuates cores and envelopes, with an adjustable
  trailing activity interval (default 30 days). A count and legend expose
  the interval and any hidden or attenuated points. Changing the interval
  recomputes counts from frame-eligible timestamps, not from a fixed
  exported statistic.

A true rolling-window clustering mode is distinct from Active. It changes
the set presented to the algorithm and requires Chutoro's deletion and
compaction work (section 10). It must have its own snapshot stream and label.

Selecting a cluster opens its count, recent volume, membership change,
automatically derived topic terms, representative emails, and lineage.
Selecting a star opens its permitted timestamp, pseudonymous message
identifier, constellation, and known links. Search filters the presentation;
it does not retrain or recluster. The inspector can show the original
embedding-space distance for a model edge, never a distance measured from
screen pixels.

An alluvial lineage view and a tabular cluster list complement the sky.
The table exposes the selected cutoff, count, activity, and lineage event
with sorting and search. Keyboard focus follows ordinary Document Object
Model (DOM) controls. Enter focuses the selected star or cluster, Escape
clears selection, and camera controls have explicit keyboard equivalents.
A visible focus indicator and text labels survive greyscale. Respect
`prefers-reduced-motion`: no automatic playback, pulsing, camera flights,
or animated transitions by default. Meet WCAG 2.2 AA for the application
shell and provide a fully usable non-WebGL table/timeline path.[^1]

## 4. Architecture and data preparation

The demonstrator has one batch producer and one read-only browser consumer.
It does not require running mail services.

```plaintext
 Enron MIME/PST export --> normalize, purify, deduplicate
                                  |
                                  v
                         frozen SBERT embeddings
                                  |
                 +----------------+----------------+
                 |                                 |
                 v                                 v
         Chutoro replay                     fixed projection
         append / refresh                   and sparse edges
                 |                                 |
                 +--------------+------------------+
                                v
                       snapshot pack exporter
                                |
                         manifest + chunks
                                |
                   worker decoder / replay store
                                |
              +-----------------+------------------+
              v                                    v
         Three.js scene                     DOM timeline, table,
         and pick targets                   inspector, lineage
```

_Figure 2: Offline producer and runtime consumer. Clustering and projection
consume the same immutable features but serve different purposes; the
renderer neither performs clustering nor determines analytical membership._

Use the existing proposed `dashboard/` boundary from the pipeline design
for a TypeScript, Vite, and React application. The Three.js scene lives in
an imperative renderer owned by one React component; React owns controls,
selection, and accessibility, not one component per star. Use a single
application-local replay/export command in Rust (proposed
`limela-atlas-export`), with a preparatory Python embedding job for the
demonstrator. Keep Python offline and outside the browser. Reuse the
pipeline's normalizer and purifier as they become available. Consult the
repository's existing types and approved dependencies before adding new
abstractions or packages.

### 4.1. Enron input and provenance

Use the May 2015 Carnegie Mellon University CALO corpus initially: it
contains approximately half a million messages drawn from about 150
mailboxes, excludes attachments, and incorporates redactions.[^2] For
Exchange Personal Storage Table (PST) ingest fidelity, evaluate the EDO
conversion of the CALO corpus or EDRM Enron v2 as a separate recipe.[^3]
A PST conversion must not silently change the corpus used for comparisons.

Download explicitly, verify a recorded checksum, and extract to local
scratch; never commit or bundle the original corpus. Parse headers,
normalize timestamps to UTC, strip quoted replies, signatures, repeated
legal boilerplate, and HTML markup, and retain a mapping to permitted
source records. Quarantine implausible/missing dates and malformed records
rather than invent a time. Keep original message dates and extraction
diagnostics locally. Document the difference between observed message
event time and receipt or ingestion time; the initial replay orders by
the former, with a deterministic tie-break on canonical email identifier.

Deduplicate across folders and mailboxes before clustering. Prefer the
pipeline's canonical EmailId and distinguish the same message observed in
multiple mailboxes from two messages with identical text but distinct
communication events. Verify collisions against normalized content and
sender/recipient/time metadata. Retain folder/custodian provenance in the
private preparation artefact only. Quoted material must not count as a new
occurrence of the quoted message. Measure purification failures on a
stratified sample rather than tuning to reproduce the desired historical
story.

Generate three manifests: synthetic (small ground-truth cases), Enron
10,000–50,000 messages (fixed deterministic chronological selection), and
full corpus (after deduplication and exclusions). Keep source version,
input digest, selection bounds, seed (where used), exclusions, date policy,
cleaning configuration and implementation revisions, and model revision in
the manifest. Record whether the selection uses a single custodian, multiple
custodians, or the whole available corpus.

### 4.2. Feature and replay contract

Start with a frozen Sentence-BERT (SBERT) checkpoint (candidate
[`sentence-transformers/all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2),
a 384-dimensional short-text encoder, subject to licence and corpus
evaluation), normalized dense vectors, and cosine distance. Its documented
256-word-piece truncation limit makes long-message handling significant.
Pin the exact model revision, tokenizer, maximum token policy, chunking and
pooling strategy, software versions, and seed. A long message must not
silently become only its first paragraph: define truncated input and compare
mean-pooled chunk embeddings on a fixture before selecting the recipe.
Cache vectors in partitioned Parquet with canonical id and timestamp, but
never send these vectors to the public browser.

Do not include timestamp in the initial clustering distance. Similar
correspondence months apart should remain semantically related. Evaluate
thread/sender features separately, as ablations, rather than mixing them
into the initial distance without evidence. Use cheap extractive topic
terms from only the messages eligible at the snapshot (for example,
within-cluster term frequency against the eligible background, after
privacy filtering). Display representative messages by a deterministic
sample of members or, once available, Chutoro medoids/exemplars. Do not
label a cluster using future messages.

As of 2026-12-27, Chutoro's public guide describes append and manual refresh,
immutable label publication, and a fixed-size source at session creation.
It excludes removal, mutation, stable label numbers, automatic refresh,
batch seeding, and a session memory guard.[^4] The complete precomputed
source is therefore suitable for replay: sort once, construct a session
against it, append only the contiguous prefix eligible at a cutoff, refresh
at UTC week boundaries and after the final partial week, and export the
published version. Group equal timestamps into the same frame; the cutoff
is inclusive at millisecond precision, and eligibility is eventMs <= cutoff.
Record the actual date and point count. No later prefix
may influence the clusterer or labels; test that property against a
truncated source. For a failed append or refresh, preserve the last
published frame, report the failure, and rebuild from the replay manifest
rather than publishing a partial frame.

Use the existing preview API, pinning the actual Chutoro version or reviewed
commit. Start with minimum cluster size 15 as a hypothesis, not a tuned
truth; record configuration and compare 5, 15, 30, and 60 on the same
prefixes before freezing the release recipe. Enforce a producer process
memory limit and fail with a diagnostic rather than let an unguarded session
exhaust the host. Save run-to-run results and
adjusted Rand index (ARI), normalized mutual information (NMI), noise
handling, append and refresh timings, and peak resident memory. A matching
batch result is a comparative reference, not proof of semantic ground
truth. Compare selected prefixes with fresh batch Chutoro runs and use
synthetic data with known memberships and transition events. The separately
licensed 2001 Topic Annotated Enron Email Data Set provides an optional
external evaluation set of 4,936 messages in 32 topics.[^5]

## 5. Time-consistent projection and lineage

FISHDBC operates in the original feature space. Three.js positions are a
lossy projection, not the classifier's input and not a metric oracle.
A constellation need not occupy one contiguous visible volume.

### 5.1. Coordinate frame

Default to a fixed, prefix-fitted principal component analysis (PCA)
transform as the earliest reliable baseline: fit on a declared initial
calibration prefix, publish the first frame at its end, then transform
each new embedding through that same matrix. Fix orientation, scaling,
and centre once per run. Record the calibration cutoff, transform digest,
coordinate-system identifier, 2D/3D basis, and out-of-range policy.
Do not renormalize the whole sky when later outliers arrive. Use camera
framing for navigation.

Evaluate a fixed three-dimensional Uniform Manifold Approximation and
Projection (UMAP) model fitted on a bounded calibration set, with an
out-of-sample transform for new messages.[^6] Compare local neighbour
preservation (trustworthiness and original/projected k-neighbour recall),
sampled distance rank, runtime, and mapping of novel topics against
PCA. A frozen manifold may place later, previously unseen topics poorly.
Expose this limitation and prefer the simpler transform if it preserves
relationships adequately. The projection is never chosen based solely on
the prettiness of the nebulae.

A retrospective whole-corpus fit is an optional separately named
"Retrospective map" mode that uses future observations for coordinates,
never for earlier membership. It must display that fact conspicuously.
Never present the result as an as-of-time analysis. When introducing a new
fit, use a new projection identifier; optionally compare aligned versions
using shared anchor points and orthogonal Procrustes alignment. Do not
silently replace the old coordinate frame or animate a refit as topic
motion.

With a fixed fit, each email retains exactly the same stored xyz coordinates
in every frame. New observations appear and existing stars can change hue or
activity, creating genuine structural change without arbitrary star drift.
Avoid a force-directed simulation or independent per-frame UMAP fit. A
constellation's centroid can move as membership changes; the observer must
be able to inspect that change. The derived centroid must not pull its
member stars away from their projected locations.

### 5.2. Stable identity and epistemic state

Preview integer labels cannot always distinguish noise and the selected
root: Chutoro documents both an all-noise group with integer zero and a
real single group, and the last numeric label can represent noise.[^4]
Do not infer noise from label value, cluster count, or spatial scatter.
For an undersized prefix, show the documented warm-up status. Otherwise
display unambiguously non-final groups as snapshot-local provisional
groups; the final (or sole) group is an explicitly unresolved label,
rendered neutrally. Do not style it as a nebula of outliers. Disable
asserted births, deaths, stable colour, and membership confidence in this
mode. Export the raw label separately for diagnostics.

Adopt Chutoro 12.1 typed noise/cluster labels before claiming classified
noise. Adopt 12.3 stable identities and 12.4 structural diffs before
claiming persistent lifecycle events.[^7] Do not duplicate the permanent
lineage implementation in the frontend or exporter. Survive, Split,
Merge, Birth, and Death use the backend's provenance; record version,
parent and child identities, overlap evidence, and the originating
snapshot. Birth describes an algorithmic group appearing, not the instant
people started discussing a topic. Death is loss of a clustering identity,
not inactivity. Dormancy is a distinct, derived activity state.

A reviewer can inspect prior and current memberships on the shared
population. For lineage validation report both Jaccard overlap and
directional retention/coverage: a cluster adding 100 new points whilst
retaining every old member may have low Jaccard. Do not discard its
potential continuity merely because the new corpus grew. Flag growth
sensitivity for Chutoro 12.3; do not silently override its algorithm.
A split/merge should retain lineage relations for all supported branches,
not just the one-to-one stable colour assignment.

## 6. Snapshot pack and browser data contract

The producer publishes an immutable, same-origin, versioned snapshot pack.
The runtime browser contract is independent of Chutoro's in-memory layout,
the original corpus, and the future gateway.

Use a small JSON manifest/index and Apache Arrow IPC record batches (Arrow
JavaScript provides typed column access).[^8] Parquet remains the preparation
format. Arrow enables columnar positions, assignment, and edges in the
browser without an object per point; benchmark parsing and transfer
against a small fixed-array binary format if it becomes a material
bottleneck. Do not add a second bespoke protocol pre-emptively.

| Table                                | Required fields and meaning                                                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Stars (append-only)                  | `row: UInt32`, `id: Utf8` (opaque), `eventMs: Int64`, `x/y/z: Float32`                                                            |
| Assignments (keyframe or changes)    | `row: UInt32`, `kind: UInt8` (cluster, noise, unresolved, warm-up), `groupIndex: UInt32?`, `rawLabel: UInt32?`, `score: Float32?` |
| Groups (complete per frame)          | `groupIndex: UInt32`, `stableId: Utf8?`, `count: UInt32`, `recentCount: UInt32`, `label: Utf8?`, `exemplarRows: List<UInt32>`     |
| Edges (bounded, per frame or append) | `from/to: UInt32`, `kind: UInt8` (reply, semantic), `distance: Float32?`                                                          |
| Lineage (per frame)                  | `kind: Utf8`, `parents/children: List<Utf8>`, `overlapCount: UInt32?`, `score: Float32?`                                          |

_Table 2: Logical Arrow tables. Nullable values use Arrow validity bitmaps,
not reserved cluster IDs or NaNs._

Each version has one descriptor for each table present in its frame
bundle; a manifest may use multiple Arrow IPC files (one per table).
A keyframe contains the full eligible prefix, assignments, groups, and
edges. A delta adds new star rows, replaces assignments for new or
changed rows, and includes complete small group, edge, and lineage tables.
Version 1 supports append-only point visibility; rolling deletion requires
a versioned extension or separate full keyframes rather than pretending
expired points never existed. Frame-local group indices are dense and
unique, stable IDs are opaque within a run, and only cluster assignments
reference a group index (including provisional groups of known non-noise
labels). The assignment kind codes are 0 = cluster, 1 = noise,
2 = unresolved, 3 = warm-up; edge kind codes are 0 = reply, 1 = semantic.
A score is absent without a declared upstream measure and semantics.
The exporter records that semantics in the manifest before using a score.
Every tenth frame starts a keyframe by default; measure seek and storage
cost before changing the interval. The manifest indexes the timestamp,
version, predecessor, row counts, artifact paths, byte lengths, and SHA-256
digests for each frame and table. Compression is an HTTP delivery detail;
hash and byte-length validation apply to decoded application bytes.
Persist preparation and run manifests separately; export only a
privacy-reviewed public projection.

The following abbreviated manifest illustrates the keyframe/delta protocol.
For readability, the frame-level path refers to a bundle index rather than
enumerating table descriptors. Hashes and sizes are illustrative, not
downloadable artefacts.

```json
{
  "schemaVersion": 1,
  "datasetId": "synthetic-small",
  "runId": "demo-run-01",
  "projection": {
    "id": "initial-pca-01",
    "method": "pca",
    "fitThrough": "2001-01-07T23:59:59Z",
    "mode": "prefix-fitted"
  },
  "labelSemantics": "typed",
  "frames": [
    {
      "version": 1,
      "cutoff": "2001-01-07T23:59:59Z",
      "visibleCount": 3,
      "kind": "keyframe",
      "baseVersion": null,
      "path": "frames/000001.json",
      "bytes": 1024,
      "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    },
    {
      "version": 2,
      "cutoff": "2001-01-14T23:59:59Z",
      "visibleCount": 5,
      "kind": "delta",
      "baseVersion": 1,
      "path": "frames/000002.json",
      "bytes": 512,
      "sha256": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
    }
  ]
}
```

The real bundle index provides paths and digests for its individual Arrow
tables. The browser worker validates versions, relative same-origin paths,
sizes, finite coordinates, enum values, sorted unique contiguous star
rows, valid group and edge references, timestamp cutoffs, no duplicate
assignment changes, and declared counts. Process Arrow Int64 times as
BigInt and convert to safe integer milliseconds only after range checking.
Constrain total bytes, rows, tables, and delta chain depth before committing
memory. A keyframe has no delta base; a delta must name the immediately
preceding version and belong to the same run and projection. Applying a
delta is atomic. An invalid bundle leaves the prior coherent frame visible
with a diagnostic; do not partially apply it.

The seek controller obtains the nearest preceding keyframe and applies
successive deltas to the target. A web worker owns the bounded decoded cache
and transfers ArrayBuffers for rendering to the main thread with a request
generation number. Coalesce seek requests, abort obsolete fetches, discard
stale worker replies, and publish a frame only when all required tables
agree on run/version. Keep the current frame and two adjacent decoded
frames initially; bound the cache by actual bytes (proposed 128 MiB).
Prefetch only the next frame during playback. If loading falls behind,
pause at the last coherent cutoff and signal loading; never skip an
analytical event silently. Store playback state, camera, observation mode,
and selection independently of the decoded frame.

A future authenticated gateway can supply the same manifest and frame
contract but must enforce tenant authorization. Static replay cannot enforce
as-of-time access control: a user with access to a pack can inspect future
files. The cutoff promise concerns the visualization and replay algorithm,
not a confidentiality boundary.

## 7. Renderer and particle system

### 7.1. Rendering stack

Use the pinned Three.js package, `WebGLRenderer` (WebGL 2), and matching
official addons. The WebGL shader baseline fits the visual requirements and
has an established point, custom attribute, and instancing API.
`ShaderMaterial` is specific to the WebGL renderer; WebGPU/Three.js Shading
Language (TSL) is a separate backend experiment, not an automatic port of
GLSL shaders.[^9]

Separate render layers with shared camera and selection state:

1. Near-black, matte background, no analytical points.
2. Nebula occupancy field and optional low-resolution bloom contribution.
3. Bounded relationship filaments, with filter and focus.
4. Instanced data stars, crisp selected outline, and hit-test targets.
5. DOM labels, controls, inspector, and legend. Render them outside bloom.

Only create objects per batch/tile, not per message. `BufferGeometry`,
typed attributes, and `Points` supply the initial star batch. Use
`InstancedBufferGeometry` with camera-facing quads if hardware point-size
limits or antialiasing impede crisp picking and a soft halo. Quad
instancing avoids platform-specific maximum point size, but expands
vertex and fragment work. Test both against the same fixture. Three.js
documents point buffers, custom particle attributes, and instanced
billboard examples.[^9]

### 7.2. Star shader

Store immutable xyz, row slot, and event timestamp relative to the run
epoch as attributes. Use day plus sub-day offsets for time precision;
do not send absolute Unix milliseconds as float32. Store current group
palette index, assignment state, activity parameters, and visibility as
small attributes or lookup textures updated on snapshot commits.
Recolour changed rows through bounded buffer updates; write only changed
ranges unless profiling shows a full contiguous upload is faster. Keep
palette texture entries stable by persistent ID when available. Use an
explicit unknown/noise state rather than a magic colour.

A camera-facing star uses a small anti-aliased core and broad falloff.
Proposed fragment function, with radius in normalized quad coordinates:

```glsl
// Illustrative GLSL expression; implementation compiles and profiles the full shader.
float core = 1.0 - smoothstep(0.10, 0.18, radius);
float halo = exp(-5.0 * radius * radius) * (1.0 - smoothstep(0.7, 1.0, radius));
float ageDays = max(0.0, cutoffDay - eventDay);
float activity = exp2(-ageDays / halfLifeDays);
float intensity = max(activityFloor, activity);
float emissive = core * intensity + halo * activity * haloGain;
```

Use a linear colour pipeline, premultiplied alpha for normal composition,
and limited additive emissive contribution. Clamp total intensity and
choose a fixed exposure across snapshots. A dense cluster must not become
an unreadable white disk. In cumulative mode the floor renders old
messages; in Active mode the floor may be zero outwith the chosen
interval. A selected star gains a contrasting ring in a separate pass,
not inflated analytical magnitude. Default half-life 7 days, positive and
bounded; the legend states how the halo relates to recency.

Do not move stars with velocity, attraction, curl noise, gravity, or
particle collision. The coordinate frame is data. The renderer may
crossfade colours and gas over approximately 250 ms (a presentation
transition, disabled for reduced motion) between two valid snapshots,
but the inspector and counts use one committed snapshot. During
crossfade, visibly identify the transition and resolve picking against
that committed snapshot. Playback and reverse seek must produce the
same analytical state at a given version.

### 7.3. Nebulae: an occupancy field, not an invented cluster

The nebula is a smoothed depiction of projected density. Construct sparse
per-tile voxel histograms for visible members (including explicitly
typed noise in a separate channel if supported). Use a fixed grid
origin, resolution, and smoothing bandwidth per projection and level
of detail. For a voxel centre p, a local Gaussian kernel field is
proportional to the sum over nearby stars of
`exp(-distance(p, star)^2 / (2 * bandwidth^2))` times the chosen
activity weight (unit weight in cumulative mode).
Compute histogram contributions in a worker or export sparse voxel counts;
convolve locally with a bounded, separable kernel (for example, three
standard deviations). Precompute base weights, or recompute the activity
field from eligible stars for a requested interval. Do not generate dense
fog by assigning a Gaussian cloud to each cluster centroid: this would fill
gaps and imply a single connected structure, obscuring multimodality.

Start with deterministic instanced soft billboards centred at non-empty
or smoothed voxel locations, at 2–3 fixed scales. Each splat consumes
a bounded count and supplies palette and opacity; choose a stable
priority/hash for subsampling when over budget. Sample texture-free
radial gradients or a locally generated noise texture. Procedural fBm
(fractal Brownian motion) may modulate fine opacity within occupied support
using a fixed scene seed and low amplitude; it must neither translate
support, bridge empty voxels, nor produce individual false stars.
Use a saturating fixed transfer function such as
`alpha = 1 - exp(-density * opacityScale)` with an opacity ceiling.
Compose in bounded low-resolution offscreen layers and keep star cores
crisp. For aggregate overview use count-labelled tiles or group
representatives, not unlabelled synthetic point multiplication.

Start with a 64-cubed logical grid per atlas level or sparse occupied tiles;
budget at most 100,000 splats across currently visible tiles, measure
overdraw, and reduce splat scale/count before dropping analytical data.
Render only selected or strongest visible envelopes when overlap becomes
unreadable. Expose a density scale and a toggle; compare with analytical
mode. Mark the density as *projected occupancy*, not underlying FISHDBC
density or probabilistic confidence. In the preview, draw only
unambiguous group envelopes; unresolved samples remain neutral points.

Optional high-quality volumetric mode: upload selected bounded tile
density as a `Data3DTexture`, render its bounding box with front-to-back
ray integration, and use Beer–Lambert transmittance
`T_next = T * exp(-sigma * step)`. Accumulate emission/opacity, stop on
opaque rays, and early-skip empty bricks. A half- or quarter-resolution
target, 32–64 bounded steps per ray, trilinear sampling, and temporal
stability testing form the initial spike. Use opaque geometry depth to
truncate rays and composite explicitly; overlapping transparent volumes
require deterministic ordering or a shared field. Compare the Three.js
volume examples and `VolumeShader` addon as starting points rather than
shipping their scientific rendering defaults unexamined.[^10] No
full-screen volume at native resolution or unbounded per-fragment loops.

Volumetrics add GPU fill cost and make depth relationships harder to read;
ship only if they fit the same frame budget and do not hide marks. The
billboard implementation is the baseline. It can suggest an intricate
nebula without a physically simulated gas.

### 7.4. Filaments and lifecycle effects

Emit directed replies only from verified reply/reference metadata
between eligible points. For semantic filaments, use an explicitly
defined symmetric high-similarity relation over original embeddings
(for example, mutual k-nearest neighbours with k <= 3 and a validated
distance threshold). Query a prefix-only index or restrict a verified
candidate procedure to that prefix to avoid lookahead from later
messages. Do not interpret HNSW navigation edges or minimum spanning tree
edges as actual communications. Such edges may form a separately labelled
diagnostic view when Chutoro Phase 13 exposes them.

Limit visible semantic filaments to 20,000 in the overview and a
deterministic top subset in focus; show omitted counts. Use batched
`LineSegments` initially, with custom dash attributes or instanced
screen-space ribbon strips for consistent width on implementations that
restrict line width. Use muted, low-opacity colours and different patterns
for reply versus semantic edges; direction appears only in focus.
Do not use bright all-pairs links or construct geometry on every frame.
The inspector explains the edge's source and exact relation.

When typed structural events arrive, optionally animate two envelopes
crossfading at a merge, ring emphasis at a birth, or an outline transition
at a split. Draw lineage ribbons between prior/current cluster
representatives only when backed by an event. A trail may follow derived
centroids through snapshots but must not imply that individual messages
move. There is no free-running particle simulation in a scientific
transition.

### 7.5. Off-the-shelf effects and dependency policy

| Candidate                                         | Useful capability                                                                | Recommendation                                                                                       |
| ------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Three.js core and official addons                 | Batched geometry, shaders, cameras, picking, post-processing                     | Adopt for analytical stars, density splats, filaments, and controls                                  |
| `EffectComposer`, `UnrealBloomPass`, `OutputPass` | Offscreen render chain and selective-looking glow                                | Spike at reduced resolution; bloom only emissive data layer, never labels or pick targets            |
| `three-nebula`                                    | Emitter/particle behaviours, JSON systems, sprite and mesh renderers             | Optional spike for non-analytical dust or event accent; not the constellation engine                 |
| `three.quarks`                                    | TypeScript batched billboard, trail, and particle VFX engine; WebGL/WebGPU paths | Strong optional candidate if event VFX become complex enough to justify an engine                    |
| Custom bounded GLSL                               | Exact row mapping, deterministic shading, occupancy, picking                     | Adopt for data stars and nebulae; keep shader surface small and testable                             |
| WebGPU/TSL                                        | Alternative node-material, storage-buffer, and compute path                      | Defer until a measured WebGL bottleneck or browser-support requirement justifies a separate renderer |

_Table 3: Buy-versus-build assessment, researched 2026-12-27. The two
particle libraries describe emitter-based effects, not authenticated
message identities or temporal clustering.[^11][^12]_

Use Three.js addons `OrbitControls` and the post-processing pipeline
where they meet the need. Implement selective bloom with a separate
emissive layer/render target or a verified selective bloom pattern before
compositing the unmodified core and DOM. Clamp bloom strength, radius,
and threshold in the quality profile, keep exposure stable, and do not let
a cluster's apparent size depend on exposure. The atlas must remain
recognizable with bloom disabled.[^13]

`three-nebula` and `three.quarks` both publish MIT licence metadata; check
licence text, transitive licensing, pinned package version, peer dependency
range, bundle cost, maintenance, and approved dependency policy before
adoption. Do not adopt both. If the only effect needed is a halo or bounded
crossfade, neither is justified. If a particle engine is adopted, its
adapter receives visual event descriptors, not domain data or write
access to the star buffers; reset its state on seek, use a deterministic
seed where supported, and disable it in analytical and reduced-motion
modes. An engine that cannot seek or reconstruct effects deterministically
may supply optional decoration only.

No third-party astronomical image, skybox, texture, external shader CDN,
or remote VFX asset is required. Generate radial textures locally or
compute them procedurally. Attribute any licensed upstream shader or
texture that is later adopted as required by its licence.

## 8. Picking, levels of detail, and resource budgets

The application owns a dense slot-to-message mapping, not a mesh per
message. Start with Three.js raycasting on a bounded sample or selected
tile for hover; do not invoke an O(n) scan of the full corpus every pointer
event. For reliable click selection implement a dedicated GPU picking
pass to an RGBA8 offscreen target. Encode slot+1 (zero means no hit) in
integer-stable RGB channels; disable tone mapping, colour conversion,
blending, bloom, antialiasing, and transparent gas for the pick pass.
Use matching star cores, visibility, camera, viewport, and depth rules.
Cap a 24-bit ID space at 16,777,214 slots, reserve zero and all-ones, and
validate the mapping. Render the pick pass only on demand; handle pixel
ratio and inverted framebuffer Y correctly and throttle hover. Profile synchronous
readback stalls; use worker-side spatial picking or an asynchronous
readback path only where supported and measured. Reject results from
obsolete frame generations. A cluster aggregate uses a separate typed
pick namespace/lookup, never a fabricated message ID.

Frustum cull spatial tiles; choose visible level of detail (LOD) by
projected footprint and actual tile counts. At overview scale, aggregate
or deterministically sample crowded cells and show represented/total
counts. Zoom/focus restores individual rows, with stable hash selection
so points do not flicker when the camera moves. LOD must not modify
published membership or timeline counts. A selected message remains
resolvable or reports why it is out of the current frame. If selection
belongs to a dead group, offer its historical frame, not an arbitrary
replacement.

The following are initial acceptance budgets, not measured performance
claims. Establish the hardware/browser matrix in the first renderer
spike and record device, GPU, browser, resolution, device pixel ratio,
render quality, and frame statistics.

| Scenario                                                     | Proposed gate                                                                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Desktop reference: 50,000 stars, 1080p, analytical mode      | p95 frame <= 16.7 ms during navigation                                                                        |
| Desktop: 50,000 stars, default density and bounded filaments | p95 frame <= 33.3 ms; no persistent animation hitches                                                         |
| Desktop: 500,000 stars available, adaptive LOD               | p95 frame <= 33.3 ms at overview; accurate represented counts and inspectable points in focus                 |
| Integrated GPU / mobile reference                            | Adaptive low quality; p95 frame <= 33.3 ms on 10,000-star fixture or usable table fallback                    |
| Warm seek on 50,000-point fixture                            | p95 request-to-coherent-frame <= 250 ms, excluding network                                                    |
| Initial rendered overview                                    | First coherent frame <= 3 s on local/static fixture; report network separately                                |
| Memory                                                       | Decoded cache <= 128 MiB; atlas-owned GPU buffer/target estimate <= 128 MiB desktop and <= 64 MiB low quality |

_Table 4: Proposed measurable initial targets. Ratify the reference device
and workload before using the gates in regression CI._

A minimal position buffer for 500,000 rows consumes 6 MB (three float32
coordinates per row, decimal units). Four further 32-bit scalar attributes
would add 8 MB; the resulting 14 MB is not the whole GPU footprint.
Textures, pick targets, depth buffers, post-processing render targets,
instanced geometry, staging buffers, and JavaScript retention also count.
Measure them explicitly with allocation estimates and renderer counters;
do not infer GPU residency solely from JavaScript heap. A 1920 x 1080
RGBA16F target alone costs about 16.6 MB before depth and additional passes.
A DPR cap of 1.5 (1.0 low quality), reduced-resolution post-processing,
and a 100,000 visible-splat budget are first-pass controls.

Quality governor: detect capability once, start conservatively, and use
hysteresis across frame-time windows to drop volumetric mode, bloom
resolution, splat count, then optional filaments. Reduce individual
point rendering by truthful LOD only after reducing effects. Never
degrade labels, membership, dates, or inspector semantics. Allow manual
quality override. Pause rendering when the tab is hidden or scene
unchanged, dispose replaced geometries, textures, targets, and materials,
cancel workers/requests on unmount, and recover gracefully from WebGL
context loss by rebuilding the current coherent frame. If context creation
fails, the accessible table remains functional.

## 9. Privacy, provenance, and evaluation

Enron's public release does not make unrestricted republication of
message bodies or individual identities appropriate.[^2] Keep raw text,
addresses, message IDs, exact subject lines, attachment metadata,
embeddings, and reversible identifier maps outside publicly served
artefacts. Use run-scoped opaque identifiers, a private provenance map,
and approved scrubbed topic labels. Names, addresses, phone numbers,
sensitive subjects, and rare identifying phrases must not leak through
top terms, source links, tooltips, filter indexes, error logs, or demo
artefacts. Pseudonymized timestamps and link structures can still permit
re-identification; evaluate and approve the release of projected points,
dates, topics, and relationships, aggregate/coarsen when necessary,
and prefer the synthetic fixture for a public host until that review
passes. Local restricted runs may resolve original messages through an
authorized store. Public evidence shows opaque IDs and permitted
aggregate facts only. Do not claim that pseudonymization is anonymization.

Apply a restrictive Content Security Policy, same-origin data loading,
path/size checks as in section 6, no remote shader imports, no HTML
in labels, and no telemetry containing mail content or identifiers.
Reject unknown format versions. Use a static synthetic fixture and
provenance manifest for issue reproductions and screenshot tests.

Verification distinguishes rendering correctness from cluster quality:

- Unit and property tests for chronological prefix isolation, stable row
  mapping, snapshot keyframe/delta equivalence, invalid input rejection,
  selection persistence, late response cancellation, and deterministic
  sampling. Generate membership changes, seek in arbitrary order, and
  compare reconstruction with a full snapshot oracle.
- Synthetic labelled stream covering noise, near-duplicates, bridge
  messages, drift, abrupt split/merge, topic growth, and no-change
  refresh. Compare incremental partitions with batch partitions and
  annotated truth where available; report separate noise ambiguity.
  Measure churn after label matching rather than comparing ordinal IDs.
- Temporal projection tests: identical coordinates for all previously
  projected rows, no future leakage in prefix-fitted mode, neighbour
  preservation report, and explicit projection revision on refit.
- Browser automation (Playwright or repository-standard equivalent):
  seek back then forward, pause and resume, rapid scrub, focus a star,
  switch modes, inspect a filament, context loss, resize, no-WebGL,
  keyboard-only, 200% zoom, and reduced motion. Check screenshot
  baselines on pinned browser/GPU or software-rendering configuration
  alongside semantic assertions; never use screenshot similarity alone.
- Renderer performance runs on the documented matrix. Report p50/p95
  frame and seek times, draw calls, visible counts, transferred bytes,
  memory, and effect on/off comparisons; separate warm from cold cache,
  preprocessing from rendering, and browser from clusterer. Synthetic
  stress fixtures need no Enron download during normal CI.
- An analyst exercises an unseen time slice, identifies why a group
  appeared, distinguishes semantic proximity from reply linkage, and
  verifies counts against the snapshot. Test whether the metaphor
  makes the relationships legible; compare the analytical-only and
  cinematic views without telling observers the expected story.

## 10. Delivery sequence and cross-repository dependencies

Each milestone has a runnable increment. New functionality remains a
proposal until this design is ratified and roadmap/ExecPlan work identifies
specific acceptance commands.

| Increment                           | Scope and acceptance                                                                                                                              | Chutoro dependency                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| A. Atlas fixture                    | Synthetic replay pack, explicit schema, fixed projection, timeline, points, inspector, accessible table; prove round-trip and seek invariants     | None for renderer fixture                                          |
| B. Enron replay                     | Deterministic cleaned corpus, pinned SBERT, prefix-fitted projection, actual session append/refresh, provisional labels, metrics/batch comparison | Existing session work 11.1–11.2; track 11.3–11.5 and Phase 15      |
| C. Luminous atlas                   | Density splats, bounded semantic/reply filaments, picking, LOD, selective glow; pass performance and analytical mode tests                        | Existing preview; graph diagnostics 13.2 optional                  |
| D. Constellation evolution          | Typed noise, stable IDs, medoids/exemplars, event lineage panel, evidence-checked lifecycle effects                                               | 12.1.1–12.1.4, 12.3, 12.4; synthetic stream validation 15.2–15.3   |
| E. Focus and live-window experiment | Local cluster drill-down and distinct rolling-window clustering; audit rebuild/expiry equivalence                                                 | 13.1, 14.1–14.3 and checkpoint/restore 12.2 for longer replay runs |
| F. Quality upgrade                  | Compare optional billboard VFX library or selected-volume raymarch against built-in shader baseline; adopt only with demonstrated value           | No new Chutoro dependency                                          |

_Table 5: Proposed demonstrator increments and dependencies on the
[Chutoro roadmap](https://github.com/leynos/chutoro/blob/main/docs/roadmap.md).
Phases are not all prerequisites for the first meaningful replay._

Increments A–C support a local provisional alpha preview. Increment D
completes the core constellation-over-time claim with persistent identities
and structural events; do not present an earlier version as proving this.
Increment E is not required to demonstrate the cumulative and activity
views. The fixed-size source limitation of the current Chutoro session is
acceptable in offline replay, but must be revisited for production streaming.

Open decisions for ratification:

- Adopt this as the bounded alpha demonstrator instead of waiting for
  the production distributed dashboard. Its output contract must remain
  independently consumable by the future gateway.
- Ratify Arrow IPC as the snapshot wire representation after a small
  size/decode spike, and determine exact dependency versions.
- Select a calibration prefix, projection and embedding recipe using
  the evaluation in sections 4–5, not visual appeal.
- Establish the reference hardware, browser, and public-data release
  policy before claiming performance or publishing actual Enron artefacts.
- Ratify the analytical visual grammar and WebGL/bespoke shader baseline.
  Decide whether optional VFX engines or volumetric modes add enough
  value after the baseline exists. Record substantive accepted decisions
  as ADRs in accordance with the documentation style guide.

## References

[^1]: W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).
[^2]: William W. Cohen, [Enron Email Dataset, May 2015 edition](https://www.cs.cmu.edu/~enron/).
[^3]: EnronData.org, [EDO Enron Email PST Dataset](https://github.com/enrondata/enrondata/blob/master/docs/data/edo-enron-email-pst-dataset.md);
    University of Maryland, [EDRM Enron v2 deduplication mappings](https://trec-legal.umiacs.umd.edu/corpora/trec/legal10/).
[^4]: Chutoro, [users' guide: use incremental sessions](https://github.com/leynos/chutoro/blob/main/docs/users-guide.md#use-incremental-sessions)
    and [read noise labels](https://github.com/leynos/chutoro/blob/main/docs/users-guide.md#read-noise-labels).
    Matteo Dell'Amico, [FISHDBC](https://arxiv.org/abs/1910.07283), 2019.
[^5]: Berry, Browne, and Signer, [2001 Topic Annotated Enron Email Data Set](https://catalog.ldc.upenn.edu/LDC2007T22),
    Linguistic Data Consortium, 2007.
[^6]: UMAP documentation, [Transforming new data with UMAP](https://umap-learn.readthedocs.io/en/latest/transform.html);
    Google PAIR, [Understanding UMAP](https://pair-code.github.io/understanding-umap/).
[^7]: Chutoro, [roadmap: persistent snapshots and lineage](https://github.com/leynos/chutoro/blob/main/docs/roadmap.md#12-persistent-snapshots-and-lineage)
    and [ADR 0020: snapshot noise labels](https://github.com/leynos/chutoro/blob/main/docs/adrs/adr-0020-snapshot-noise-labels.md).
[^8]: Apache Arrow, [JavaScript implementation](https://arrow.apache.org/docs/js/).
[^9]: Three.js, [BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html),
    [ShaderMaterial](https://threejs.org/docs/pages/ShaderMaterial.html), and
    [examples](https://threejs.org/examples/).
[^10]: Three.js, [volume examples](https://threejs.org/examples/?q=volume) and
    [VolumeShader](https://threejs.org/docs/pages/module-VolumeShader.html).
[^11]: [Three Nebula repository and documentation](https://github.com/creativelifeform/three-nebula);
    [npm licence and package information](https://www.npmjs.com/package/three-nebula).
[^12]: [three.quarks repository](https://github.com/Alchemist0823/three.quarks)
    and [licence](https://github.com/Alchemist0823/three.quarks/blob/master/LICENSE).
[^13]: Three.js, [post-processing guide](https://threejs.org/manual/en/post-processing.html)
    and [UnrealBloomPass](https://threejs.org/docs/pages/UnrealBloomPass.html).
