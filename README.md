# BRFN Advanced AI

> **AI subsystem for the Bristol Regional Food Network Digital Marketplace**

This repository contains the Advanced AI work for the Bristol Regional Food Network (BRFN) case study. The project focuses on the **AI component only**, developed as a service-oriented subsystem that can be demonstrated as part of the wider DESD marketplace application.

The case study requires AI support for intelligent ordering, computer-vision-based produce assessment, external model development with later integration, and explainability. The Advanced AI repository is required to be separate from DESD, while the finished AI work is demonstrated integrated with DESD on demo day.

---

## Table of Contents

- [Repository Scope](#repository-scope)
- [Project Context](#project-context)
- [Workflow Overview](#workflow-overview)
- [AI Components](#ai-components)
  - [Intelligent Ordering and Recommendations](#intelligent-ordering-and-recommendations)
  - [Computer Vision Quality Assessment](#computer-vision-quality-assessment)
  - [Explainable AI (XAI)](#explainable-ai-xai)
- [Technical Focus](#technical-focus)
- [Methodology Highlights](#methodology-highlights)
- [Important Technical Note](#important-technical-note)
- [Integration with DESD](#integration-with-desd)
- [Repository Structure](#repository-structure)
- [Evaluation and Evidence](#evaluation-and-evidence)
- [Use of Generative AI](#use-of-generative-ai)
- [Final Note](#final-note)

---

## Repository Scope

The work in this repository is organised around the case study tasks:

- **Task 1** — intelligent ordering, customer recommendations, and quick re-order support
- **Tasks 2–4** — computer vision quality assessment, external model development and system integration, and explainable AI (XAI)

This matches the module expectation that groups should design, implement, evaluate, and demonstrate an AI-based solution to a realistic problem, with strong attention to methodology, hybrid design, evaluation, and communication.

---

## Project Context

The BRFN marketplace aims to connect local producers with customers, schools, restaurants, and community groups within a **20-mile radius of Bristol**. The platform is intended to:

- Simplify ordering
- Improve efficiency
- Support sustainable local food systems
- Reduce manual workload for producers

The AI contribution in this project is designed to support those goals by improving ordering support, product-quality assessment, inventory decisions, and transparency of AI-generated outputs.

---

## Workflow Overview

The end-to-end development and integration flow for the AI subsystem:

```mermaid
flowchart LR
    A["Scope & Design"] --> B["Prepare Dataset"]
    B --> C["Train MobileNetV2"]
    C --> D["Evaluate Model"]
    D --> E["Export Model & Artifacts"]
    E --> F["Integrate into Django AI Service"]
    F --> G["Add Recommendation + Grading Logic"]
    G --> H["Add Explainability"]
    H --> I["Integrate with Frontend Dashboards"]
    I --> J["Test Producer / Customer / Admin Flows"]
    J --> K["AI System Ready for Demo"]
    style A fill:#1f2937,color:#fff
    style K fill:#065f46,color:#fff
```

Each stage corresponds to a deliverable in this repository: the dataset preparation and training steps live in `notebooks/`, the exported model and evaluation evidence live in `artifacts/`, and the service integration, grading logic, and explainability live in `tasks2-4/` and `integration/`.

---

## AI Components

### Intelligent Ordering and Recommendations

The repository includes the AI components for customer-facing recommendation and ordering support. These components are intended to support:

- Personalised recommendations
- Quick reorder behaviour
- Quality-aware product ranking

The case study explicitly expects the system to analyse purchase history, predict frequently ordered items, and provide convenient quick re-order options.

### Computer Vision Quality Assessment

The computer-vision component focuses on **image-based freshness and spoilage classification** for fruits and vegetables. The trained model is a **MobileNetV2-based binary classifier** that predicts `Healthy` or `Rotten` from product images.

This model was trained externally and then packaged for backend integration, following the requirement that AI engineers should be able to train the model outside the system and upload/integrate it later.

### Explainable AI (XAI)

Explainability is a mandatory part of the module and is included in this repository as part of the AI service design. The goal is to support transparency around how predictions, grades, and recommendation-related decisions are produced, especially for administrator-level oversight and trust.

The FAQ explicitly states that XAI is mandatory and should support:

- How decisions are made
- How grades are derived
- How recommendations are generated
- How transparency and trust are maintained

---

## Technical Focus

This repository emphasises the parts of the project that are most relevant to marking:

- Problem complexity and technical challenge
- Hybrid AI system design
- External model training and later integration
- Evaluation methodology and evidence
- Explainability, fairness, accountability, and trust
- Clear documentation and repository signposting

The module learning outcomes also emphasise:

1. Critically appraising suitable AI paradigms
2. Selecting and tuning appropriate state-of-the-art methods
3. Synthesising hybrid AI systems for complex problems
4. Evaluating systems and presenting findings appropriately

---

## Methodology Highlights

The computer-vision pipeline was developed with explicit attention to real-world dataset issues such as:

- Dataset restructuring
- Noise and unsupported files
- Class imbalance
- Stratified splitting
- Augmentation
- Rerun variation in stochastic ML training

This is aligned with the module's emphasis on handling scale, noise, missing data, and variation in realistic datasets. The Week 3 material explicitly highlights sampling issues, measurement/representation issues, data splitting, algorithmic variation, and the careful use of augmentation.

---

## Important Technical Note

> **Model scope clarification**
>
> The current trained image model is a **binary Healthy / Rotten** classifier. It is **not** a direct A/B/C model.
>
> Any A/B/C behaviour shown elsewhere in the system should therefore be understood as a **system-level mapping or business-rule layer** built on top of the binary model output, rather than as a direct learned output from the dataset.
>
> This distinction is important for both technical honesty and explainability.

---

## Integration with DESD

Although this repository is submitted separately for Advanced AI, the project is intended to be demonstrated as part of the DESD-integrated system. The FAQ is explicit that:

- The Advanced AI repository must be **separate**
- Model development is done **outside** DESD
- The resulting AI work is **shown integrated** with DESD during the demonstration

---

## Repository Structure

This repository is organised to make the assessed AI work easy to inspect:

```
brfn-advanced-ai/
├── task1/              # Intelligent ordering and recommendations
├── tasks2-4/           # Computer vision, integration, and XAI
├── notebooks/          # External model development (training, evaluation)
├── artifacts/          # Trained-model outputs, figures, evaluation files
├── integration/        # Shared shell showing how AI plugs into DESD
├── docs/               # Technical summaries and handoff notes
└── README.md
```

This structure is designed to support the marking criteria on repository quality, documentation, and ongoing maintainability. The assessment brief explicitly expects an online repository with source and test code, good structure, and clear signposting through documentation such as READMEs.

---

## Evaluation and Evidence

The repository includes:

- Trained model artifacts
- Metadata and evaluation files
- Confusion matrices
- Training curves
- Recommendation and integration code
- Supporting visualisations and screenshots

This evidence is included because the marking criteria reward not only implementation, but also well-justified methodology, evaluation of findings, risks to findings, and good use of graphs and figures.

---

## Use of Generative AI

This module explicitly expects students to make substantial use of generative AI and to **evaluate that use critically**. This repository therefore reflects both AI-generated support during development and the requirement to review, test, and justify those outputs rather than using them uncritically.

The assessment guidance makes clear that generative AI is **encouraged**, but must be **cited and evaluated** appropriately.

---

## Final Note

This repository is intended to present the AI model development and related integration work clearly and separately from the DESD codebase, while still supporting a realistic end-to-end demonstration of the AI subsystem inside the marketplace application.

The web interface itself is not the assessment focus; the assessed elements are the **AI design, implementation, evaluation, integration approach, and explainability**.

---

<sub>Developed as part of the UWE Bristol module **UFCFUR-15-3 — Advanced Artificial Intelligence**, 2025–26.</sub>
