<img src="assets/bootcamp-header.svg" alt="Agile Methodologies Bootcamp — Zero to Hero" width="100%">

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Duration-24%20weeks-orange.svg" alt="24 weeks">
  <img src="https://img.shields.io/badge/Hours-192-orange.svg" alt="192 hours">
  <img src="https://img.shields.io/badge/Artifacts-Markdown-lightgrey.svg" alt="Markdown">
  <img src="https://img.shields.io/badge/Boards-GitHub%20Projects-2088FF.svg" alt="GitHub Projects">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome">
  <a href="README.md"><img src="https://img.shields.io/badge/🇪🇸-Español-blue" alt="Español"></a>
</p>

---

## 📋 Description

An intensive **24-week (~6-month)** bootcamp designed to take students from zero knowledge in agile project management to the level of **Junior Scrum Master**, **Junior Product Owner**, or **Junior Agile Coach**.

All bootcamp artifacts are **Markdown** files — User Stories, Sprint Backlogs, Definitions of Done, retrospectives, OKRs and more — built to be used and adapted directly in real teams. This repository is **open source (MIT)**: you can copy, adapt, and reuse the templates in your own projects.

### 🏛️ Unique Domain Policy (Anti-Plagiarism)

Each learner works on projects within an **exclusively assigned domain** (banking app, e-commerce, educational platform, etc.). This ensures original implementations and prevents copying between classmates.

### 🎯 Learning Objectives

By the end of the bootcamp, students will be able to:

- ✅ Apply the values and principles of the **Agile Manifesto** on real projects
- ✅ Facilitate all **Scrum** events: Planning, Daily, Review, Retrospective
- ✅ Write and prioritize **User Stories** with Gherkin acceptance criteria
- ✅ Build and refine an ordered and estimated **Product Backlog**
- ✅ Use agile metrics: **Velocity, Burndown Chart, CFD**
- ✅ Scale Scrum using frameworks like **SAFe, LeSS, or Nexus**
- ✅ Apply **Agile Coaching** and advanced facilitation techniques
- ✅ Prepare for certifications: **PSM I, PSPO I, or PMI-ACP**

### 🚀 Why Agile with GitHub Projects and Markdown?

The bootcamp uses tools that are already part of real teams' workflows:

| Tool | Role in the bootcamp |
|---|---|
| **GitHub Projects** | Simulation of real Scrum/Kanban boards |
| **Markdown** | Artifacts: User Stories, Sprint Goals, DoD, retros |
| **Git** | Version control of deliverables |
| **VS Code** | Main editor for all `.md` files |

---

<!-- uso-ia:inicio -->
## 🤖 AI Use and Academic Integrity

> [!IMPORTANT]
> **You may use AI, but you must disclose and cite it.** Every submission includes a `USO-IA.md` file,
> even if you did not use AI. Submissions without it are not graded. Concealing AI use is treated as
> plagiarism.

- 📜 [AI use policy](docs/uso-de-ia.md) (in Spanish): what to disclose, how to cite it and how it affects grading.
- 📝 [`USO-IA.md` template](docs/plantillas/USO-IA.md) (in Spanish): copy it into every submission.

This material was developed with the assistance of generative AI. The commit history records the participation of Claude (Anthropic). The bootcamp author is responsible for its content.
<!-- uso-ia:fin -->

---

## 🗓️ Bootcamp Structure

| Stage | Weeks | Hours | Content |
|---|---|---|---|
| **Stage 0 — Agile Foundations** | 1–8 | 64h | Agile Manifesto, Scrum, Kanban, roles, events, artifacts |
| **Stage 1 — Scrum Practitioner** | 9–16 | 64h | User Stories, backlog, estimation, metrics, retrospectives |
| **Stage 2 — Advanced Agile** | 17–24 | 64h | SAFe/LeSS/Nexus, OKRs, Agile Coaching, org. transformation |

---

## 📚 Weekly Content

Each week follows this standard structure:

```
bootcamp/week-XX/
├── README.md                  # Week description and objectives
├── rubrica-evaluacion.md      # Evaluation criteria (3 evidence types)
├── 0-assets/                  # SVG diagrams (flows, boards, maps)
├── 1-teoria/                  # Theory material in Markdown (~120 lines/file)
├── 2-practicas/               # Guided simulations with templates
│   └── practica-XX/
│       ├── README.md          # Step-by-step instructions
│       ├── starter/           # Template with sections to complete
│       └── solution/          # Commented reference solution
├── 3-proyecto/                # Weekly integrating project (assigned domain)
│   └── starter/
│       ├── contexto.md        # Adaptable generic scenario
│       └── entregables.md     # TODOs for the learner
├── 4-recursos/                # Free ebooks, videography, webography
└── 5-glosario/                # Key agile terms (A–Z)
```

### 🔑 Key Components

| Component | Description |
|---|---|
| **Theory** | Concise explanations (max 120 lines), examples and situational scenarios |
| **Practices** | Guided simulations with commented templates — the learner completes, not invents |
| **Project** | Artifact applied to the assigned domain (User Stories, Sprint, OKRs, etc.) |
| **Rubric** | 3 evidence types: Knowledge 30% · Performance 40% · Product 30% |

---

## 🛠️ Technology Stack

| Tool | Version | Use |
|---|---|---|
| **Git** | 2.30+ | Version control of deliverables |
| **VS Code** | — | Recommended editor for `.md` files |
| **GitHub Projects** | — | Kanban/Scrum boards and Sprint management |
| **Markdown** | — | Format for all bootcamp artifacts |

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/ergrato-dev/bc-agiles.git
cd bc-agiles

