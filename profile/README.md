<div align="center">
  <picture>
    <!-- Dark mode: white background -->
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/muntasiractive/random/blob/725858cd3ede0fac8d5882aa49a063ac479ea2bd/kitab-logo.svg#gh-dark-mode-only" />
    <!-- Light mode: black background -->
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/muntasiractive/random/blob/725858cd3ede0fac8d5882aa49a063ac479ea2bd/kitab-logo.svg#gh-light-mode-only" />
    <img src="https://github.com/muntasiractive/random/blob/725858cd3ede0fac8d5882aa49a063ac479ea2bd/kitab-logo.svg" alt="Kitab Logo" />
  </picture>
</div>

<div align="center">

![Kitab Banner](https://img.shields.io/badge/Kitab-Free%20Knowledge%20for%20Everyone-4A90D9?style=for-the-badge&logo=bookstack&logoColor=white)

[![Built with Hugo](https://img.shields.io/badge/Built%20with-Hugo-FF4088?style=for-the-badge&logo=hugo&logoColor=white)](https://gohugo.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Open Source](https://img.shields.io/badge/Open-Source-orange?style=for-the-badge&logo=github&logoColor=white)](https://github.com/illm)
[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-blueviolet?style=for-the-badge&logo=git&logoColor=white)](CONTRIBUTING.md)

<br />

**A project by [Noor Education](https://edu.nuvic.org) · A branch of [Nuvic.org](https://www.nuvic.org) · Powered by the [Illm Initiative](https://www.illm.me)**

<br />

> *"Seek knowledge, for it is a light that guides you through every darkness."*

### 🌐 Visit the [Platform](https://kitab.illm.me)

</div>

---

## 🧭 Table of Contents

- [What is Kitab?](#-what-is-kitab)
- [Who's Behind This?](#-whos-behind-this)
- [Why Kitab?](#-why-kitab)
- [How It Works](#-how-it-works)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Contributing](#-contributing)
- [Project Structure](#-project-structure)
- [Roadmap](#-roadmap)
- [Community & Support](#-community--support)
- [License](#-license)

---

## 📖 What is Kitab?

**Kitab** (Arabic: كِتَاب — meaning *"Book"*) is a **free, open-source knowledge platform** designed to make education accessible to every human being, regardless of where they live, how much money they have, or what language they speak.

Think of Kitab as a **wiki — but better**. Unlike traditional wikis, Kitab focuses on:

- ✅ **Verified and trusted information**, curated by a responsible open-source community
- ✅ **Structured knowledge outlines** that are easy to navigate and learn from
- ✅ **A constantly growing knowledge base** contributed to by people around the world
- ✅ **A clean, distraction-free reading experience** built on modern web technology

Kitab lives at **[kitab.illm.me](https://kitab.illm.me)** and is available to anyone with an internet connection — completely free, forever.

---

## 🏛️ Who's Behind This?

Kitab is not just a project — it is a **mission**. Here's the family of initiatives that make it possible:

```mermaid
graph TD
    A["🌍 Nuvic.org\nParent Organization"] --> B["📘 Noor Education\nEducational Branch"]
    B --> C["💡 Illm Initiative\nOperational Driver"]
    C --> D["📚 Kitab\nkitab.illm.me"]

    style A fill:#1a1a2e,stroke:#4A90D9,color:#ffffff,rx:10
    style B fill:#16213e,stroke:#4A90D9,color:#ffffff,rx:10
    style C fill:#0f3460,stroke:#4A90D9,color:#ffffff,rx:10
    style D fill:#4A90D9,stroke:#ffffff,color:#ffffff,rx:10
```

| Organization | Role |
|---|---|
| 🌍 **[Nuvic.org](https://nuvic.org)** | The parent organization supporting free digital public goods |
| 📘 **Noor Education** | The educational branch of Nuvic, focused on learning and knowledge |
| 💡 **Illm Initiative** | The operational initiative running Kitab and driving its community |
| 📚 **Kitab** | The platform itself — the open knowledge base you can read, use, and contribute to |

> **Illm** (Arabic: عِلْم — meaning *"Knowledge"* or *"Science"*) drives the vision of a world where education is a universal right, not a privilege.

---

## ❓ Why Kitab?

The world has an education problem. Quality knowledge is locked behind:

- 💸 Expensive textbooks and paywalled articles
- 🏫 Inaccessible institutions and geographic barriers
- 🌐 Language limitations and digital divides
- 📉 Unverified, unreliable information flooding the internet

**Kitab is our answer.**

```mermaid
mindmap
  root((Kitab))
    Free Access
      No Paywalls
      No Login Required
      Zero Cost Forever
    Trusted Content
      Community Reviewed
      Maintainer Verified
      Structured Outlines
    Open Source
      Anyone Can Contribute
      Transparent Process
      MIT Licensed
    Inclusive
      Multilingual
      Mobile Friendly
      Accessible Design
```

We believe that:

> 🕯️ *Every person deserves access to verified, well-structured, and freely available knowledge.*

---

## ⚙️ How It Works

Kitab operates as a **community-driven knowledge base**. Here is the full lifecycle of a contribution — from someone writing an article to it being live on the platform:

```mermaid
flowchart TD
    A([👤 Community Contributor]) --> B[✍️ Write or Edit Content\nin Markdown]
    B --> C[📤 Submit Pull Request\non GitHub]
    C --> D{🔍 Maintainer Review}
    D -- ❌ Needs Changes --> E[💬 Feedback Given\nto Contributor]
    E --> B
    D -- ✅ Approved --> F[🔀 Merged into\nMain Branch]
    F --> G[⚡ Hugo Builds\nStatic Site]
    G --> H[🚀 Auto-deployed via\nGitHub Actions]
    H --> I([🌐 Live on kitab.illm.me])

    style A fill:#4A90D9,stroke:#ffffff,color:#fff
    style I fill:#27ae60,stroke:#ffffff,color:#fff
    style D fill:#e67e22,stroke:#ffffff,color:#fff
    style E fill:#c0392b,stroke:#ffffff,color:#fff
```

---

## 🏗️ Platform Architecture

Here is how all the moving parts of Kitab connect together under the hood:

```mermaid
graph LR
    subgraph Community["👥 Community Layer"]
        CON[Contributors]
        REV[Reviewers / Maintainers]
    end

    subgraph GitHub["🐙 GitHub"]
        REPO[Kitab Repository]
        PR[Pull Requests]
        CI[GitHub Actions CI/CD]
    end

    subgraph Build["⚙️ Build Layer"]
        HUGO[Hugo Static\nSite Generator]
        MD[Markdown Content]
        THEME[Hugo Theme]
    end

    subgraph Delivery["🌐 Delivery Layer"]
        NETLIFY[Netlify Hosting]
        CDN[Global CDN]
        SITE[kitab.illm.me]
    end

    CON -->|Write & Submit| PR
    REV -->|Review & Merge| REPO
    PR --> REPO
    REPO --> CI
    CI --> HUGO
    MD --> HUGO
    THEME --> HUGO
    HUGO --> NETLIFY
    NETLIFY --> CDN
    CDN --> SITE

    style Community fill:#1a1a2e,stroke:#4A90D9,color:#fff
    style GitHub fill:#24292e,stroke:#4A90D9,color:#fff
    style Build fill:#0f3460,stroke:#4A90D9,color:#fff
    style Delivery fill:#16213e,stroke:#27ae60,color:#fff
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 📝 **Knowledge Outlines** | Structured, topic-by-topic learning guides |
| 🔍 **Search** | Fast, full-text search across all topics |
| 🌙 **Dark Mode** | Comfortable reading in any environment |
| 🌍 **Multilingual Support** | Expanding to support multiple languages |
| ⚡ **Blazing Fast** | Static site delivery — no slowdowns |
| 🔒 **Trusted Content** | Community-reviewed and maintainer-verified |
| 📱 **Mobile Friendly** | Fully responsive design for all devices |
| 🔓 **No Login Required** | Zero barriers to access knowledge |
| 🤝 **Open Source** | Every line of code is open for the world to see and improve |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| [![Hugo](https://img.shields.io/badge/Hugo-FF4088?style=flat-square&logo=hugo&logoColor=white)](https://gohugo.io/) | Static site generator |
| [![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](https://www.markdownguide.org/) | Content authoring format |
| [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/) | Source control & collaboration |
| [![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions) | CI/CD & automated deployment |
| [![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)](https://netlify.com/) | Hosting & deployment |

```mermaid
graph LR
    A[📝 Markdown Files] -->|fed into| B[⚡ Hugo]
    B -->|generates| C[📄 Static HTML/CSS/JS]
    C -->|deployed by| D[🔄 GitHub Actions]
    D -->|hosted on| E[🌐 Netlify + CDN]
    E -->|served to| F[👤 Readers Worldwide]

    style A fill:#000000,stroke:#ffffff,color:#fff
    style B fill:#FF4088,stroke:#ffffff,color:#fff
    style C fill:#0f3460,stroke:#4A90D9,color:#fff
    style D fill:#2088FF,stroke:#ffffff,color:#fff
    style E fill:#00C7B7,stroke:#ffffff,color:#fff
    style F fill:#27ae60,stroke:#ffffff,color:#fff
```

> Hugo was chosen for its **speed**, **simplicity**, and **strong support for content-heavy websites**. It allows our community to focus on writing knowledge rather than managing infrastructure.

---

## 🚀 Getting Started

Want to run Kitab locally or start contributing? Here's how to get up and running in minutes.

### Prerequisites

Make sure you have the following installed:

- [Git](https://git-scm.com/)
- [Hugo (Extended)](https://gohugo.io/installation/) `v0.110+`


### View Locally

```
Open your browser and go to → http://localhost:1313
```

You now have a fully running local version of Kitab! 🎉

---

## 🤝 Contributing

We welcome **everyone** to contribute — whether you're a student, teacher, researcher, developer, or simply someone who loves learning and sharing knowledge.

### Ways You Can Contribute

| Type | Description |
|---|---|
| ✍️ **Write Content** | Add new knowledge articles or topic outlines |
| 🛠️ **Fix Errors** | Correct factual mistakes or outdated information |
| 🌍 **Translate** | Help make Kitab available in more languages |
| 🎨 **Design** | Improve the UI/UX of the platform |
| 🐛 **Report Bugs** | Found a technical issue? Let us know |
| 💡 **Suggest Topics** | Recommend new subjects to cover |

### Contribution Workflow

```mermaid
gitGraph
   commit id: "Initial Kitab Setup"
   commit id: "Add Base Content"
   branch feature/new-article
   checkout feature/new-article
   commit id: "Draft Article"
   commit id: "Add References"
   commit id: "Polish & Format"
   checkout main
   merge feature/new-article id: "✅ Reviewed & Merged"
   commit id: "Auto Deploy to kitab.illm.me"
```

## 📁 Project Structure

```mermaid
graph TD
    ROOT["📁 kitab/"] --> CONTENT["📝 content/\nAll Knowledge Articles"]
    ROOT --> THEMES["🎨 themes/\nHugo Theme"]
    ROOT --> STATIC["🖼️ static/\nImages, Fonts, Icons"]
    ROOT --> LAYOUTS["🧱 layouts/\nHugo Templates"]
    ROOT --> CONFIG["⚙️ config.toml\nSite Configuration"]
    ROOT --> CONTRIB["🤝 CONTRIBUTING.md"]
    ROOT --> COC["📜 CODE_OF_CONDUCT.md"]
    ROOT --> LICENSE["🔓 LICENSE"]

    CONTENT --> SCI["📐 sciences/"]
    CONTENT --> HIST["🏛️ history/"]
    CONTENT --> MATH["🔢 mathematics/"]
    CONTENT --> TECH["💻 technology/"]
    CONTENT --> MORE["📂 ...more topics"]

    style ROOT fill:#4A90D9,stroke:#fff,color:#fff
    style CONTENT fill:#0f3460,stroke:#4A90D9,color:#fff
    style THEMES fill:#16213e,stroke:#4A90D9,color:#fff
    style STATIC fill:#16213e,stroke:#4A90D9,color:#fff
    style LAYOUTS fill:#16213e,stroke:#4A90D9,color:#fff
```

---

## 🗺️ Roadmap

```mermaid
timeline
    title Kitab Development Roadmap

    section Phase 1 — Foundation
        Launch Platform          : kitab.illm.me goes live
        Open Source Setup        : GitHub org, contribution workflow
        Base Content             : Seed knowledge base with core topics

    section Phase 2 — Growth
        Multilingual Support     : Arabic, Urdu, French + more
        Advanced Search          : Full-text search across all topics
        Contributor Profiles     : Recognize and celebrate contributors

    section Phase 3 — Expansion
        PWA Support              : Offline access via mobile
        Learning Paths           : Curated topic journeys
        Community Forums         : Discussions and Q&A spaces

    section Phase 4 — Scale
        Offline Knowledge Packs  : Downloadable content bundles
        AI Suggestions           : Community-guided AI topic ideas
        Global Partnerships      : Collaborate with schools and NGOs
```

| Status | Item |
|---|---|
| ✅ Done | Launch platform at `kitab.illm.me` |
| ✅ Done | Establish open-source contribution workflow |
| 🔄 In Progress | Multilingual support (Arabic, Urdu, French) |
| 🔄 In Progress | Advanced full-text search |
| 📋 Planned | Contributor profile pages |
| 📋 Planned | Progressive Web App (PWA) support |
| 📋 Planned | Curated learning paths and courses |
| 📋 Planned | Offline downloadable knowledge packs |
| 💡 Exploring | AI-assisted content suggestions |
| 💡 Exploring | Community forums and discussion spaces |


---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

All **content** (articles and knowledge outlines) is licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**, meaning anyone can share and adapt it freely with proper attribution.

```
MIT License — Code
CC BY 4.0   — Content & Knowledge Articles
```

---

<div align="center">

---


*Part of [Noor Education](https://edu.nuvic.org) · A branch of [Nuvic.org](https://www.nuvic.org)*

[![kitab.illm.me](https://img.shields.io/badge/🌐%20Visit-kitab.illm.me-4A90D9?style=for-the-badge)](https://kitab.illm.me)
[![Follow on GitHub](https://img.shields.io/badge/Follow-@illm-181717?style=for-the-badge&logo=github)](https://github.com/illm)
[![Contact](https://img.shields.io/badge/Email-hello@illm.me-D44638?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hello@illm.me)

> *"The ink of a scholar is more sacred than the blood of a martyr."*

**Knowledge is a right. Not a privilege. 📚**

</div>
