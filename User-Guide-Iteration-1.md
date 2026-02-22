# User Guide

## Overview

MIA (Medical Information Assistant) Learning System is a console application that helps students organize their courses, topics, study notes, and upcoming assessments in one place.

---

## Navigation

- Use the **arrow keys** to move between options and press **Enter** to select.
- At any text input prompt, type your value and press **Enter**. Leave it **blank and press Enter** to cancel and return to the previous screen.
- Navigation is at most **3 levels deep**: Main Menu → Submenu → Action.

### Main Menu

| Option | Feature |
|--------|---------|
| Manage Courses | Create, view, edit, and delete courses |
| Organize Topics | Add, view, edit, and delete topics |
| Manage Study Notes | Add, view, edit, and delete notes |
| Manage Reference Lists | Coming soon |
| Track Assessments | Create, view, edit, and delete quizzes |
| Exit | Quit the application |

---

## 1. Manage Courses

Create and manage the courses you are studying.

**From Main Menu → Manage Courses**

| Option | Description |
|--------|-------------|
| Create Course | Enter a course name and subject area |
| View Courses | List all courses |
| Edit Course | Change the name or subject area of a course |
| Delete Course | Remove a course (requires confirmation) |

### Create Course — Step by Step
1. Select **Create Course**
2. Enter a **Course Name** (e.g., `Spanish 101`) — blank input cancels
3. Enter a **Subject Area** (e.g., `Language`)
4. The course is saved and a confirmation screen is shown

---

## 2. Organize Topics

Add, view, edit, and delete topics within a course.

**From Main Menu → Organize Topics**

| Option | Description |
|--------|-------------|
| Add Topic | Select a course, then enter a topic name |
| View Topics | Select a course to see all its topics |
| Edit Topic | Select a course and topic, then enter a new name |
| Delete Topic | Select a course and topic, confirm deletion (also removes all notes under that topic) |

---

## 3. Manage Study Notes

Create, read, edit, and delete study notes attached to a topic.

**From Main Menu → Manage Study Notes**

| Option | Description |
|--------|-------------|
| Add Note | Select a course and topic, name the note, then write in the live editor |
| View Notes | Select a course and topic, then select a note to read |
| Edit Note | Select a course, topic, and note — then choose to edit content or rename |
| Delete Note | Select a course, topic, and note, then confirm deletion |

### Live Note Editor
After naming a note, you are placed in a live editor:
- Type a line and press **Enter** to append it to the note
- The last 5 lines of the note are always shown
- Press **Enter twice in a row** (two consecutive blank lines) to save and exit

### Editing an Existing Note
When you select **Edit Note** you are offered two options:
- **Edit Content** — reopens the live editor to append more lines
- **Rename Note** — enter a new display name for the note (the file on disk is unchanged)

### Viewing a Note
- The last 8 lines are displayed
- If the note has more content, the number of earlier lines not shown is indicated
- Notes must be plain ASCII text — an error is shown if the file contains non-ASCII characters

---

## 4. Track Assessments

Create, view, edit, and delete quizzes with due dates and topic scope.

**From Main Menu → Track Assessments**

| Option | Description |
|--------|-------------|
| Create Quiz | Create a new quiz with name, due date, course, and topic scope |
| View Quizzes | List all quizzes sorted by due date |
| Edit Quiz | Change a quiz's status, name, due date, or topic scope |
| Delete Quiz | Remove a quiz and its topic scope assignments |

### Create Quiz — Step by Step
1. Enter a **Quiz Name** — blank input cancels
2. Enter a **Due Date** in `yyyy-MM-dd` format (e.g., `2026-03-15`)
3. Select the **Course** this quiz belongs to
4. **Select Topics** for the quiz scope using the multi-select picker:
   - Press **Space** to toggle a topic on or off
   - Press **Enter** to confirm your selection (no topics selected is allowed)

### View Quizzes
- Quizzes are listed sorted by due date (soonest first)
- Each entry shows completion status (`[ ]` Pending or `[✓]` Completed) and due date
- Select a quiz to open its **detail screen**

### Quiz Detail
- Shows full quiz information: name, course, due date, status, and all scoped topics
- Read-only — use **Edit Quiz** to make changes

### Edit Quiz
Select a quiz, then choose what to change:

| Option | Description |
|--------|-------------|
| Mark as Completed | Mark the quiz as done (only shown for pending quizzes) |
| Quiz Name | Enter a new name |
| Due Date | Enter a new date in `yyyy-MM-dd` format |
| Edit Topic Scope | Re-open the topic multi-select with current selections pre-filled |

---

## Tips

- **Arrow keys navigate menus** — use Up/Down to highlight an option, Enter to select
- **Blank input always cancels** — at any text prompt, pressing Enter with no input returns you to the previous screen
- **Note files are plain text** — you can open and read them directly in any text editor; they are stored in `src/Notes/`
- **Data is saved automatically** — every change is written to the data files immediately; there is no separate save step
