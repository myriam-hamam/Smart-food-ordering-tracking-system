# Team Tasks

This is the **single source of truth** for ownership, locations, dependencies and progress.
Each member updates **only their own rows**. Myriam may update any row.

**Status values:** Not Started / In Progress / In Review / Completed

## Members

| # | Name | Student ID | Role | Workload share |
|---|---|---|---|---|
| 1 | Myriam Hamam | 2023/07863 | Team Leader: coordination, architecture oversight, integration, final review | 34% |
| 2 | Zeyad Mohamed Samir | 2023/02809 | Requirements, fundamental architecture, ADL, scenario view | 34% |
| 3 | Ahmed Emam Mohamed Gad | 2022/10493 | UML views, references, formatting | 32% |

Shares are estimates (Myriam 47, Zeyad 46, Ahmed 44 effort units). They include the presentation and discussion work and were recalculated after Zayd Ali Mohamed Mokhtar left the project. We review them after Stage 2, because Zeyad carries the heaviest stage.

## ⏰ Deadline: discussion on Wednesday 23/12/2026, 12:00–12:20, Room 319

**Status (22/12): all report sections, figures and the deck are complete.** Final report: `REPORT/Final_Report.pdf` · Deck: `PRESENTATION/Slides/SWE411_Smart_Food_Presentation.pptx`. Remaining: print the report and the evaluation paper; every member reads the whole report before the discussion. Ahmed: please also push the editable sources of Figs. 3–6 (only the PNGs are in the repo).

| By | Who | Deliver (pushed to GitHub) |
|---|---|---|
| **Thu 17/12** | Zeyad | Requirements.md (FRs + NFRs), Fig. 1, Fig. 7, SmartFood.acme, his report sections, ArchiMate Requirements Realization view (2.10) |
| **Sat 19/12** | Ahmed | Figs. 3–6 (source + PNG), IV.A–D text, verified references, formatting pass |
| **Sun 20/12** | Zeyad + Ahmed | Slide content for their parts (see `PRESENTATION/Discussion_Checklist.md`) |
| **Mon 21/12** | Myriam | Abstract, Section V, consistency check, final deck |
| **Tue 22/12** | All | Full timed rehearsal; Myriam prints the report + the evaluation paper |
| **Wed 23/12, 11:50** | All | In Room 319, semi-formal, with both printed documents |

Ahmed may **start his diagrams now** (in parallel with Zeyad): all names, events, classes, nodes and the main order flow are already in `Architecture_Catalog.md` v1.0. Only the `.docx` is edited one person at a time: Zeyad until his deadline, then Ahmed.

## How we work: stages

| Stage | Owner | What happens | Done when |
|---|---|---|---|
| 1 | Myriam | Architecture foundation: decisions, catalog, Fig. 2 + III.A.2 (moved here by D-08), repo setup | Decisions D-01–D-08 decided, catalog v1.0 frozen, team notified |
| 2 | Zeyad | Objective, requirements, Fig. 1, ADL, Fig. 7 | His rows are Completed and his report sections are written |
| 3 | Ahmed | Figs. 3–6, references, formatting pass | His rows are Completed and his report sections are written |
| 4 | Myriam | Abstract, Section V, final assembly, consistency review, presentation | Every row below is Completed |

**Handover:** at the end of your stage, set your rows to Completed, push, and post a short message in the group (what is done, what is still open, anything the next person must know). Myriam approves before the next stage starts.

**Allowed early work:** Zeyad may start the FRs before the decisions are final. Ahmed may collect references at any time. Fig. 2 is already done (D-08), so Fig. 1 should be its tier-level abstraction using the same component names. Nobody edits another member's files without asking.

## Task list

Locations: `R` = `REPORT/Final_Report.docx` (section named in brackets).

### Stage 1 – Myriam

| # | Deliverable | Location | Depends on | Status |
|---|---|---|---|---|
| 1.1 | Create GitHub repo, push this structure, add Zeyad and Ahmed as collaborators | GitHub | – | Completed |
| 1.2 | Decide D-01 to D-08 and the open questions | `PROJECT/Architecture_Decisions.md` | – | Completed |
| 1.3 | Fill and freeze the Architecture Catalog (v1.0) | `PROJECT/Architecture_Catalog.md` | 1.2 | Completed |
| 1.4 | Title block: names, IDs, submission date | R [Title block] | – | Completed |

### Stage 2 – Zeyad

