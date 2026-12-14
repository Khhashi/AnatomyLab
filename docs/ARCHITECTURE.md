# AnatomyLab – Architecture

This document describes the planned architecture. No components have been implemented.

**[README](../README.md)** | **[Project plan](PLAN.md)**

## System overview

```mermaid
flowchart LR
  S[Student] --> W[Next.js]
  W --> V[3D view]
  W --> A[Server API]
  X[Exam archives and scientific APIs] --> I[Import and rights check]
  I --> G[Expert approval]
  G --> K[Knowledge base]
  A --> K
  A --> M[AI model]
  A --> D[(PostgreSQL)]
  A -->|Validated actions| W
  W -->|Highlight / isolate / zoom| V
```

| Component | Responsibility |
|---|---|
| Next.js / TypeScript | Interface, navigation and learning flow |
| React Three Fiber / Three.js | GLB models, structure selection and scientific animations |
| Server API | Authorisation, source lookup, validation and AI requests |
| AI | Explain course material and suggest limited 3D actions |
| PostgreSQL / pgvector | Topics, source register, approved text excerpts, exam questions and progress |
| Import service (planned in Python) | PDF extraction, API import, versioning and duplicate checks |
| Administration | Rights check, expert approval and unpublishing |

The AI must not run arbitrary code. It returns structured actions such as highlight, isolate, focus and play_animation with approved structure IDs. The server and client validate the actions before they run.

## Data model and source-based AI

- `sources`: publisher, URL, licence, permission, date and version.
- `source_documents` and `source_chunks`: approved material with page or section numbers and a search index (pgvector).
- `exam_sets` and `questions`: institution, course, semester, origin, answer key, explanation, source and approval status.
- `anatomical_structures` and `question_structures`: stable structure IDs, Norwegian/Latin names and link to the GLB model.
- `attempts`: the student's answers and progress.

RAG: search approved sources with metadata and access filters, fetch relevant excerpts, generate an explanation with verifiable references and validate model actions. Unknown structure IDs or a missing source basis give no model action or claimed answer. Source text is treated as data, not as instructions to the AI. Retracted or outdated content is removed from the active index and must be approved again.

See [exam import](EXAM-TRAINING.md) and [data sources](DATA-SOURCES.md).

## Quality and testing

- Unit tests for action validation and quiz logic
- Integration tests for source lookup, authorisation and progress
- Tests for rights filters, PDF extraction errors, answer-key links, duplicates, retraction and AI answers without sources
- Browser tests for model selection, navigation and the AI flow
- Expert review of anatomical labels, sources and simulations
- Performance testing, keyboard access and alternative text view

The technology choices are preliminary.
