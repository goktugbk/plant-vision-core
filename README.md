# Plant Vision

Plant species identification and disease detection, built to run on the device.

**This is a documentation repository.** The source code is closed. What follows is the
architecture, the decisions behind it, what is working today and what is being built next.

---

## The problem

Species identification is usually built as a classifier: fix a label set, train, ship. That works
until the catalogue grows. Every new species then means retraining, revalidating and
redeploying — and the cost never stops compounding, because the catalogue never stops growing.

A second problem sits underneath it. Biodiversity data is messy. The same plant appears under
several accepted names, synonyms drift between sources, and a careless taxonomy merge silently
relabels thousands of images. Nothing crashes. The model just quietly learns the wrong thing.

Plant Vision is built around both problems rather than around a single model.

## Architecture

```mermaid
flowchart TD
    A[photo] --> B[plant gate]
    B --> C[image encoder]
    C --> D[embedding]
    D --> E[ANN search over species index]
    E --> F[neighbour taxonomy records]
    F --> G{confidence per rank}
    G -->|above threshold| H[species / genus / family]
    G -->|below threshold| I[unknown]

    B -.-> J[diagnose: disease classifier]
    J --> K[calibrated disease label]
```

Two services, one shared core:

| Module | Job | Architecture | How it grows |
|---|---|---|---|
| `identify` | Species recognition | Embedding + similarity search | Insert rows into the index — no training |
| `diagnose` | Disease detection | Classifier + calibration | Periodic retraining |
| `core` | Image validation, encoder, shared primitives | Shared | — |

`identify` and `diagnose` never import each other. Both depend only on `core`. That constraint is
what allows one of them to run on a server while the other runs on the phone.

## Decisions worth explaining

**Retrieval instead of classification.** Identification is treated as a search problem. The encoder
stays frozen; the index grows. Adding a species is a database insert, not a training run. The
trade-off is real and I took it deliberately: accuracy now depends on index coverage and prototype
quality rather than on decision boundaries, so the hard work moves into curation and calibration.

**Abstention is a first-class answer.** Thresholds are set per taxonomic rank — species, genus,
family. Below them, the system answers `unknown`. A wrong species name presented with confidence
is worse than no answer, especially when a user is deciding whether a plant is safe.

**Plant category is metadata, not control flow.** Tree, flower and fruit are UI filters. They do
not branch the pipeline, and there is no category → family → genus → species classifier chain.
One encoder, one retrieval path, one place where things can go wrong.

**Taxonomy changes are transactions, not scripts.** Every merge is planned first, sealed with
SHA-256, then re-verified immediately before execution: manifest hashes, operation plan hashes,
review and override hashes, split inventories, source and target paths, overwrite risk. A real
change needs an explicit confirmation token on top of that. If anything fails mid-run, completed
operations are rolled back in reverse order, and each run leaves a recovery inventory and an
append-only journal. This exists because the failure mode it prevents is invisible.

## Where it is today

- Retrieval pipeline running end to end: plant gate → encoder → embedding → ANN search →
  taxonomy resolution, with per-rank thresholds and abstention
- **Recall@1 69.2%, Recall@5 94.1%** on the Pl@ntNet-300K validation set
- BioCLIP-2 encoder, 768-dimensional embeddings, 5 prototypes per species, top-10 neighbours
- Species index backed by SQLite with vector search, so the catalogue grows without retraining
- Ingestion from GBIF-backed providers, with strict synonym handling and per-source gating
- Provenance layer complete: sealed manifests, pre-flight verification, rollback, journalling
- Disease module scaffolded on a MobileNetV4 backbone, 38 classes, calibration in progress
- 96 modules, 970 tests across 88 test files, ruff and pytest in the loop
- Licence tracking per model release, because not every weight and image allows commercial use

## What is next

- **On-device deployment.** Distilling the retrieval encoder into a student model small enough to
  run on a phone without giving up abstention quality. Screening candidates against a latency and
  size budget rather than accuracy alone.
- **Field evaluation set.** A held-out set of real user-style photos — bad light, partial leaves,
  hands in frame — rather than clean herbarium images. Clean benchmarks flatter models that fail
  the moment someone actually points a camera at a plant.
- **Calibration for the disease module.** Turning raw classifier scores into probabilities that
  can carry a threshold, so `diagnose` can abstain the way `identify` already does.
- **Catalogue expansion**, starting from everyday species rather than long-tail botany.
- **Release pipeline**, so a model version, its index and its licence state ship as one signed unit.

## Data and licensing

Model weights and biodiversity images carry different licences, and the differences matter.
Many occurrence images reachable through GBIF-backed providers are `CC BY-NC`, which rules out
commercial use. Licence state is tracked per model release and per source, and it is treated as
a release blocker rather than a footnote.

No dataset, catalogue or trained weight is published in this repository.

## Status

Under active development, solo. Started August 2026.

**Göktuğ Berke Karataş** — [github.com/goktugbk](https://github.com/goktugbk) ·
[LinkedIn](https://www.linkedin.com/in/goktug-berke-karatas/)

If you want to see the system working, ask me for a walkthrough.

---

© 2026 Göktuğ Berke Karataş. All rights reserved. This document is published for reference;
no licence to the described system or its implementation is granted.
