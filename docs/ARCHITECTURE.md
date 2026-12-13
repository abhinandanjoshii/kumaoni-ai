# Kumaoni AI: System Architecture

> An end-to-end neural machine translation platform for **Kumaoni**, a low-resource Central Pahari language with no prior digital corpus. It runs from scanned print archives to a self-improving production translator.

| | |
|---|---|
| **Task** | Hindi · Hinglish · English → Kumaoni, in Devanagari and Roman script |
| **Core** | Massively multilingual transformer, specialised with parameter-efficient fine-tuning |
| **Runtime** | Hybrid retrieval + neural decoding |
| **Learning** | Human-in-the-loop continual refinement with regression-gated releases |
| **Scale** | 10,000+ archival pages digitised → ~48k curated parallel pairs |

---

## 0 · System at a glance

```mermaid
flowchart LR
  subgraph L1["① Acquisition"]
    A1["Print archives"]
    A2["Open corpora"]
  end
  subgraph L2["② Document Intelligence"]
    B1["Vision preprocessing"] --> B2["Neural OCR"]
  end
  subgraph L3["③ Linguistic Extraction"]
    C1["Lexicon mining"]
    C2["Cross-dialect alignment"]
    C3["Monolingual mining"]
  end
  subgraph L4["④ Dataset Forge"]
    D1["Clean · dedupe"] --> D2["Leakage-safe split"] --> D3["Code-mix synthesis"] --> D4["Feedback fusion"]
  end
  subgraph L5["⑤ Neural Training"]
    E1["Multilingual transformer<br/>+ low-rank adapters"]
  end
  subgraph L6["⑥ Runtime"]
    F1["Hybrid retrieval<br/>+ neural decoder"]
  end
  A1 --> B1
  B2 --> C1 & C2 & C3
  A2 --> D1
  C1 & C2 --> D1
  D4 --> E1 --> F1
  F1 --> U(("Users"))
  U -- "ratings · corrections" --> D4
```

---

## 1 · Data acquisition

```mermaid
flowchart LR
  subgraph PRINT["Print archive"]
    P1["Bilingual dictionaries"]
    P2["Grammars"]
    P3["Linguistic surveys"]
    P4["Dialect studies"]
  end
  subgraph OPEN["Open digital corpora"]
    O1["Parallel text"]
    O2["Speech-aligned text"]
    O3["Lexical databases"]
  end
  PRINT --> DI["Document Intelligence"] --> LX["Linguistic Extraction"] --> FORGE["Dataset Forge"]
  OPEN --> QF{"Quality screening"} --> FORGE
```

Every record carries **licence provenance** from ingestion through to serving.

---

## 2 · Document intelligence

```mermaid
flowchart TD
  P["Scanned page"] --> Q{"Encoding analysis"}
  Q --> X["Adaptive image recovery"]
  X --> F["Illumination normalisation"]
  F --> R{"Orientation inference"}
  R --> C["Layout segmentation"]
  C --> S["Geometric correction"]
  S --> O1["Neural OCR · pass 1<br/>multi-script"]
  O1 --> D{"Script routing"}
  D --> O2["Neural OCR · pass 2<br/>script-specialised"]
  D --> K["Page text"]
  O2 --> V{"Consistency check"}
  V -- pass --> K
  V -- fail --> RB["Automatic rollback"] --> K
  K --> QA["Per-volume quality gate"]
```

Massively parallel and fault-tolerant, resumable down to a single page.

---

## 3 · Linguistic extraction

```mermaid
flowchart LR
  K["Digitised text"] --> LID["Language identification"]
  LID --> P1["Lexicon parsers"]
  LID --> P2["Interlinear aligner"]
  LID --> P3["Cross-dialect aligner<br/>OCR-noise tolerant"]
  LID --> P4["Monolingual miner"]
  P1 --> O1[("Lexicon · 25k+ entries")]
  P2 --> O2[("Parallel lines")]
  P3 --> O3[("Multi-dialect sentence grid")]
  P4 --> O4[("Native Kumaoni text")]
```

---

## 4 · Dataset Forge

```mermaid
flowchart TD
  IN1[("Archive-derived pairs")] --> N
  IN2[("Open corpora")] --> FL{"Quality screening"}
  FL -- reject --> X1["Discarded"]
  FL -- accept --> N
  N["Normalisation"] --> J{"Noise filters"}
  J -- fail --> X1
  J -- pass --> DD["Deduplication"]
  DD --> SP["Stratified held-out split"]
  SP --> EVAL[("Frozen evaluation sets")]
  SP --> LEAK{"Leakage scan"}
  LEAK -- overlap --> X1
  LEAK -- clean --> SYN["Code-mix synthesis"]
  SYN --> FB["Human-feedback fusion"]
  FB --> TR[("Training corpus · ~48k pairs")]
```

Fully deterministic and reproducible from source.

---

## 5 · Code-mix synthesis

Users type Hindi in Latin script, and no Hinglish ↔ Kumaoni data existed, so the platform generates it.

```mermaid
flowchart LR
  D["मुझे पानी चाहिए"] --> S["Phonological analysis"]
  S --> TL["Phonetic transliteration"]
  TL --> R["Colloquial spelling model"]
  R --> O1["mujhe paani chaahiye"]
  R --> O2["mujhe pani chahiye"]
```

---

## 6 · Model

