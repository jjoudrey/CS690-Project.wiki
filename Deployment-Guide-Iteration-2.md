# Deployment Guide

## Overview

MIA Learning System is a .NET 10 console application. It can be run directly from source using the `dotnet run` command, or packaged as a self-contained executable for distribution via GitHub Releases. This guide covers both options.

---

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| Operating System | Windows, macOS, or Linux (including WSL) |
| .NET 10 SDK | Required to run from source or to build a release |
| Terminal | Must support ANSI color codes and UTF-8 output. Windows Terminal, macOS Terminal, and standard Linux terminals all qualify. The legacy Windows Command Prompt (cmd.exe) is not recommended. |

---

## Steps

### Step 1: Install .NET 10 SDK

Download the .NET 10 SDK from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) and run the installer for your operating system.

Verify the installation:

```bash
dotnet --version
```

You should see a version number beginning with `10.`.

### Step 2: Get the Application

**Download ZIP:**

1. Go to [Release v2.0.1](https://github.com/jjoudrey/CS690-Project/releases/tag/v2.0.1)
2. Under the Assets header click on **Joudrey_CS690_Project_Iter_2.zip** — this will download the application
3. Extract the ZIP to a folder of your choice

### Step 3: Run

Open a terminal, navigate to the folder you extracted the application to and run:

```bash
dotnet MiaLearningSystem.dll
```

---

## Data Files

The application stores all data in plain text files under a `Data/` subdirectory in the application directory. This directory and all files are created automatically on first run — no setup is required.

| File | Contents |
|------|----------|
| `Data/courses.txt` | Course records |
| `Data/topics.txt` | Topic records |
| `Data/notes.txt` | Notes index |
| `Data/Notes/` folder | Individual note content files |
| `Data/quizzes.txt` | Quiz records |
| `Data/quiz_topics.txt` | Quiz–topic scope associations |
| `Data/reference_lists.txt` | Reference list records |
| `Data/reference_entries.txt` | Reference entry records (term + definition pairs) |

To back up your data, copy the `Data/` folder from the application directory.

---

## Updating the Application

Download the latest release ZIP from the [Releases page](https://github.com/jjoudrey/CS690-Project/releases), extract it, and replace the old executable. Your data files in the old folder can be copied into the new folder to preserve existing data.

The two new data files introduced in Iteration 2 (`reference_lists.txt` and `reference_entries.txt`) will be created automatically on first run if they do not exist — no migration step is needed when upgrading from Iteration 1.

---

## Versioning

Releases follow [Semantic Versioning](https://semver.org/):

| Component | Meaning |
|-----------|---------|
| Major (1.x.x) | Breaking changes or major feature additions |
| Minor (x.1.x) | New features, backwards compatible |
| Patch (x.x.1) | Bug fixes |

The current iteration is **Iteration 2**, corresponding to release `v2.0.1`.