# 2. Navigate to the first week
cd bootcamp/week-01-del_cascada_al_agil
cat README.md

# 3. Complete the week's practice
cd 2-practicas/practica-01
# Open starter/plantilla.md in VS Code and begin
```

No additional software installation required. You only need Git, VS Code, and access to GitHub.

---

## 📊 Learning Methodology

The bootcamp uses these teaching strategies:

- **Project-Based Learning (PBL)**: weekly projects on real products
- **Unique Domains**: each learner uses their assigned product across all projects
- **Role Playing**: simulations of Scrum events (Planning, Daily, Review, Retro)
- **Case Studies**: analysis of teams that adopted (or failed to adopt) agile
- **Deliberate Practice**: exercises with incremental complexity week by week
- **Peer Review**: feedback between learners on artifacts

### Time distribution (8h/week)

| Activity | Hours |
|---|---|
| Theory | 2–2.5h |
| Guided practices | 3–3.5h |
| Integrating project | 2–2.5h |

### Evaluation

| Evidence type | Weight |
|---|---|
| 🧠 Knowledge (concepts, anti-patterns) | 30% |
| 💪 Performance (practical simulations) | 40% |
| 📦 Product (functional artifact) | 30% |

**Passing**: minimum 70% in each type · timely delivery · originality

---

## 📝 Open Source Templates

All artifacts in this bootcamp — User Stories, Sprint Goals, Definitions of Done, Burndown Charts, retrospective templates, OKRs, Journey Maps — are available under the **MIT License**.

You can copy, adapt, and use them in your own teams and commercial projects without restriction, keeping attribution.

**Available templates:**
- User Stories with Gherkin acceptance criteria
- Sprint Planning, Sprint Goal, and Sprint Backlog
- Definition of Done (DoD) and Definition of Ready (DoR)
- Retrospective templates (4Ls, Start/Stop/Continue, Fishbone)
- Backlog Refinement and Planning Poker
- OKRs and flow metrics (Burndown, CFD)

---

## 🤝 Contributing

Community contributions are welcome. Read the [Contributing Guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before you start.

1. **Fork** the repository
2. **Create a branch**: `git checkout -b feat/improve-week-05`
3. **Make your changes** and confirm with [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat(week-05): add T-Shirt Sizing estimation practice
   fix(week-03): correct acceptance criteria in US-003
   docs(glosario): expand Velocity definition
   ```
4. **Open a Pull Request** describing the change

### Areas where you can contribute

- Improve or add guided practices with new scenarios
- Create additional SVG diagrams for existing weeks
- Translate content or correct terms
- Report errors in artifacts or reference solutions

---

## 📞 Support

- 💬 **Questions and discussions**: [GitHub Discussions](https://github.com/ergrato-dev/bc-agiles/discussions)
- 🐛 **Report bugs**: [GitHub Issues](https://github.com/ergrato-dev/bc-agiles/issues)

---

## ⚠️ Disclaimer

This repository is intended **for educational purposes only**. The content, templates, and materials presented here are provided "as-is", without warranties of any kind, either express or implied.

- **Certification outcomes**: The preparation provided in this bootcamp does not guarantee passing any certification exam (PSM I, PSPO I, PMI-ACP, or others). Results depend on individual effort and the current requirements of each certifying body.
- **Professional application**: The use of these techniques, frameworks, and templates in real work environments is the sole responsibility of the practitioner. The authors assume no liability for decisions made based on this material.
- **Frameworks and trademarks**: Scrum™, SAFe®, LeSS™, Nexus™, PSM I®, PSPO I®, and other terms are registered trademarks of their respective organizations (Scrum.org, Scaled Agile Inc., etc.). This bootcamp is not affiliated with, sponsored by, or endorsed by any of these organizations.
- **Content accuracy**: While every effort is made to keep content updated and accurate, agile frameworks evolve. Always consult official sources (Scrum Guide, SAFe Framework, etc.) for current information.
- **Availability**: Access to this repository may be interrupted at any time without prior notice.

---

## 📄 License

Distributed under the **MIT License**. See the [LICENSE](LICENSE) file for more information.

This project is **open source** — templates, artifacts, and materials are free to use for teams and organizations. If you use these templates in your projects, a mention or star on the repo is very appreciated! ⭐

---

## 🏆 Acknowledgments

This bootcamp is grounded in the work of:

- **Ken Schwaber and Jeff Sutherland** — creators of Scrum and the [Scrum Guide](https://scrumguides.org/)
- **The 17 signatories of the Agile Manifesto** — [agilemanifesto.org](https://agilemanifesto.org/)
- **Mike Cohn** — User Stories and Planning Poker
- **Frederic Laloux** — Reinventing Organizations
- **John Kotter** — 8-step organizational change model
- **Henrik Kniberg** — agile metrics visualizations and the Spotify Model

---

## 📚 Additional Documentation

| Document | Description |
|---|---|
| [Curricular Plan](docs/plan-curricular.md) | Detailed distribution of 24 weeks and objectives per stage |
| [Week 01](bootcamp/week-01-del_cascada_al_agil/README.md) | Starting point: Agile Manifesto and frameworks overview |

---

<p align="center">
  Built with ❤️ for teams that want to work better · <a href="https://github.com/ergrato-dev">ergrato-dev</a>
</p>
