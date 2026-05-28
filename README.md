# RGAA 4.1.2 Digital Accessibility Skills for AI Agents

[![skills.sh](https://skills.sh/b/Mikaleb/rgaa-skills)](https://skills.sh/Mikaleb/rgaa-skills)

A comprehensive, production-grade library of digital accessibility (RGAA 4.1.2) audit and review skills tailored for AI agents (like Antigravity). This repository encapsulates the rules, checks, code examples, and assistances necessary to perform robust digital accessibility audits directly within the developer's environment.

---

## 🌟 Overview

The **French RGAA (Référentiel Général d'Amélioration de l'Accessibilité) 4.1.2** defines 13 precise themes of compliance to ensure digital services are fully accessible to individuals with disabilities. 

This repository provides highly structured agent skills (formatted as `SKILL.md` packages with detailed references and code examples) that allow LLM agents to:
1. Conduct targeted or full-scale accessibility audits on codebases (HTML, CSS, JS, Vue, React, etc.).
2. Pinpoint specific compliance criteria failures using French government standards.
3. Recommend compliant drop-in code refactors and implementations.

---

## 📂 Repository Structure

The core library is organized under the `.agents/skills/` directory, containing the router skill and 13 individual theme-specific skills:

```
rgaa-skills/
│   └── skills/
│       ├── rgaa/                       # 🌍 Central Gateway & Router Skill
│       │   ├── SKILL.md                # Gateway entry instructions
│       │   └── REFERENCE.md            # Overview of RGAA framework & index
│       │
│       # Theme-Specific Auditing Skills (Themes 1 - 13)
│       ├── rgaa-images/                # 🖼️ Theme 1: Images (Criteria 1.1 - 1.6)
│       ├── rgaa-frames/                # 🔲 Theme 2: Frames (Criteria 2.1 - 2.2)
│       ├── rgaa-colors/                # 🎨 Theme 3: Colors & Contrast (Criteria 3.1 - 3.3)
│       ├── rgaa-multimedia/            # 🎥 Theme 4: Multimedia (Criteria 4.1 - 4.13)
│       ├── rgaa-tables/                # 📊 Theme 5: Tables (Criteria 5.1 - 5.8)
│       ├── rgaa-links/                 # 🔗 Theme 6: Links (Criteria 6.1 - 6.2)
│       ├── rgaa-scripts/               # ⚡ Theme 7: Scripts & ARIA Widgets (Criteria 7.1 - 7.5)
│       ├── rgaa-obligatory-elements/   # 🧱 Theme 8: Obligatory Elements (Criteria 8.1 - 8.10)
│       ├── rgaa-information-structure/ # 🏗️ Theme 9: Structuring Information (Criteria 9.1 - 9.4)
│       ├── rgaa-presentation/          # 💎 Theme 10: Presentation of Information (Criteria 10.1 - 10.14)
│       ├── rgaa-forms/                 # 📝 Theme 11: Forms & Input Controls (Criteria 11.1 - 11.13)
│       ├── rgaa-navigation/            # 🧭 Theme 12: Navigation & Wayfinding (Criteria 12.1 - 12.11)
│       └── rgaa-consultation/          # 🌐 Theme 13: General Consultation (Criteria 13.1 - 13.12)
```

Each specific theme folder is self-contained with:
*   `SKILL.md`: Main instructions, workflows, and checklist triggers for the AI agent.
*   `REFERENCE.md`: Deep dive into specific criteria, tests, and standard explanations.
*   `EXAMPLES.md` *(where applicable)*: Practical compliant vs. non-compliant code snippets (e.g. for Tables, Forms, Scripts) showing the developer how to implement the required fixes.

---

## 💾 Installation

You can install this skill collection into your local agent environment using the skills CLI:

```bash
npx skills add Mikaleb/rgaa-skills
```

---

## 🚀 How to Use

When working in an agentic coding session, you can prompt the agent to use these local skills to inspect your frontend files.

### Standard Workflow

```mermaid
graph TD
    A[Identify Target Files/Components] --> B[Load 'rgaa' Router Skill]
    B --> C[Select Relevant Theme-Specific Skills]
    C --> D[Run Diagnostic Checklist & Tests]
    D --> E[Deliver Compliance Report & Drop-in Refactors]
```

### Prompting Examples

*   **Complete Audit**:
    > "Perform a comprehensive RGAA accessibility audit on the main app shell in `App.vue` using the rgaa skill."
*   **Targeted Colors & Contrast Check**:
    > "Review the styling in `src/styles/theme.css` against the `rgaa-colors` guidelines to check for compliance on text contrast and color cues."
*   **Complex Components Verification**:
    > "Audit the custom dropdown selector in `src/components/Select.vue` using the `rgaa-scripts` and `rgaa-forms` skills to ensure all ARIA roles and keyboard interactions are robust."

---

## 🛠️ Developer Customization

To extend or update these skills as the RGAA framework or your project templates evolve:
1. **Adding Examples**: Update the respective `EXAMPLES.md` file within a theme directory to include your workspace's preferred UI patterns (e.g., standard Tailwind classes or Vue 3 / Nuxt 3 Composition API components).
2. **Improving References**: If there are specific edge cases or libraries (like Radix UI, Headless UI, or Vuetify) used in your projects, document their specific RGAA setup in the `REFERENCE.md` or `SKILL.md` of the corresponding theme.

---

## 📜 Compliance Standards

All checks and references in this repository are aligned strictly with the **Référentiel Général d'Amélioration de l'Accessibilité (RGAA) version 4.1.2**, conforming to **W3C WCAG 2.1** standards (Level A and AA compliance).
