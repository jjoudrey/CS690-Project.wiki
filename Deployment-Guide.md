# Deployment Guide

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| Operating System | Windows, macOS, or Linux (including WSL) |
| .NET 10 SDK | Free — see Step 1 |
| Git | Optional — only needed to clone the repository |

---

## Step 1: Install .NET 10 SDK

1. Go to **https://dotnet.microsoft.com/download**
2. Download the **.NET 10 SDK** for your operating system
3. Run the installer and follow the prompts

Verify the installation by opening a terminal and running:

```
dotnet --version
```

You should see a version number starting with `10.`.

### Linux / WSL (No Admin Rights)

If you cannot install system-wide, install the SDK to your home directory:

```bash
mkdir -p ~/.dotnet
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --channel 10.0 --install-dir ~/.dotnet
export PATH="$HOME/.dotnet:$PATH"
```

To make the PATH change permanent, add the export line to your `~/.bashrc`.

---

## Step 2: Get the Application

**Option A — Clone with Git:**

```bash
git clone https://github.com/jjoudrey/CS690-Project.git
```

**Option B — Download ZIP:**

1. Go to **https://github.com/jjoudrey/CS690-Project**
2. Click **Code → Download ZIP**
3. Extract the ZIP to a folder of your choice

---

## Step 3: Run the Application

Open a terminal, navigate to the `src` folder inside the project, and run:

```bash
cd CS690-Project/src
dotnet run
```

`dotnet run` compiles and starts the application automatically. The main menu will appear in your terminal.

---

## Data Files

The application stores all data in plain text files inside the `src/` directory. These are created automatically on first use — no setup required.

| File | Contents |
|------|----------|
| `courses.txt` | Your courses |
| `topics.txt` | Your topics |
| `notes.txt` | Note index |
| `Notes/` folder | Individual note content files |
| `quizzes.txt` | Your quizzes |
| `quiz_topics.txt` | Quiz–topic scope associations |

These files can be **backed up** by copying the entire `src/` directory.

---

## Updating the Application

If you cloned the repository with Git, pull the latest changes and rerun:

```bash
git pull
cd src
dotnet run
```