| # | Deliverable | Location | Depends on | Status |
|---|---|---|---|---|
| 2.1 | I. Project Objective (1–2 sentences) | R [I] | 1.3 | Completed |
| 2.2 | II.A Functional Requirements (target 10, FR-1 style) | `PROJECT/Requirements.md` → R [II.A] | – | Completed |
| 2.3 | II.B At least 5 measurable NFRs with Quality Attributes (Table I) | `PROJECT/Requirements.md` → R [II.B] | 2.2 | Completed |
| 2.4 | III.A.1 Fundamental Architecture: text + **Fig. 1** (ArchiMate) | `DIAGRAMS/Fig1_Fundamental_Architecture/` (.puml + .png) + R [III.A.1] | 1.2 (D-01), 1.3, 2.2 | Completed |
| 2.5 | III.A.3.1 ADL description (Acme concepts, syntax, elements; Week 9) | R [III.A.3.1] | 1.2 (D-03) | Completed |
| 2.6 | III.A.3.2 Justification for ADL selection | R [III.A.3.2] | 2.5, 2.3 | Completed |
| 2.7 | III.A.3.3 System architecture in Acme (Listing 1) | `ADL/SmartFood.acme` + R [III.A.3.3] | 1.3, 2.5 | Completed |
| 2.8 | IV.E Scenario View: text + **Fig. 7** (UML use case; redrawn by Myriam to remove line crossings) | `DIAGRAMS/Fig7_Scenario_View/` (.svg + .png) + R [IV.E] | 2.2, 1.3 | Completed |
| 2.9 | Slide content: Project Overview + Requirements (Slide A still needs the problem statement) | `PRESENTATION/Slides/Zeyad_Slide_Content.md` | 2.2, 2.3, 2.4 | Completed (overview moved to Myriam's slides) |
| 2.10 | **ArchiMate Requirements Realization view** for the slides: each FR/NFR as a Requirement element, realised by the catalog components (the instructor wants ArchiMate figures that support the requirements) | `PRESENTATION/Slides/ArchiMate_Requirements_Realization.png` (+ .svg) | 2.2, 2.3 | Completed (by Myriam, for the deck) |

### Stage 3 – Ahmed

| # | Deliverable | Location | Depends on | Status |
|---|---|---|---|---|
| 3.1 | IV.A Logical View: text + **Fig. 3** (UML class diagram) | `DIAGRAMS/Fig3_Logical_View/` + R [IV.A] | 1.3 (start now) | Completed |
| 3.2 | IV.B Process View: text + **Figs. 4a, 4b** (UML sequence, critical use case) | `DIAGRAMS/Fig4_Process_View/` + R [IV.B] | 1.3: use the catalog's "Main order flow" (start now) | Completed |
| 3.3 | IV.D Development View: text + **Fig. 6** (UML component diagram) | `DIAGRAMS/Fig6_Development_View/` + R [IV.D] | 1.3 (start now) | Completed |
| 3.4 | IV.C Deployment View: text + **Fig. 5** (UML deployment) | `DIAGRAMS/Fig5_Deployment_View/` + R [IV.C] | 3.3 | Completed |
| 3.5 | References: collect, verify, IEEE format | `REFERENCES/References.md` → R [References] | – (can start any time) | Completed |
| 3.6 | Captions and IEEE formatting pass over all finished sections | R (whole file) | 3.1–3.4 | Completed |
| 3.7 | Slide content: Supporting Figures + figure notes | `PRESENTATION/Slides/` | 3.1–3.4, 2.4 | Completed (slides built by Myriam from Ahmed's figures) |

### Stage 4 – Myriam

| # | Deliverable | Location | Depends on | Status |
|---|---|---|---|---|
| 4.1 | III.A.2 Specialized pattern (Event-Driven Architecture) incl. comparison with the second pattern + **Fig. 2** (ArchiMate) | `DIAGRAMS/Fig2_Specialized_Architecture/` + R [III.A.2] | 1.2 (D-02) | Completed |
| 4.2 | Abstract (100–250 words) + Index Terms | R [Abstract] | 4.1, all views | Completed |
| 4.3 | IV intro + V. Documentation and Report Quality | R [IV], R [V] | 4.1 | Completed |
| 4.4 | Consistency review (checklist below) and final report assembly | `REPORT/Final_Report.docx` + `Final_Report.pdf` (print this) | 3.6, 4.1–4.3 | Completed |
| 4.5 | Assemble the PowerPoint deck + rehearsal | `PRESENTATION/Slides/SWE411_Smart_Food_Presentation.pptx` | 2.9, 3.7, 4.1 | Completed |
| 4.6 | Evaluation paper, printing, discussion logistics | `PRESENTATION/Discussion_Checklist.md` | 4.4, 4.5 | In Progress (print report + evaluation paper) |

## Template coverage (every required item has a home)

| Template item | Task |
|---|---|
| Title block, Abstract, Index Terms | 1.4, 4.2 |
| I. Project Objective | 2.1 |
| II.A 8–10 FRs | 2.2 |
| II.B ≥ 5 measurable NFRs + Quality Attributes (Table I) | 2.3 |
| III.A.1 Fundamental architecture + Fig. 1 | 2.4 |
| III.A.2 Specialized pattern + Fig. 2 (+ comparison of the two patterns, required by the Abstract) | 4.1 |
| III.A.3 ADL: description, justification, representation | 2.5, 2.6, 2.7 |
| IV.A–E five UML views, Figs. 3–7 | 3.1–3.4, 2.8 |
| V. Documentation and consistency | 4.3, 4.4 |
| References | 3.5 |
| Presentation and discussion | 2.9, 3.7, 4.5, 4.6 |

## Final consistency checklist (Myriam, task 4.4)

- [x] Every element in every figure and in the Acme listing uses a name from the catalog
- [x] Every FR is covered by at least one use case (Fig. 7) and one component
- [x] Components in Fig. 2, the Acme listing and Fig. 6 match
- [x] Fig. 4 messages use catalog events and interfaces; Fig. 5 deploys the Fig. 6 components
- [x] Every figure has a caption (Fig. N. …) and is referred to in the text
- [x] Abstract is 100–250 words and names both compared patterns, the selected one, and the views
- [x] Every reference is verified at its source, IEEE format
- [ ] Each member has read the whole report and can explain every figure