```mermaid
flowchart LR
  X["Hindi · Hinglish · English"] --> TOK["Multilingual subword tokenizer"]
  TOK --> ENC
  subgraph ENC["Transformer encoder"]
    E1["Self-attention ⊕ adapters"] --> E2["Feed-forward ⊕ adapters"]
  end
  subgraph DEC["Transformer decoder"]
    D1["Masked self-attention ⊕ adapters"] --> D2["Cross-attention ⊕ adapters"] --> D3["Feed-forward ⊕ adapters"]
  end
  ENC --> D2
  TAG["Target-script control"] --> D1
  D3 --> Y["Kumaoni"]
```

```mermaid
flowchart LR
  x["x"] --> W["Pretrained weights<br/>frozen"]
  x --> A["Low-rank adapter<br/>trainable"]
  W --> SUM(("+"))
  A --> SUM
  SUM --> h["Specialised output"]
```

- A 200-language pretrained translation backbone, adapted to Kumaoni with low-rank adapters.
- Only a small fraction of the weights is trained, so retraining takes minutes, not days.
- For deployment the adapters are fused into the backbone, so inference pays no runtime overhead.

---

## 7 · Training

```mermaid
flowchart TD
  DS[("Training corpus")] --> B["Length-aware dynamic batching"]
  B --> FW["Forward pass"]
  FW --> L["Sequence loss"]
  L --> BW["Backward · adapters only"]
  BW --> OPT["Adaptive optimiser + schedule"]
  OPT --> CK{"Checkpoint?"}
  CK -- no --> B
  CK -- yes --> EV["Validation"]
  EV --> BEST{"Improved?"}
  BEST -- yes --> SAVE[("Promote adapter")]
  BEST -- no --> B
  SAVE --> B
  CK -. "state snapshot" .-> RS[("Fault-tolerant resume")]
```

GPU-accelerated, memory-optimised batching, with a full retrain in under half an hour.

---

## 8 · Evaluation

```mermaid
flowchart LR
  TS[("Frozen test suite<br/>4 translation directions")] --> SYS1["Retrieval baseline"]
  TS --> SYS2["Neural model"]
  PR[("Unseen-dialect probe")] --> SYS1
  PR --> SYS2
  SYS1 --> M["chrF scoring"]
  SYS2 --> M
  M --> REP["Release scorecard"]
```

| Direction | Baseline | **Kumaoni AI** |
|---|---|---|
| English → Kumaoni | 2.2 | **38.3** |
| Hindi → Kumaoni | 19.6 | **28.1** |
| Hinglish → Kumaoni | 6.7 | **25.0** |
| English → Roman Kumaoni | 18.6 | **25.0** |
| Unseen dialect (zero-shot) | 16.9 | **25.0** |

---

## 9 · Inference runtime

```mermaid
sequenceDiagram
  participant C as Client
  participant G as API gateway
  participant E as Engine
  participant R as Retrieval index
  participant N as Neural decoder
  C->>G: text + script preference
  G->>G: validation · abuse protection
  G->>E: translate
  E->>E: language & script detection
  E->>R: similarity search
  alt confident match
    R-->>E: verified Kumaoni
  else
    E->>N: beam-search decoding
    N-->>E: Kumaoni
  end
  E->>E: orthographic normalisation
  E->>E: dual-script rendering
  E-->>G: Devanagari + Roman
  G-->>C: response
```

---

## 10 · Serving

```mermaid
flowchart LR
  C["Web client"] -- HTTPS --> RP
  subgraph CLOUD["Cloud node"]
    RP["Edge proxy · TLS"] --> API["Async API server"]
    API --> AG["Abuse protection"]
    AG --> ENG["Translation engine"]
    ENG --> IDX[("Retrieval index")]
    ENG --> NM["Fused neural model"]
    API --> FS[("Feedback store")]
    SV["Supervisor · self-healing"] -.-> API
  end
```

**Privacy by design:** translations are not stored. Data is kept only when a user explicitly submits feedback.

---

## 11 · Continual learning loop

```mermaid
flowchart LR
  U["User"] -- "👍 / 👎 · correction · phrase + dialect" --> API["Feedback API"]
  API --> J[("Feedback events")]
  J --> I["Validation & filtering"]
  I --> W{"Signal type"}
  W -- "correction" --> P3["High-confidence pair"]
  W -- "👍" --> P1["Confirmed pair"]
  W -- "👎" --> NEG[("Hard negatives")]
  P3 --> CR["Signal fusion"]
  P1 --> CR
  CR --> INJ["Corpus update"]
  INJ --> TR["Retrain"]
  TR --> G{"Regression gate"}
  G -- pass --> DEP["Versioned release"]
  G -- fail --> EA["Error analysis"]
  NEG --> EA
  DEP --> U
```

```mermaid
stateDiagram-v2
  [*] --> Candidate: retrain
  Candidate --> Gated: evaluate
  Gated --> Live: no regression
  Gated --> Rejected: regression
  Live --> Archived: superseded
  Archived --> Live: rollback
```

Every release is scored on the same frozen yardstick before it goes live.

---

## 12 · Roadmap

```mermaid
flowchart LR
  V1["Now<br/>hybrid neural translator"] --> V2["Self-training on<br/>native Kumaoni text"]
  V2 --> V3["Larger backbone"]
  V3 --> V4["Quantised edge inference"]
  V4 --> V5["Dialect-aware generation"]
  V5 --> V6["Speech: ASR + TTS"]
```

---

<sub>Kumaoni AI is an independent, non-commercial project by Abhinandan Joshi. Source code is private; this repository documents the architecture.</sub>
