# ✨ Project Alchemy

<div align="center">

### LaTeX document creation, without learning LaTeX.

**Write naturally. Format visually. Generate LaTeX.**

A visual document editor that makes professional LaTeX document creation accessible to everyone — even those who have never written LaTeX code.

</div>

---

## 📖 Overview

**Project Alchemy** is a visual document editor designed to make LaTeX document creation simple and accessible.

LaTeX is widely used for academic papers, research documents, technical reports, mathematical content, and professional publications. However, its syntax and learning curve can make it difficult for beginners.

Project Alchemy aims to remove that barrier.

Instead of manually writing LaTeX commands, users can create and format documents through an intuitive visual editing experience. The application handles the underlying document structure and LaTeX generation, allowing users to focus on what matters most: their content.

Whether you're a student preparing an academic assignment, a researcher writing a paper, or a professional creating technical documentation, Project Alchemy aims to make the power of LaTeX accessible without requiring users to learn its syntax.

**No LaTeX knowledge required. Just focus on creating your document.**

---

## 🖼️ Application Screenshots

Explore the Project Alchemy interface and its major features through the screenshots below.

### 1. Homepage & Workspace

The homepage and document workspace where users can organize and access their documents.

![Project Alchemy Homepage](./Homepage.jpg)

![Project Alchemy Grid View](./Homepage%20-%20grid%20view.jpg)

### 2. Document Creation & Editing

Create new documents and work with content through the visual document editor.

![Project Alchemy New Page](./new%20page.jpg)

![Project Alchemy Project Screen](./Project%20Screen.jpg)

### 3. Document Preview & LaTeX Generation

Preview the generated document and inspect the LaTeX output produced by the editor.

![Project Alchemy Document Preview](./Preview.jpg)

![Project Alchemy LaTeX Code Preview](./Preview%20LaTex%20Code.jpg)

### 4. Sharing & Collaboration

View documents through shared links and access their previews.

![Project Alchemy Shared Link Preview](./Share%20Link%20View%20Preview.jpg)

![Project Alchemy Shared Link View](./Shared%20Link%20View.jpg)

### 5. Offline Experience

Project Alchemy supports an offline-aware workflow, helping users continue working when internet connectivity is unavailable.

![Project Alchemy Offline Handling](./Offline%20Handling.jpg)

---

*These screenshots showcase the actual Project Alchemy application and its user interface.*

## 🎯 The Problem

LaTeX is a powerful document preparation system, but it can be intimidating for people who are unfamiliar with its syntax.

Creating a properly structured document often requires users to understand:

- LaTeX commands and syntax.
- Document classes and environments.
- Section and subsection structures.
- Mathematical expressions and formatting.
- Packages and document configuration.
- Compilation and export workflows.

For someone who simply wants to create a professional document, learning all these concepts can become an unnecessary obstacle.

For example, creating a basic section in LaTeX requires writing:

```latex
\section{Introduction}
```

Even simple formatting can require knowledge of additional commands and environments.

**The problem isn't that people don't want to use LaTeX. It's that they shouldn't have to learn an entirely new syntax just to create a document.**

---

## 💡 The Solution

Project Alchemy bridges the gap between visual document editing and LaTeX document creation.

It provides a familiar editing experience where users can write and format content without manually dealing with LaTeX syntax.

Instead of writing commands, users interact with a visual editor. Project Alchemy handles the underlying document structure and generates LaTeX output.

### The Idea

| Traditional LaTeX Workflow | Project Alchemy |
|---|---|
| Learn LaTeX syntax | Use a visual editor |
| Write formatting commands | Format content visually |
| Manage document structure manually | Work through an intuitive editing experience |
| Handle LaTeX source directly | Generate LaTeX output |
| Prepare documents for export | Export `.tex` and PDF documents |

**Our vision is simple: make LaTeX document creation as approachable as using a modern word processor.**

---

## ✨ Features

### 📝 Visual Document Editing

- Create documents through an intuitive rich-text editor.
- Format content without manually writing LaTeX commands.
- Work with structured document content.
- Enjoy an editing experience powered by Tiptap.

### 📐 LaTeX Document Generation

- Generate LaTeX (`.tex`) documents from visual editing workflows.
- Make LaTeX document creation accessible to beginners.
- Work with technical and mathematical document content.

### 📄 Document Export

- Export documents to `.tex` format.
- Generate PDF documents.
- Make generated documents portable and reusable.

