# Architecture Decisions

**Owner:** Myriam Hamam · **Reviewer:** Zeyad Mohamed Samir

Only Myriam changes a status. A decision is used in the work only once it is **APPROVED**.
Status values: PROPOSED / APPROVED / CHANGED / REJECTED.

## Decisions

| ID | Decision | Proposal | Alternatives | Status | Justification (when approved) |
|---|---|---|---|---|---|
| D-01 | Fundamental pattern (Fig. 1) | Client-server multi-tier with a layered backend | Other top-level structures | PROPOSED | |
| D-02 | Specialized pattern (Fig. 2) | Event-Driven Architecture (publish-subscribe via a broker), compared against Microservices; modular monolith as baseline | Microservices; modular monolith | PROPOSED | |
| D-03 | ADL (Listing 1) | Acme (Week 9) | Wright, Darwin, Rapide, AADL, xADL | PROPOSED | |
| D-04 | How the event broker is represented | Acme connector; ArchiMate application component; mapping kept in the catalog | Component everywhere | PROPOSED | |
| D-05 | Meaning of "Final Selected Architecture from Part II" (Section IV) | The pattern-based architecture (Fig. 2) is the basis for all UML views | The fundamental architecture (Fig. 1) | PROPOSED | |
| D-06 | Number of UML views | All five (A–E, Figs. 3–7), although the template text says "three" | Only three | PROPOSED | |
| D-07 | ID style | FR-1 / NFR-1 for requirements; padded IDs (CMP-01) for other elements | Padded everywhere | PROPOSED | |
| D-08 | When Fig. 2 is produced | Stage 4, after Fig. 1 exists; Stage 3 diagrams use catalog names and are cross-checked against Fig. 2 at the end | Myriam draws Fig. 2 in Stage 1 | PROPOSED | |

### Pattern comparison notes (for III.A.2)

Compare the two candidate patterns on performance, scalability, maintainability, complexity and reliability. Fill this in after D-02. Use only verified claims.

## Scope assumptions (to confirm)

| ID | Assumption | Status |
|---|---|---|
| A1 | Multi-restaurant marketplace (not a single restaurant chain) | Open |
| A2 | Payments handled by a third-party payment gateway | Open |
| A3 | Routes calculated by a third-party map/routing service | Open |
| A4 | Customer and driver apps are web or mobile clients | Open |

## Open questions (ask the instructor or decide as a team)

| ID | Question | Current handling | Answer |
|---|---|---|---|
| Q1 | Section IV says "three views" but lists five | Do all five (D-06) | |
| Q2 | "Part II" in Section IV actually refers to the architecture in Part III | Use Fig. 2 (D-05) | |
| Q3 | Abstract mentions two compared patterns, but there is no comparison section | Put the comparison inside III.A.2 | |
| Q4 | The ADL has no figure number | Label it "Listing 1" | |
| Q5 | Page limit, report format, required tools | Ask the instructor | |
| Q6 | ArchiMate vs UML relationship is not stated | Show consistency through the catalog | |
| Q7 | Submission date | Myriam to confirm | |
| Q8 | Discussion date, time, place and time limit | Myriam to confirm | |
| Q9 | "Print the project template": blank template or completed report? | Assume the completed report | |
| Q10 | The evaluation paper form has not been received | Add the official form when received; do not recreate it | |
| Q11 | Presentation must use ArchiMate as the main tool, but Figs. 3–7 are UML | Present Figs. 1–2 as main figures, UML as supporting | |
| Q12 | Slide count and speaking roles for three members | Ask the instructor | |
