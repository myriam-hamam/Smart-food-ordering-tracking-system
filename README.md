# SWE411 – Smart Food Ordering & Tracking System

Team project for **SWE411 Principles of Software Architecture** (MIU).

**Discussion: Wednesday 23/12/2026, 12:00–12:20, Room 319. Arrive by 11:50.** Details: `PRESENTATION/Discussion_Checklist.md`.
This repository holds everything needed for the report, the diagrams, the ADL listing and the discussion presentation.

## The project

An online platform that streamlines food ordering and delivery through real-time tracking and intelligent automation.

- **Customers:** browse dynamic restaurant menus, customise orders, place secure orders and pay, track preparation and delivery in real time on a map.
- **Restaurants and delivery personnel:** an integrated dashboard for automated order management, delivery route optimisation, inventory forecasting, and preparation/delivery coordination.
- **Goal:** reduce waiting times, improve operational efficiency, improve the customer experience and streamline communication between customers, restaurants and drivers.

## Team

| Member | Role | Main work |
|---|---|---|
| Myriam Hamam | Team Leader | Coordination, Fig. 2 (Event-Driven Architecture), catalog, decisions, final report and presentation |
| Zeyad Mohamed Samir | Member | Objective, FRs, NFRs, Fig. 1, ADL (Acme), Fig. 7 |
| Ahmed Emam Mohamed Gad | Member | Figs. 3–6 (UML views), references, formatting and review |

**Full task list, file locations and status: [TEAM_TASKS.md](TEAM_TASKS.md)**. It is the only task tracker.

## Folder structure

```
SWE411-Smart-Food/
├── README.md                     ← you are here
├── TEAM_TASKS.md                 ← who does what, where, and status
├── PROJECT/
│   ├── Requirements.md           ← FRs and NFRs (Zeyad)
│   ├── Architecture_Catalog.md   ← shared element names and IDs (Myriam)
│   └── Architecture_Decisions.md ← decisions and open questions (Myriam)
├── DIAGRAMS/
│   ├── Fig1_Fundamental_Architecture/   (Zeyad – ArchiMate)
│   ├── Fig2_Specialized_Architecture/   (Myriam – ArchiMate)
│   ├── Fig3_Logical_View/               (Ahmed – UML class)
│   ├── Fig4_Process_View/               (Ahmed – UML sequence)
│   ├── Fig5_Deployment_View/            (Ahmed – UML deployment)
│   ├── Fig6_Development_View/           (Ahmed – UML component)
│   └── Fig7_Scenario_View/              (Zeyad – UML use case)
├── ADL/
│   └── SmartFood.acme            ← Acme listing (Zeyad)
├── REPORT/
│   ├── Final_Report.docx         ← the final report in the official template format
│   └── Final_Report.pdf          ← the version to print
├── PRESENTATION/
│   ├── Slides/                   ← the PowerPoint deck + ArchiMate requirements view
│   └── Discussion_Checklist.md   ← discussion-day preparation
└── REFERENCES/
    └── References.md             ← sources (Ahmed)
```

## Where do I work?

| I need to… | Go to |
|---|---|
| See my tasks and update my status | `TEAM_TASKS.md` |
| Write requirements | `PROJECT/Requirements.md`, then copy the final version into the report |
| Name a component, event, actor… | `PROJECT/Architecture_Catalog.md` (always use these exact names) |
| Save a diagram | `DIAGRAMS/FigN_…/` (see the rules below) |
| Write the ADL | `ADL/SmartFood.acme` |
| Write my report section | `REPORT/Final_Report.docx`: replace the template instructions of your section (TEAM_TASKS.md says which) |
| Add a source | `REFERENCES/References.md` |
| Prepare for the discussion | `PRESENTATION/Discussion_Checklist.md` |

## Diagram rules

Each `DIAGRAMS/FigN_…` folder contains only two files:

1. **The editable source**, e.g. `Fig1_Fundamental_Architecture.archimate` (Archi) or `Fig3_Logical_View.drawio` / `.puml`
2. **The exported image used in the report**, e.g. `Fig1_Fundamental_Architecture.png`

- Do not keep old versions as extra files. Git keeps the history.
- The diagram description goes **directly in the report**, under the figure.
- Every element name must come from `Architecture_Catalog.md`.
- Figs. 1–2 use **ArchiMate**; Figs. 3–7 use **UML**.

## How we work (Git)

1. Before you start: `git pull`
2. Edit **only your own files** (see TEAM_TASKS.md).
3. When you finish a piece of work:
   ```
   git add .
   git commit -m "Fig 3 logical view – first draft"
   git push
   ```
4. Update your status in `TEAM_TASKS.md` in the same push.

**Important for `Final_Report.docx`:** Word files cannot be merged by Git. **Only one person edits the report at a time**, the member whose stage is active. Pull before you open it, and push as soon as you close it. If you need it outside your stage, ask in the group first.

## Template we follow

The official *SWE411 Software Architecture Project Report Template*: Title block, Abstract, Index Terms, I. Objective, II. Requirements (FRs + Table I NFRs), III. Architecture (Fig. 1, Fig. 2, ADL), IV. UML Views (Figs. 3–7), V. Documentation quality, References. TEAM_TASKS.md maps every item to an owner and a location.
