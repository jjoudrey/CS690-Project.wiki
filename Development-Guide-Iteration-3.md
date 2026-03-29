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
│   ├── Program.cs                ← Entry point; main menu loop only (~30 lines)
│   ├── CourseModule.cs           ← Course CRUD screens and menus
│   ├── TopicModule.cs            ← Topic CRUD screens and menus
│   ├── NoteModule.cs             ← Note CRUD screens and live editor
│   ├── ReferenceListModule.cs    ← Reference list and entry CRUD screens
│   ├── AssessmentModule.cs       ← Quiz CRUD screens, upcoming quizzes view, study guide
│   ├── UiHelpers.cs              ← Shared UI helpers (PromptCourse, PromptTopic, Pause, etc.)
│   ├── Domain.cs                 ← Domain model classes (Course, Topic, Note, Quiz, QuizTopic, ReferenceList, ReferenceEntry)
│   ├── DataManager.cs            ← Persistence layer (plain text file read/write under Data/)
│   └── MiaLearningSystem.csproj  ← .NET 10 console project file (references Spectre.Console)
└── src.Tests/
    ├── CourseTests.cs            ← xUnit tests for Course operations
    ├── TopicTests.cs             ← xUnit tests for Topic operations
    ├── NoteTests.cs              ← xUnit tests for Note operations and note file I/O
    ├── AssessmentTests.cs        ← xUnit tests for Quiz operations, upcoming filter, study guide data
    ├── ReferenceListTests.cs     ← xUnit tests for ReferenceList and ReferenceEntry operations
    ├── TestConfig.cs             ← Disables parallel test execution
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

All tests should pass before committing. The test suite covers `DataManager` CRUD operations, cascade delete behavior, data persistence (round-trip load), and the filtering/sorting logic that underpins the upcoming quizzes and study guide features.

---

## Architecture

The project follows a **flat, no-layer** structure — no folders, no dependency injection, no repositories. This matches the reference pattern from the CS690 Bus Shuttle project.

### Layers

| File | Responsibility |
|------|---------------|
| `Domain.cs` | Data classes only — no logic, no persistence |
| `DataManager.cs` | All file I/O; loads data on startup, rewrites files on every change |
| `Program.cs` | Entry point and main menu loop only |
| `*Module.cs` | UI logic for each feature area — menus, screens, user input |
| `UiHelpers.cs` | Shared selection prompts and display helpers used across modules |

### Key Design Rules

| Rule | Detail |
|------|--------|
| No DI container | `DataManager` is instantiated once in `Program.cs` and passed to every function |
| Immutable domain objects | All properties are `get`-only; to update, replace the object with a new instance (same Guid, new values) |
| Plain text persistence | Colon-delimited files; one entity per line; rewritten in full on every change |
| Free-text fields last | Fields that may contain colons are always the last field; `Split(':', N)` limits the split count to prevent field corruption |
| Cascade deletes | When a parent is removed, child records are removed from the in-memory list and the file before the parent file is rewritten |

### Data File Formats

All data files are stored under the `Data/` subdirectory, created automatically on first run.

| File | Format | Split Limit |
|------|--------|-------------|
| `Data/courses.txt` | `guid:name:subjectArea` | `Split(':', 3)` |
| `Data/topics.txt` | `guid:courseId:name` | `Split(':', 3)` |
| `Data/notes.txt` | `noteId:topicId:fileName:noteName` | `Split(':', 4)` |
| `Data/quizzes.txt` | `guid:courseId:dueDate:isCompleted:name` | `Split(':', 5)` |
| `Data/quiz_topics.txt` | `guid:quizId:topicId` | `Split(':', 3)` |
| `Data/reference_lists.txt` | `guid:courseId:name` | `Split(':', 3)` |
| `Data/reference_entries.txt` | `entryId:referenceListId:term:definition` | `Split(':', 4)` |

Note files are stored individually under `Data/Notes/{noteId}.txt` — one line of ASCII text per entry. The notes index (`Data/notes.txt`) maps IDs to file names and display names.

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
| `AnsiConsole.Write(new Rule(...))` | Screen headings and topic section dividers in the study guide |
| `AnsiConsole.Write(new Table(...))` | Tabular data display (reference list entries, upcoming quizzes) |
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

## Iteration 3 Features — Assessment Views

Two read-only view features were added to `AssessmentModule.cs` in Iteration 3.

### ViewUpcomingQuizzes (FR-12)

