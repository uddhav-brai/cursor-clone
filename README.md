# Polaris – Learning Journey: Building a Cloud IDE

This repository documents my **learning journey of building a cloud-based IDE inspired by Cursor AI**, following a comprehensive YouTube tutorial series and implementing each concept hands-on.

🎥 **Primary Learning Resource**
[Build a Cursor AI Alternative – YouTube Tutorial](https://youtu.be/Xf9rHPNBMyQ)

[![Watch the Tutorial](https://img.shields.io/badge/YouTube-Watch%20Tutorial-red?style=for-the-badge\&logo=youtube)](https://youtu.be/Xf9rHPNBMyQ)

> **Project Status:** ✅ Completed (based on Part 1 of the tutorial series)

This project was not just about copying code, but about **understanding how modern cloud IDEs are designed**, how AI fits into developer workflows, and how multiple production-grade tools work together in a real system.

---

## Why This Project

The goal of this project was to:

* Learn how **browser-based IDEs** are architected
* Understand **real-time collaboration systems**
* Explore **AI-assisted coding workflows**
* Practice building a **large-scale Next.js application**
* Gain hands-on experience with **modern SaaS tooling**

By following the tutorial step by step, I treated this project as a **guided engineering apprenticeship**, pausing frequently to analyze design decisions and experiment with variations.

---

## What I Built

Polaris is a **browser-based cloud IDE**, inspired by Cursor AI, with a strong focus on developer experience.

### Key Capabilities

* Real-time collaborative code editing
* AI-powered inline code suggestions
* Cmd+K quick-edit using natural language
* Conversational AI assistant sidebar
* Multi-file project and folder management
* Authentication-protected dashboards
* Optimistic UI updates with real-time syncing

---

## Learning Phases (Based on the Tutorial)

### Phase 1: Foundations & Architecture

* Project scaffolding with Next.js App Router
* UI system setup with shadcn/ui
* Authentication and protected routes using Clerk
* Understanding real-time architecture with Convex
* Background jobs and async workflows with Inngest
* Error monitoring and observability with Sentry

### Phase 2: File System & Editor Internals

* IDE-style layout with resizable panels
* Full file explorer implementation
* CodeMirror 6 editor integration
* Editor state management
* Multi-tab file navigation
* Auto-save and debounced persistence

### Phase 3: AI-Assisted Development (Partial)

* Inline AI code suggestions (ghost text)
* Cmd+K quick-edit workflow
* Selection-based AI actions
* Conversation-based AI assistant
* Prompt design and AI response handling

> These phases directly reflect the structure of **Part 1 of the tutorial**, which this project completes.

---

## Tech Stack Used

| Layer        | Technologies                             |
| ------------ | ---------------------------------------- |
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS |
| **Editor**   | CodeMirror 6                             |
| **Backend**  | Convex (real-time database), Inngest     |
| **AI**       | Claude Sonnet / Gemini                   |
| **Auth**     | Clerk                                    |
| **UI**       | shadcn/ui, Radix UI                      |

---

## What I Learned

Through this project, I gained practical experience in:

* Designing **real-time collaborative systems**
* Managing complex UI state in large React apps
* Integrating AI into user-facing developer tools
* Structuring scalable frontend codebases
* Using background jobs to keep UIs responsive
* Working with production-grade SaaS platforms

More importantly, I learned **why certain architectural decisions are made**, not just how to implement them.

---

## Features Implemented (Part 1)

### Editor

* Syntax highlighting (JS, TS, HTML, CSS, JSON, Markdown, Python)
* Line numbers and code folding
* Minimap
* Multi-cursor editing
* Bracket matching and indentation guides

### AI Features

* Inline AI suggestions
* Cmd+K quick edit
* Selection-based AI actions
* Conversation sidebar with message history

### File Management

* Folder hierarchy
* Create, rename, delete files and folders
* Tab-based file navigation
* Auto-save with debouncing

### Real-Time

* Instant updates via Convex
* Optimistic UI patterns
* Background processing with Inngest

---

## Current Limitations

The following features are part of **Part 2 of the tutorial** and are **not implemented** in this repository:

* AI agent that modifies files directly
* WebContainer-based code execution & preview
* Terminal integration
* GitHub import/export
* AI-generated project scaffolding

---

## Project Structure

```
src/
├── app/                    # Next.js App Router
├── components/             # Shared UI components
├── features/               # Auth, editor, AI, projects
├── inngest/                # Background jobs
└── lib/                    # Utilities

convex/
├── schema.ts
├── projects.ts
├── files.ts
├── conversations.ts
└── system.ts
```

---

## Running the Project Locally

This project can be run locally for learning purposes.

```bash
git clone <your-repository-url>
cd polaris
npm install
npm run dev
```

> Requires API keys for Clerk, Convex, and an AI provider.

---

## Attribution & Credit

This project is **based entirely on the Polaris tutorial by Code With Antonio** and was completed for **educational and learning purposes**.

* Tutorial Author: **Code With Antonio**
* Original Repository: [https://github.com/code-with-antonio/polaris](https://github.com/code-with-antonio/polaris)

All core concepts, architectural patterns, and guidance originate from the tutorial.

---

## Disclaimer

* This is a **learning project**
* Not an original commercial product
* Not affiliated with Cursor or the tutorial author
* Intended for educational and portfolio demonstration only

---

## Final Reflection

This project represents a complete **learning journey**, not just an end result.
It helped bridge the gap between **tutorial knowledge and real-world system design**, and gave me confidence in understanding how complex developer tools are built from scratch.

---
 
