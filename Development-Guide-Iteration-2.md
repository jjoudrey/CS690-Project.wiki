# Development Guide

## Overview

MIA Learning System is a C# .NET 10 console application for managing courses, topics, study notes, reference lists, and quizzes. This guide covers the environment setup, project structure, architecture decisions, testing approach, and Git workflow used during development.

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
│   ├── Domain.cs                 ← Domain model classes (Course, Topic, Note, Quiz, QuizTopic, ReferenceList, ReferenceEntry)
│   ├── DataManager.cs            ← Persistence layer (plain text file read/write)
│   └── MiaLearningSystem.csproj  ← .NET 10 console project file (references Spectre.Console)
└── src.Tests/
    ├── DataManagerTests.cs       ← xUnit tests for DataManager
    └── MiaLearningSystem.Tests.csproj
```

---

## Build and Run (Development)

```bash
# Activate .NET if using a home-directory install
export PATH="$HOME/.dotnet:$PATH"

# Compile and run from the repo root
dotnet run --project src/

# Or cd into src first
cd src && dotnet run
```

`dotnet run` always compiles before running, so you do not need to run `dotnet build` separately during development.

---

## Running Tests

Tests live in `src.Tests/` and use xUnit 2.5.3.

```bash
# From the repo root — shows per-test pass/fail results
dotnet test src.Tests/ --logger "console;verbosity=normal"

# Or cd into src.Tests first
cd src.Tests && dotnet test --logger "console;verbosity=normal"
```

All tests should pass before committing. The test suite covers `DataManager` CRUD operations including cascade delete behavior.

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
| Cascade deletes | When a parent is removed, child records are removed from the in-memory list and the file before the parent file is rewritten |

### Data File Formats

| File | Format | Split Limit |
|------|--------|-------------|
| `courses.txt` | `guid:name:subjectArea` | `Split(':', 3)` |
| `topics.txt` | `guid:courseId:name` | `Split(':', 3)` |
| `notes.txt` | `noteId:topicId:fileName:noteName` | `Split(':', 4)` |
| `quizzes.txt` | `guid:courseId:dueDate:isCompleted:name` | `Split(':', 5)` |
| `quiz_topics.txt` | `guid:quizId:topicId` | `Split(':', 3)` |
| `reference_lists.txt` | `guid:courseId:name` | `Split(':', 3)` |
| `reference_entries.txt` | `entryId:referenceListId:term:definition` | `Split(':', 4)` |

Note files are stored individually under `Notes/{noteId}.txt` — one line of ASCII text per entry. The notes index (`notes.txt`) maps IDs to file names and display names.

---

## UI Implementation — Spectre.Console

### Implementation Note

The original design specified a custom box-drawing UI using `Console.WriteLine` with box characters (`╔ ╠ ║ ╚ ═`). During implementation, the decision was made to adopt **[Spectre.Console](https://spectreconsole.net/) v0.49.1** for all menu and input rendering instead. This brings the implementation closer to the pattern used in the CS690 Bus Shuttle reference project and results in significantly less boilerplate code while providing a more polished interactive experience (arrow-key navigation, multi-select pickers, inline validation).

This is an implementation detail only — the functional requirements, screen structure, and navigation depth (≤ 3 levels) are unchanged from the design.

### Key Spectre.Console Patterns

| Pattern | Usage |
|---------|-------|
| `SelectionPrompt<string>` | All submenus and single-item selection lists — arrow keys + Enter |
| `MultiSelectionPrompt<T>` | Quiz topic scope selection — Space to toggle, Enter to confirm |
| `TextPrompt<string>.AllowEmpty()` | All text input fields — blank input cancels the current flow |
| `TextPrompt<string>.Validate(...)` | Date input with `yyyy-MM-dd` format enforcement |
| `AnsiConsole.Write(new Rule(...))` | Screen headings |
| `AnsiConsole.Write(new Table(...))` | Tabular data display (e.g., Reference List entries) |
| `AnsiConsole.MarkupLine(...)` | All output; user data always wrapped in `Markup.Escape()` |
| `AnsiConsole.Clear()` | Called at the start of every screen transition |

### Cross-Platform Encoding

The application sets both `Console.OutputEncoding` and `Console.InputEncoding` to UTF-8 at startup. This ensures arrow characters (`←`) and check marks (`✓`) render correctly on all platforms, including Windows PowerShell and cmd-based terminals.

```csharp
Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.InputEncoding  = System.Text.Encoding.UTF8;
```

Date parsing uses `CultureInfo.InvariantCulture` throughout to prevent locale-dependent failures.

---

## Reference Lists — Tiered UI Design

The Reference Lists feature uses a tiered navigation model that differs slightly from the flat CRUD pattern used for Courses, Topics, and Quizzes.

- The **primary menu** (`ManageReferenceLists`) handles list-level CRUD: Create, View, Edit, Delete.
- The **entry management screen** (`ManageReferenceListEntries`) is scoped to a single list. Once inside, all entry operations (Add, View, Edit, Delete) operate on that list without re-prompting for list selection.
- **Creating a new list automatically enters the entry management screen** for that list, so the user can immediately start adding entries.
- Deleting a list cascades: all `ReferenceEntry` records with a matching `ReferenceListId` are removed from memory and from `reference_entries.txt` before the list itself is removed.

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
   - `Update*()` — replaces the object in the list with a new instance (same Guid, updated fields), then calls `Synchronize*()`
   - `Remove*()` — removes from the list and calls `Synchronize*()`. Cascade any child records before removing the parent.
   - `Synchronize*()` — deletes the file and rewrites all entries

3. **`Program.cs`** — Add:
   - A submenu function using `SelectionPrompt<string>` with a `while (true)` loop
   - Action screens (Create, View, Edit, Delete) as static functions
   - Use `PromptCourse()` / `PromptTopic()` / `PromptReferenceList()` helpers for navigation; add a similar helper for new entity types if selection is reused across multiple screens

4. **`src.Tests/DataManagerTests.cs`** — Add xUnit `[Fact]` tests covering at minimum: Add, Remove, and Update for the new entity. If the entity has cascade delete behavior, add a test that verifies the cascade.

---

## Testing

### Framework

| Package | Version |
|---------|---------|
| xunit | 2.5.3 |
| xunit.runner.visualstudio | 2.5.3 |
| Microsoft.NET.Test.Sdk | 17.8.0 |
| coverlet.collector | 6.0.0 |

### Structure

Tests live in `src.Tests/DataManagerTests.cs`. The test class constructor deletes all data files before each test, ensuring a clean in-memory state for every `DataManager` instance created during a test.

```csharp
public DataManagerTests()
{
    File.Delete("courses.txt");
    File.Delete("topics.txt");
    // ... all data files
}
```

### Naming Convention

Tests follow the `Test_[Method]_[Scenario]` pattern (e.g., `Test_RemoveReferenceList_CascadesEntries`).

### Running Tests

```bash
dotnet test src.Tests/ --logger "console;verbosity=normal"
```

---

## Coding Conventions

| Convention | Detail |
|------------|--------|
| Naming | PascalCase for classes and public members; camelCase for local variables |
| Abbreviations | None — use full words in all identifiers |
| IDs | `Guid.NewGuid()` for all new entity IDs |
| Validation | Only at the UI boundary (user input); trust internal data and framework guarantees |
| Markup safety | All user-supplied strings passed to `AnsiConsole.MarkupLine` must be wrapped in `Markup.Escape()` |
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
- Spectre.Console documentation: [https://spectreconsole.net/](https://spectreconsole.net/)
