# AnatomyLab – Project Plan

**[README](../README.md)** | **[Architecture](ARCHITECTURE.md)** | **[Data sources](DATA-SOURCES.md)**

## 1. Goal

Make it easier for medical students to understand anatomy and physiology through interactive 3D models, expert-checked teaching and an AI lecturer. The first target group is Norwegian medical students.

## 2. First version (MVP)

Limit the scope to the heart and the circulatory system. Prioritise BodyParts3D, expert-approved sources and our own quiz questions; add past exams only once the rights are clear. Students can rotate the heart, select structures, follow the path of the blood, ask questions and identify structures in a quiz. The AI should be able to highlight selected structures and show sources.

## 3. Development plan

| Phase | Deliverable | Done when |
|---|---|---|
| 1. Foundation | User interviews, learning goals, licences | Scope and lawful data sources are clear |
| 2. Interface | Next.js, navigation, dark theme, 3D view, AI panel | The main flow can be tried online |
| 3. 3D anatomy | Heart model, rotation, zoom, layers and structure selection | Model and labels have been verified by an expert |
| 4. AI lecturer | Dialogue in Norwegian, RAG with approved sources and model control | The AI highlights the correct structures and handles uncertainty |
| 5. Disease simulation | Blood flow and an illustrated heart attack | Illustration and explanation are expert-approved |
| 6. Exam training | Import of approved exam sets, structure quiz and progress | Questions have a clear origin, answer key and expert approval |
| 7. Pilot | Accessibility, performance, security and student testing | Priority findings are fixed |
| 8. Further development | More organs, speech, study plan and radiology | New scope is prioritised based on the pilot |

## 4. Task list

- [ ] Interview medical students and teachers
- [ ] Clarify model and content licences
- [ ] Contact the University of Oslo and NTNU about reusing exam questions and grading guidelines
- [ ] Record sources, versions and rights before import
- [ ] Build an import flow for approved PDFs and API data
- [ ] Build an expert approval flow and link questions to anatomical IDs
- [ ] Define learning goals for the heart
- [ ] Build the basic structure and navigation
- [ ] Build the 3D view and structure picker
- [ ] Build the AI panel with source references and search in approved sources (RAG)
- [ ] Test that the AI declines to answer without enough source material
- [ ] Build checks for source updates and retraction of content
- [ ] Connect the AI to allowed 3D actions
- [ ] Build a blood flow animation
- [ ] Build an expert-checked disease illustration
- [ ] Build a structure quiz and learning progress
- [ ] Test medical correctness, security and accessibility
- [ ] Run a student pilot

## 5. Scope limits

No patient data, diagnosis, individual treatment or clinical use. MRI/CT and a full body atlas are postponed until after the MVP. The design concept is not a verified anatomical model.

## 6. Success criteria

Students should be able to complete a heart module, understand the path of the blood and identify key structures. Measure learning outcomes with before and after tests, usability and scientific correctness. Compare with existing learning materials before expanding.

## 7. Way of working

One issue per well-defined task, pull requests of about 150–200 lines of code in English and expert review of medical content. No dates have been set yet.
