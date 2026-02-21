# Deployment Guide

## Overview

MIA Learning System is a .NET 10 console application. It can be run directly from source using the `dotnet run` command, or packaged as a self-contained executable for distribution via GitHub Releases. This guide covers both options.

---

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| Operating System | Windows, macOS, or Linux (including WSL) |
| .NET 10 SDK | Required to run from source or to build a release |
| Git | Optional — only needed to clone the repository |

---

## Option 1: Run from Source

This is the simplest way to get the application running and is the recommended approach during development.

### Step 1: Install .NET 10 SDK

Download the .NET 10 SDK from [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) and run the installer for your operating system.

Verify the installation:

```bash
dotnet --version
```

You should see a version number beginning with `10.`.

#### Linux / WSL (No Admin Rights)

If you cannot install system-wide, install the SDK to your home directory:

```bash
mkdir -p ~/.dotnet
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --channel 10.0 --install-dir ~/.dotnet
export PATH="$HOME/.dotnet:$PATH"
```

To make the PATH change permanent, add the export line to your `~/.bashrc`.

### Step 2: Get the Application

**Option A — Clone with Git:**

```bash
git clone https://github.com/jjoudrey/CS690-Project.git
```

**Option B — Download ZIP:**

1. Go to [https://github.com/jjoudrey/CS690-Project](https://github.com/jjoudrey/CS690-Project)
2. Click **Code → Download ZIP**
3. Extract the ZIP to a folder of your choice

### Step 3: Run

Open a terminal, navigate to the `src` folder, and run:

```bash
cd CS690-Project/src
dotnet run
```

`dotnet run` compiles and starts the application automatically. The main menu will appear in your terminal.

---

## Option 2: Build a Self-Contained Release

A self-contained release bundles the .NET runtime with the application so the end user does not need the SDK installed.

### Step 1: Publish the Application

From the `src` directory, run the publish command for the target platform:

**Windows (x64):**

```bash
dotnet publish -c Release -r win-x64 --self-contained true -o ./publish/win-x64
```

**macOS (x64):**

```bash
dotnet publish -c Release -r osx-x64 --self-contained true -o ./publish/osx-x64
```

**Linux (x64):**

```bash
dotnet publish -c Release -r linux-x64 --self-contained true -o ./publish/linux-x64
```

The output folder will contain a single executable and all required runtime files.

### Step 2: Package for Distribution

Copy any required data files into the publish folder alongside the executable, then create a ZIP archive:

```bash
# Example for Linux
cp courses.txt topics.txt notes.txt quizzes.txt quiz_topics.txt ./publish/linux-x64/ 2>/dev/null || true
cp -r Notes ./publish/linux-x64/ 2>/dev/null || true
cd publish
zip -r MiaLearningSystem-linux-x64.zip linux-x64/
```

> **Note:** Data files are created automatically on first run if they do not exist. You only need to include them if you want to distribute the application with pre-existing data.

### Step 3: Create a GitHub Release

1. Push all changes to the `main` branch.
2. In the GitHub repository, go to **Releases → Draft a new release**.
3. Set a tag version (e.g., `v1.0.0`) following semantic versioning (major.minor.patch).
4. Enter a release title and description summarizing what is included.
5. Attach the ZIP archive(s) from Step 2.
6. Click **Publish release**.

Users can then download the ZIP, extract it, and run the executable directly — no SDK installation required.

---

## Data Files

The application stores all data in plain text files inside the `src/` directory. These files are created automatically on first run — no setup is required.

| File | Contents |
|------|----------|
| `courses.txt` | Course records |
| `topics.txt` | Topic records |
| `notes.txt` | Notes index |
| `Notes/` folder | Individual note content files |
| `quizzes.txt` | Quiz records |
| `quiz_topics.txt` | Quiz–topic scope associations |

To **back up** your data, copy the entire `src/` directory (or the publish folder if running a release build).

---

## Updating the Application

### From Source

If you cloned the repository with Git, pull the latest changes and rerun:

```bash
git pull
cd src
dotnet run
```

### From a Release Build

Download the latest release ZIP from the [Releases page](https://github.com/jjoudrey/CS690-Project/releases), extract it, and replace the old executable. Your data files in the old folder can be copied into the new folder to preserve existing data.

---

## Versioning

Releases follow [Semantic Versioning](https://semver.org/):

| Component | Meaning |
|-----------|---------|
| Major (1.x.x) | Breaking changes or major feature additions |
| Minor (x.1.x) | New features, backwards compatible |
| Patch (x.x.1) | Bug fixes |

The current iteration is **Iteration 1**, corresponding to release `v1.0.0` when published.


