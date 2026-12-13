# 🧠 Tiny AI World - Interactive Learning Platform

A beautiful, interactive AI platform for organizing and sharing learning notes. Built with D3.js, powered by an AI chatbot, and deployed on GitHub Pages.

## ✨ Features

- **Interactive Knowledge Graph**: Visualize connections between topics
- **🤖 AI Chatbot**: Ask questions about my notes using RAG
- **Easy Content Management**: Write notes in Markdown
- **Search & Filter**: Find topics quickly by category
- **Dark/Light Mode**: Comfortable reading in any environment
- **Mobile Responsive**: Works on all devices
- **Free & Open Source**: No cost, fully transparent

## 🚀 Quick Start

### Browsing
1. Visit [pelinbalci.com](https://pelinbalci.com)
2. Explore the knowledge graph - click nodes to read notes
3. Use the 💬 chat button to ask questions

### Contributing
```bash
git clone https://github.com/pelinbalci/pelinbalci.github.io.git
cd pelinbalci.github.io
git switch dev
cp notes/_template.md notes/your-topic.md  # Create new note
# Edit the note, then:
python generate-data.py  # Update graph data
git add notes/your-topic.md assets/data/notes.json
git commit -m "Add note"
git push origin dev
```

---

## Branch rules and generated files

The project's branch convention is:

| Branch | Purpose |
| --- | --- |
| `dev` | Website publishing branch. Push reviewed website changes here to publish through the existing GitHub Pages setup. |
| `master` | Chatbot update branch. Matching content changes trigger generation of embeddings/chunks and upload to Hugging Face Spaces. |
| `main` | Also supported by the chatbot workflow if this branch is used. |

Website publishing is configured in the repository's GitHub Pages settings. Chatbot automation is defined in [update-chatbot.yml](.github/workflows/update-chatbot.yml); it also runs weekly on Sunday at 00:00 UTC and can be started manually.

Before committing, rebuild the outputs for the content you changed:

| Changed content | Run from the repository root | Include in the commit |
| --- | --- | --- |
| Notes or components used by notes | `python generate-data.py` | Edited Markdown/components and `assets/data/notes.json` |
| CV or project content | `python generate-cv-data.py --cv-only` | Edited files under `cv/`, `assets/data/cv.json`, and `projects.html` when changed |
| Both notes and CV/projects | `python generate-cv-data.py` | Edited sources and all changed generated outputs above |
| CSS or JavaScript only | No content generation needed | Edited styles/scripts |

The main Projects page and the CV's short project summaries share [cv/projects.md](cv/projects.md). Edit this Markdown source, then regenerate; the generator updates the catalog inside `projects.html`. See [the CV editing guide](cv/README.md) for the project fields and other CV sections.

The root [_config.yml](_config.yml) excludes the `cv/` source folder from Jekyll processing. These Markdown files are consumed by the Python generator; publishing them as standalone Jekyll pages can fail on month-only event dates such as `2024-02`. The generated `cv.html`, `projects.html`, and `assets/data/cv.json` remain part of the published website.

The chatbot workflow runs on `master`/`main` pushes only when a changed path matches its filters: `notes/**`, `assets/components/**`, `cv.html`, `projects.html`, `about.html`, or `chatbot/create_chunks.py`. Changes only to `cv/*.md` or `assets/data/cv.json` do not trigger a push-based chatbot update. The weekly and manual runs remain available.

Review `git status --short` and stage the files for the intended change explicitly. The chatbot workflow generates and uploads `chatbot/chunks.json`; local chunk exports and backup HTML pages are not required for a website update.

---

## 🤖 AI Chatbot

The website features an AI-powered chatbot that answers questions based on my notes, projects, and CV using **RAG (Retrieval-Augmented Generation)**.

### How It Works

```
┌─────────────────────┐              ┌─────────────────────┐
│  GitHub Repo        │   weekly     │  HuggingFace Space  │
│  ─────────────────  │   sync       │  ─────────────────  │
│  notes/*.md         │ ──────────►  │  chunks.json        │
│  assets/components/ │  (GitHub     │         │           │
│  cv.html            │   Actions)   │         ▼           │
└─────────────────────┘              │  User Question      │
                                     │         │           │
                                     │         ▼           │
                                     │  Find Similar Chunks│
                                     │         │           │
                                     │         ▼           │
                                     │  Groq LLM (Llama)   │
                                     │         │           │
                                     │         ▼           │
                                     │  Answer             │
                                     └─────────────────────┘
```

### Tech Stack

| Component | Technology |
|-----------|------------|
| Embeddings | sentence-transformers |
| LLM | Llama 3.1 via Groq API |
| Hosting | HuggingFace Spaces (free) |
| Automation | GitHub Actions |

### Updating the Chatbot

Content syncs automatically via GitHub Actions, or manually:
```bash
cd chatbot
python create_chunks.py
# Upload chunks.json to HuggingFace Space
```

---

## 📝 Creating Notes

### Template Structure
```markdown
---
title: "Your Note Title" # Display name of the note
id: "unique-note-id" # Unique identifier (used in URLs and connections)
category: "ml" # "genai", "deep-learning", "conference", "machine-learning", "edge-ml", "visualization"
tags: ["tag1", "tag2"]
related: ["other-note-id"]
date: "2025-11-08"
description: "Brief description"
---

# Your Note Title

Your content here...
```

### Categories

"genai", "deep-learning", "conference", "machine-learning", "edge-ml", "visualization"

---

## 🏗️ Project Structure

```
pelinbalci.github.io/
├── index.html              # Main page with graph
├── notes/                  # Markdown notes
├── assets/
│   ├── css/               # Styles
│   ├── js/                # Graph, search, theme
│   ├── components/        # HTML notebooks
│   └── data/notes.json    # Generated graph data
├── chatbot/
│   └── create_chunks.py   # AI chatbot embeddings generator
├── .github/workflows/
│   └── update-chatbot.yml # Auto-sync to HuggingFace
└── cv.html, projects.html, about.html
```

---

## 🔧 Built With

- **D3.js** - Graph visualization
- **Vanilla JS** - No heavy frameworks
- **GitHub Pages** - Free hosting
- **HuggingFace Spaces** - AI chatbot hosting
- **Groq API** - Fast LLM inference

---

## 🎯 Roadmap

- [x] Interactive knowledge graph
- [x] AI Chatbot with RAG
- [x] Automated content sync
- [x] Markdown note support
- [x] Search functionality
- [x] Dark/light mode
- [x] Mobile responsive

---

- [ ] Math equation support (KaTeX)
- [ ] Progress tracking (localStorage)
- [ ] Bookmarking system
- [ ] Enhanced search (fuzzy matching)
- [ ] User accounts (optional)
- [ ] Collaborative learning
- [ ] Export functionality
- [ ] Advanced analytics

---

## 📄 License

MIT License - feel free to use, modify, and share!

## 🔗 Links

- **Website**: [pelinbalci.com](https://pelinbalci.com)
- **Chatbot**: [HuggingFace Space](https://huggingface.co/spaces/pelinbalci/pelin-notes-chat)
- **GitHub**: [@pelinbalci](https://github.com/pelinbalci)
- **LinkedIn**: [pelin-balci](https://www.linkedin.com/in/pelin-balci/)
- **Medium**: [@balci.pelin](https://medium.com/@balci.pelin)

---

**Made with ❤️ for learners and knowledge sharers**

⭐ Star this repo if you find it useful!