Filters `dm.Quizzes` to entries where `!IsCompleted && DueDate >= DateOnly.FromDateTime(DateTime.Today)`, sorts ascending by `DueDate`, and renders the result as a Spectre.Console `Table` with columns: Due Date | Quiz | Course.

### ViewStudyGuide (FR-13)

Prompts the user to select a quiz, then:
1. Resolves the linked topics via `dm.QuizTopics` (filtered by `QuizId`)
2. For each topic, retrieves all notes via `dm.Notes` (filtered by `TopicId`)
3. Renders each topic as a section rule heading followed by each note's name (bold/underlined) and full content read with `DataManager.ReadNoteLines`

Both methods handle the empty-state cases (no upcoming quizzes, no topics linked to a quiz, no notes for a topic) with a yellow informational message before calling `Pause()`.

---

## Reference Lists — Tiered UI Design

The Reference Lists feature uses a tiered navigation model that differs slightly from the flat CRUD pattern used for Courses, Topics, and Quizzes.

- The **primary menu** (`ReferenceListModule.ManageReferenceLists`) handles list-level CRUD: Create, View, Edit, Delete.
- The **entry management screen** (`ReferenceListModule.ManageReferenceListEntries`) is scoped to a single list. Once inside, all entry operations (Add, View, Edit, Delete) operate on that list without re-prompting for list selection.
- **Creating a new list automatically enters the entry management screen** for that list, so the user can immediately start adding entries.
- Deleting a list cascades: all `ReferenceEntry` records with a matching `ReferenceListId` are removed from memory and from `Data/reference_entries.txt` before the list itself is removed.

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

3. **New `*Module.cs` file** — Create a new static class (e.g., `WidgetModule.cs`) with:
   - A top-level `Manage*` function using `SelectionPrompt<string>` with a `while (true)` loop
   - Action screens (Create, View, Edit, Delete) as public static functions
   - Use `PromptCourse()` / `PromptTopic()` / `PromptReferenceList()` from `UiHelpers` for navigation; add a new helper to `UiHelpers.cs` if selection of the new entity is reused across multiple screens
   - Add `using static MiaLearningSystem.UiHelpers;` at the top of the file
   - Wire the top-level function into the main menu switch in `Program.cs`

4. **New `src.Tests/*Tests.cs` file** — Create a matching test class (e.g., `WidgetTests.cs`) with:
   - A constructor that deletes the `Data/` directory: `if (Directory.Exists("Data")) Directory.Delete("Data", recursive: true);`
   - xUnit `[Fact]` tests covering at minimum: Add, Remove, and Update for the new entity
   - A persistence test (write with one `DataManager` instance, reload with a second) to verify the `Load*` path
   - A cascade delete test if the entity has child records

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

Tests are split across five files, each mirroring the module they test. Each test class constructor deletes the entire `Data/` directory before each test, ensuring a clean state for every `DataManager` instance.

```csharp
public CourseTests()
{
    if (Directory.Exists("Data")) Directory.Delete("Data", recursive: true);
}
```

Parallel execution is disabled via `TestConfig.cs` to prevent file conflicts between test classes:

```csharp
[assembly: Xunit.CollectionBehavior(DisableTestParallelization = true)]
```

### Coverage

`DataManager.cs` and `Domain.cs` (the testable business logic layer) are at **100% line coverage**. The UI module files (`*Module.cs`, `UiHelpers.cs`, `Program.cs`) use Spectre.Console interactively and are not covered by unit tests — they require a real terminal session.

### Test Count

Iteration 3 ships with **33 tests**, all passing.

| File | Tests | What is covered |
|------|-------|-----------------|
| `CourseTests.cs` | 4 | Add, Remove, Update, persistence round-trip |
| `TopicTests.cs` | 4 | Add, Remove, Update, persistence round-trip |
| `NoteTests.cs` | 6 | Add, Remove, Update, AppendNoteLine, ReadNoteLines (file-not-found + non-ASCII), persistence round-trip |
| `AssessmentTests.cs` | 12 | Add/Update/Remove quiz, MarkCompleted, ReplaceQuizTopics, upcoming filter, sort, FR-12/FR-13 data logic, persistence round-trips |
| `ReferenceListTests.cs` | 7 | Add/Update/Remove list and entries, cascade delete, persistence round-trips |

### Naming Convention

Tests follow the `Test_[Method]_[Scenario]` pattern (e.g., `Test_RemoveQuiz_CascadesTopics`).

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