### ☁️ Cloud Persistence

- Save document changes through Supabase.
- Keep document data available through cloud-backed persistence.

### 💾 Local Persistence

- Store workspace data locally using IndexedDB.
- Maintain locally available document data.
- Support a persistent editing workspace.

### 🔄 Offline-Aware Workflow

- Queue local changes when connectivity is unavailable.
- Synchronize pending changes when connectivity becomes available.

---

## 👥 Who Is Project Alchemy For?

Project Alchemy is designed for people who want to benefit from LaTeX without needing to become LaTeX experts.

- **Students:** Create academic assignments, reports, and structured documents.
- **Researchers:** Prepare research papers and technical documents.
- **Developers:** Write technical documentation with structured formatting.
- **Educators:** Create professional educational materials.
- **Beginners:** Explore LaTeX document creation without first learning its syntax.
- **Professionals:** Create structured documents through a visual workflow.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend | React |
| Rich Text Editor | Tiptap |
| Cloud Persistence | Supabase |
| Local Storage | IndexedDB |
| Local Storage Utility | idb-keyval |
| Document Generation | LaTeX |
| Export Formats | `.tex`, PDF |

### Why These Technologies?

- **React:** Builds a component-based and interactive user interface.
- **Tiptap:** Provides an extensible rich-text editing experience.
- **Supabase:** Supports cloud-based document persistence.
- **IndexedDB:** Provides persistent browser-side storage.
- **idb-keyval:** Simplifies asynchronous IndexedDB operations.
- **LaTeX:** Provides a structured and portable document format.

---

## 🏗️ How It Works

Project Alchemy follows a visual editing and document generation workflow:

1. **Create a document:** Start with a document in the visual editor.
2. **Write content:** Add text and structure using familiar editing interactions.
3. **Format visually:** Apply supported formatting without manually writing LaTeX commands.
4. **Persist changes:** Save supported document data locally and through the cloud workflow.
5. **Generate LaTeX:** Convert the document content into LaTeX representation.
6. **Export:** Generate `.tex` or PDF output.

The objective is to keep the LaTeX complexity behind the scenes while giving users control over their document creation experience.

---

## 📂 Repository Structure

```text
Project-Alchemy/
│
├── Alchemy.UI.Core/
│   └── Frontend application
│
├── Alchemy.API.Core/
│   └── API application
│
└── README.md
```

*The internal structure of each project may evolve as development continues.*

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Supabase project and configuration

### Clone the Repository

```bash
git clone https://github.com/YashVinodRaghuvanshi/Project-Alchemy.git
```

Navigate into the repository:

```bash
cd Project-Alchemy
```

Open the relevant project folder in your development environment and follow its setup instructions.

### Configuration

Project Alchemy uses Supabase for cloud persistence.

Configure the required Supabase project settings and credentials in the appropriate environment configuration before running the application.

**Never commit private API keys, access tokens, or other secrets to source control.**

---

## 🔮 Vision

We believe that powerful document preparation tools shouldn't be limited to people who know complicated markup languages.

LaTeX offers excellent capabilities for structured, academic, and technical documents. But its syntax shouldn't be a barrier for someone who simply wants to create one.

Our vision is to make Project Alchemy a bridge between visual document editing and professional LaTeX document generation.

Imagine creating a research paper, academic report, or technical document just as easily as writing in a regular document editor — while still getting the benefits of LaTeX.

**The user creates the document. Project Alchemy takes care of the LaTeX.**

---

## 🎯 Project Goals

Project Alchemy explores how to make technical document creation more accessible through software engineering.

Key goals include:

- Removing the learning barrier associated with LaTeX syntax.
- Building an intuitive visual document editing experience.
- Translating visual document structures into LaTeX.
- Supporting professional document export.
- Providing reliable local and cloud persistence.
- Creating a maintainable and extensible document editor.

---

## 👨‍💻 Author

**Yash Vinod Raghuvanshi**

Software Engineer | Full Stack Engineer | Product Builder

- GitHub: [@YashVinodRaghuvanshi](https://github.com/YashVinodRaghuvanshi)
- Project Repository: [Project Alchemy](https://github.com/YashVinodRaghuvanshi/Project-Alchemy)

---

<div align="center">

### ✨ Project Alchemy

**From visual writing to professional LaTeX documents.**

*You bring the ideas. Alchemy handles the LaTeX.*

</div>
