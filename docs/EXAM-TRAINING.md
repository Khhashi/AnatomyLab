# AnatomyLab – Exam Training and Import

**[README](../README.md)** | **[Data sources](DATA-SOURCES.md)** | **[Architecture](ARCHITECTURE.md)**

## Goal

Students should be able to practise anatomy by identifying structures in 3D, answering questions and getting a scientific explanation with sources. Start with the heart and the circulatory system.

## Question types

| Type | Origin | Display |
|---|---|---|
| Past exam question | Official exam set with permission | University, course, semester and original source |
| Own practice question | Written by the project and checked by an expert | Marked as our own |
| AI-generated practice question | Approved source material and expert review | Marked as AI-generated; not a past exam |

Official questions and AI-generated questions must never be mixed without clear labelling. Grading guidelines may be outdated. Answer keys must be checked against current knowledge.

## Import flow (planned)

```mermaid
flowchart TD
  A[Source register] --> B{Reuse cleared?}
  B -->|No| C[Link to original only]
  B -->|Yes| D[PDF or allowed API]
  D --> E[Extraction and normalisation]
  E --> F[Link question and answer key]
  F --> G[Expert review]
  G --> H{Approved?}
  H -->|No| I[Correction or rejection]
  H -->|Yes| J[Publish to question bank]
  J --> K[Quiz and 3D view]
```

Use a PDF parser, and check tables, figures, numbering and answer keys by hand. Keep page references, semester and version. Images may have their own rights. Use a content hash for duplicates and idempotent import. Record the status: awaiting rights, draft, in expert review, approved or retracted.

## Student flow

1. Choose a topic and question type.
2. Answer a multiple-choice question or select a structure on the 3D model.
3. Show the answer and the scientific explanation after submitting.
4. Highlight the correct structure if the link to the model has been validated.
5. Save progress and suggest relevant review questions.

Example (our own): Which valve lies between the left atrium and the left ventricle? Answer: the mitral valve. Link the question to the validated 3D structure and show an approved scientific source.

## Before the first pilot

- [ ] Clarify rights with the universities
- [ ] Define learning goals and question format
- [ ] Import a small approved test set or use our own questions
- [ ] Check answer keys, source references and 3D links
- [ ] Test that drafts and retracted content are never shown to students
- [ ] Run a pilot with medical students and an expert

No exam files or course texts have been imported yet. This plan does not grant permission for commercial reuse.
