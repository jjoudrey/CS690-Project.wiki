# User Guide

## Overview

MIA (Medical Information Assistant) Learning System is a console application that helps students organize their courses, topics, study notes, and upcoming assessments in one place.

---

## Navigation

- At any prompt, enter the **number** next to an option to select it.
- Press **Enter** (blank input) to cancel or return to the previous screen.
- Navigation is at most **3 levels deep**: Main Menu → Submenu → Action.

### Main Menu

| Option | Feature |
|--------|---------|
| 1 | Manage Courses |
| 2 | Organize Topics |
| 3 | Manage Study Notes |
| 5 | Track Upcoming Assessments |
| 6 | Exit |

---

## 1. Manage Courses

Create and manage the courses you are studying.

**From Main Menu → 1. Manage Courses**

| Option | Description |
|--------|-------------|
| 1. Create Course | Enter a course name and subject area |
| 2. View Courses | List all courses |
| 3. Edit Course | Change the name or subject area of a course |
| 4. Delete Course | Remove a course (requires Y/N confirmation) |

### Create Course — Step by Step
1. Select **1. Create Course**
2. Enter a **Course Name** (e.g., `Spanish 101`) — blank input cancels
3. Enter a **Subject Area** (e.g., `Language`)
4. The course is saved and a confirmation screen is shown

---

## 2. Organize Topics

Add and view topics within a course.

**From Main Menu → 2. Organize Topics**

| Option | Description |
|--------|-------------|
| 1. Add Topic | Select a course, then enter a topic name |
| 2. View Topics | Select a course to see all its topics |

---

## 3. Manage Study Notes

Create and read study notes attached to a topic.

**From Main Menu → 3. Manage Study Notes**

| Option | Description |
|--------|-------------|
| 1. Add Note | Select a course and topic, name the note, then write in the live editor |
| 2. View Notes | Select a course and topic, then select a note to read |

### Live Note Editor
After naming a note, you are placed in a live editor:
- Type a line and press **Enter** to append it to the note
- The last 5 lines of the note are always shown
- Press **Enter twice in a row** (two consecutive blank lines) to save and exit

### Viewing a Note
- The last 8 lines are displayed
- If the note has more content, the number of earlier lines not shown is indicated
- Notes must be plain ASCII text — an error is shown if the file contains non-ASCII characters

---

## 4. Track Upcoming Assessments

Create and track quizzes with due dates and topic scope.

**From Main Menu → 5. Track Upcoming Assessments**

| Option | Description |
|--------|-------------|
| 1. Create Quiz | Create a new quiz with name, due date, course, and topic scope |
| 2. View Quizzes | List all quizzes sorted by due date |

### Create Quiz — Step by Step
1. Enter a **Quiz Name** — blank input cancels
2. Enter a **Due Date** in `yyyy-MM-dd` format (e.g., `2026-03-15`)
3. Select the **Course** this quiz belongs to
4. **Select Topics** for the quiz scope:
   - Enter a topic number to toggle it **on** `[x]` or **off** `[ ]`
   - Enter `0` to confirm your selection
   - Press **Enter blank** to cancel the entire quiz creation

### View Quizzes
- Quizzes are listed sorted by due date (soonest first)
- Each entry shows:
  - Status: `[ ]` Pending or `[✓]` Completed
  - Due date
  - Notes scope (topics associated with the quiz)
- Enter a quiz number to open its **detail screen**
- Press **Enter** to return

### Quiz Detail
- Shows full quiz information: name, course, due date, status, and all scoped topics
- If the quiz is **pending**, enter `1` to **mark it as completed**
- Press **Enter** to return to the quiz list

---

## Tips

- **Blank input always cancels** — if you are in a multi-step flow, pressing Enter with no input returns you to the previous screen
- **Note files are plain text** — you can open and read them directly in any text editor; they are stored in `src/Notes/`
- **Data is saved automatically** — every change is written to the data files immediately; there is no separate save step
