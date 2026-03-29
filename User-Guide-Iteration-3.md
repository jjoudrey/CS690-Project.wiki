# User Guide

## Overview

MIA (Medical Information Assistant) Learning System is a console application that helps students organize their courses, topics, study notes, reference lists, and upcoming assessments in one place.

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
| Manage Reference Lists | Create vocabulary and keyword lists, manage entries per list |
| Track Assessments | Create, view, edit, and delete quizzes; view upcoming quizzes; generate study guides |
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

## 4. Manage Reference Lists

Create named vocabulary or keyword lists scoped to a course, then add, view, edit, and delete term+definition entries within each list.

**From Main Menu → Manage Reference Lists**

| Option | Description |
|--------|-------------|
| Create Reference List | Create a new list attached to a course |
| View Reference Lists | List all reference lists for a course with entry counts |
| Edit Reference List | Rename an existing reference list |
| Delete Reference List | Remove a list and all of its entries (requires confirmation) |
| Edit Reference List Entries | Select a list and enter its entry management screen |

### Create Reference List — Step by Step
1. Select **Create Reference List**
2. Select the **Course** the list belongs to — blank input or no courses returns to the menu
3. Enter a **List Name** (e.g., `Vocabulary`) — blank input cancels
4. The list is saved, and you are automatically placed in the **Entries screen** for that list

### Edit Reference List Entries (Entry Management Screen)

After creating a list or selecting **Edit Reference List Entries**, you enter a scoped entry management screen for the chosen list. The screen heading shows the list name so you always know which list you are editing.

| Option | Description |
|--------|-------------|
| Add Entry | Enter a term and definition to add to the list |
| View Entries | Display all entries in a table (Term | Definition) |
| Edit Entry | Select an entry, then choose to edit the term or definition |
| Delete Entry | Select and confirm removal of an entry |
| Back | Return to the Reference Lists menu |

### Add Entry — Step by Step
1. Enter a **Term** (e.g., `Hola`) — blank input cancels
2. Enter a **Definition** (e.g., `Hello`) — blank input cancels
3. The entry is saved and a confirmation is shown

### View Entries
- Entries are shown in a two-column table: **Term** on the left, **Definition** on the right
- If the list has no entries yet, a message is shown and you are returned to the menu

### Edit Entry
1. Select the entry to edit from the list (shown as `Term — Definition`)
2. Choose **Edit Term** or **Edit Definition**
3. Enter the new value — blank input cancels without saving

### Delete Reference List
- Deleting a list **also removes all entries** in that list — a warning is shown before confirmation
- Type the list name exactly to confirm deletion

---

## 5. Track Assessments

Create, view, edit, and delete quizzes. View a dashboard of upcoming quizzes and generate a study guide for any quiz.

**From Main Menu → Track Assessments**

| Option | Description |
|--------|-------------|
| Create Quiz | Create a new quiz with name, due date, course, and topic scope |
| View Upcoming Quizzes | See all pending quizzes with future due dates, sorted soonest first |
| View Study Guide | Generate a study guide showing topics and notes for a selected quiz |
| View Quizzes | List all quizzes (past and future) sorted by due date |
| Edit Quiz | Change a quiz's status, name, due date, or topic scope |
| Delete Quiz | Remove a quiz and its topic scope assignments |

### Create Quiz — Step by Step
1. Enter a **Quiz Name** — blank input cancels
2. Enter a **Due Date** in `yyyy-MM-dd` format (e.g., `2026-03-15`)
3. Select the **Course** this quiz belongs to
4. **Select Topics** for the quiz scope using the multi-select picker:
   - Press **Space** to toggle a topic on or off
   - Press **Enter** to confirm your selection (no topics selected is allowed)

### Topic Scope

Topic scope links one or more topics to a quiz so you know exactly what material the quiz covers.

- During **Create Quiz**, step 4 presents a multi-select list of topics for the chosen course
- Press **Space** to toggle a topic on or off; press **Enter** to confirm (selecting no topics is allowed)
- Scope is shown on the **Quiz Detail** screen under the "Scope" field
- To change scope after creation, use **Edit Quiz → Edit Topic Scope** — current selections are pre-filled

---

### View Upcoming Quizzes

Displays a table of all quizzes that are **not yet completed** and have a **due date of today or later**, sorted with the nearest deadline first.

Each row shows:
- **Due Date** — in `yyyy-MM-dd` format
- **Quiz** — the quiz name
- **Course** — the course the quiz belongs to

If there are no upcoming quizzes, a message is shown.

---

### View Study Guide

Generates a consolidated study guide for a selected quiz — all the topics and their notes in one place.

**Steps:**
1. Select **View Study Guide** from the Track Assessments menu
2. Select the quiz you want to study for
3. The study guide is displayed:
   - The quiz name, course, and due date are shown at the top
   - Each linked topic appears as a section heading
   - Under each topic, every note name is shown followed by its full content

**What it shows:**

```
STUDY GUIDE
──────────────────────────────────────
Biology 201 Midterm
Course: Biology 201 (Science)
Due:    2026-04-10

────────── Cell Structure ──────────
  Cell Membrane Notes
    The cell membrane controls what enters and exits the cell.
    It is composed of a phospholipid bilayer.

  Organelles Overview
    Mitochondria produce ATP through cellular respiration.
    The nucleus contains the cell's genetic material.

────────── Genetics ──────────
  (No notes)
```

- If a topic has no notes, `(No notes)` is shown for that section
- If the quiz has no linked topics, a message is shown

---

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
- **View Upcoming Quizzes is the fastest way to check what is due** — completed quizzes and past due dates are automatically excluded
- **View Study Guide works best when topics have notes** — add notes under each topic before using the study guide for exam prep
- **Note files are plain text** — you can open and read them directly in any text editor; they are stored in `Data/Notes/`
- **Data is saved automatically** — every change is written to the data files immediately; there is no separate save step
- **Deleting a reference list removes all its entries** — there is no undo; use the confirmation prompt carefully
