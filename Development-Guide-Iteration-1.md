# Development Guide

## Overview

MIA Learning System is a C# .NET 10 console application for managing courses, topics, study notes, and quizzes. This guide covers the environment setup, project structure, architecture decisions, and Git workflow used during development.

---

## Prerequisites

| Tool | Purpose |
|------|---------|
| [.NET 10 SDK](https://dotnet.microsoft.com/download) | Build and run the application |
| Git | Version control |
| GitHub account | Repository, issues, wiki, releases |
| VS Code (recommended) | Editor with C# extension |

---

## Environment Setup

### Standard Install (Windows / macOS)

Download and run the .NET 10 SDK installer from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download).

Verify the installation:

```bash
dotnet --version
```

You should see a version beginning with `10.`.

### Linux / WSL (No Admin Rights)

Install the SDK to your home directory without needing elevated privileges:

```bash
mkdir -p ~/.dotnet
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --channel 10.0 --install-dir ~/.dotnet
```

Activate for the current session:

```bash
export PATH="$HOME/.dotnet:$PATH"
```

Make it permanent by adding that line to `~/.bashrc`.

---

## Getting the Repository

```bash
git clone https://github.com/jjoudrey/CS690-Project.git
cd CS690-Project
```

---

## Project Structure

```
CS690-Project/
├── src/
│   ├── Program.cs                ← Entry point; all menus and screen logic
│   ├── Domain.cs                 ← Domain model classes (Course, Topic, Note, Quiz, QuizTopic)
│   ├── DataManager.cs            ← Persistence layer (plain text file read/write)
│   └── MiaLearningSystem.csproj  ← .NET 10 console project file
│
├── phase1-requirements/          ← Phase 1 deliverables
├── phase2-design/                ← Phase 2 deliverables
├── DEVELOPMENT.md                ← This file
├── Deployment-Guide.md           ← Deployment and release instructions
└── PROJECT_CHECKPOINT.md         ← Project status tracker
```

---

## Build and Run (Development)

```bash
# Activate .NET if using a home-directory install
export PATH="$HOME/.dotnet:$PATH"

cd CS690-Project/src

# Compile only
dotnet build

# Compile and run
dotnet run
```

`dotnet run` always compiles before running, so you do not need to run `dotnet build` separately during development.

---

## Architecture

The project follows a **flat, no-layer** structure — no folders, no dependency injection, no repositories. This matches the reference pattern from the CS690 Bus Shuttle project.

### Layers

| File | Responsibility |
|------|---------------|
| `Domain.cs` | Data classes only — no logic, no persistence |
| `DataManager.cs` | All file I/O; loads data on startup, rewrites files on every change |
| `Program.cs` | All UI logic — menus, screen rendering, user input handling |

### Key Design Rules

| Rule | Detail |
|------|--------|
| No DI container | `DataManager` is instantiated once in `Program.cs` and passed to every function |
| Immutable domain objects | All properties are `get`-only; to update, replace the object with a new instance (same Guid, new values) |
| Plain text persistence | Colon-delimited files; one entity per line; rewritten in full on every change |
| Free-text fields last | Fields that may contain colons are always the last field; `Split(':', N)` limits the split count to prevent field corruption |

### Data File Formats

| File | Format | Split Limit |
|------|--------|-------------|
| `courses.txt` | `guid:name:subjectArea` | `Split(':', 3)` |
| `topics.txt` | `guid:courseId:name` | `Split(':', 3)` |
| `notes.txt` | `noteId:topicId:fileName:noteName` | `Split(':', 4)` |
| `quizzes.txt` | `guid:courseId:dueDate:isCompleted:name` | `Split(':', 5)` |
| `quiz_topics.txt` | `guid:quizId:topicId` | `Split(':', 3)` |

Note files are stored individually under `src/Notes/{noteId}.txt` — one line of ASCII text per entry. The notes index (`notes.txt`) maps IDs to file names and display names.

### UI Conventions

| Convention | Detail |
|------------|--------|
| Box characters | `╔ ╠ ║ ╚ ═` — all screens use the same box frame |
| Screen clear | `Console.Clear()` on every screen transition |
| Cancel / return | Blank Enter at any input prompt cancels or returns to the previous screen |
| Selection lists | Numbered options; `0` or blank returns to the previous screen |
| Read-only screens | End with `Press Enter to return...` |
| Box width | 47 characters — `BoxLine()` handles padding and truncation |
| Navigation depth | Maximum 3 levels: Main Menu → Submenu → Action (satisfies NFR-1) |

---

## Git Workflow

Development follows a feature-branch workflow:

1. **Create an issue** in GitHub Issues for each feature or bug, with an appropriate label (`enhancement`, `bug`, etc.) and priority.
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit changes** to the feature branch with clear, descriptive commit messages.
4. **Open a pull request** to merge back into `main`. Use the PR description to summarize what changed and reference the issue number (e.g., `Closes #5`).
5. **Merge** the pull request after review. The `main` branch always contains working code.

Branch naming convention: `feature/short-description` or `fix/short-description`.

---

## Adding a New Entity

Follow this sequence when implementing a new domain entity:

1. **`Domain.cs`** — Add a class with:
   - A `Guid` ID property (get-only)
   - All other properties get-only
   - A constructor that accepts all fields
   - A `ToString()` that serializes to the colon-delimited file format
   - Place any free-text field (one that might contain colons) as the last field

2. **`DataManager.cs`** — Add:
   - `Load*()` — reads the text file into a `List<Entity>` (called from the constructor)
   - `Add*()` — appends to the list and calls `Synchronize*()`
   - `Synchronize*()` — deletes the file and rewrites all entries

3. **`Program.cs`** — Add:
   - A submenu function following the existing box-drawing pattern
   - Action screens (Create, View, Edit, Delete) as needed

---

## Coding Conventions

| Convention | Detail |
|------------|--------|
| Naming | PascalCase for classes and public members; camelCase for local variables |
| Abbreviations | None — use full words in all identifiers |
| IDs | `Guid.NewGuid()` for all new entity IDs |
| Validation | Only at the UI boundary (user input); trust internal data and framework guarantees |
| Comments | Only where the logic is not self-evident |

---

## GitHub Wiki

End-user and operational documentation is maintained in the [GitHub Wiki](https://github.com/jjoudrey/CS690-Project/wiki):

- **User Guide** — feature walkthrough for end users
- **Development Guide** — this document (mirrored)
- **Deployment Guide** — install and release instructions

---

## Reference

- GitHub Repository: [https://github.com/jjoudrey/CS690-Project](https://github.com/jjoudrey/CS690-Project)
- Reference project: [CS690 Bus Shuttle Project](https://github.com/hergin/CS690-BusShuttleProject)
