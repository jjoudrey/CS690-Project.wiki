
## UI Prototype

<img width="2800" height="1017" alt="Project_Diagram" src="https://github.com/user-attachments/assets/8fd4bda8-ded1-4896-84ec-3aa7a915c7fa" />

### Interactive Diagram
**Excalidraw Link:** https://excalidraw.com/#json=y9vTqz7Rz1b7nKeCMkQRg,pw8IQb3Te0TGj-8IzHtDyA

Click the link above to view and interact with the prototype diagram.

### Diagram Overview

The prototype demonstrates the complete navigation structure for Mia's Learning Management System, showing:

#### Level 1: Main Menu (8 options)
- Courses
- Course Topics
- Course Notes
- Course Quizzes
- Course Reference Lists
- UpComing Quizzes
- Study Guide
- Exit

#### Level 2: Feature Screens (7 screens)
Each feature follows a consistent pattern:
- **View** (default/first option) - Display list of items
- **Create/Edit** - Add new items or modify existing
- **Delete** - Remove items with confirmation
- **Return to Main** - Navigate back to Level 1

Features:
1. View Courses
2. View Topics
3. View Notes
4. View Quizzes
5. View Reference Lists
6. View UpComing Quizzes (display only, no create/edit)
7. View Study Guide (generate/save/delete)

#### Level 3: Action Screens (12 screens)
Detailed screens for performing specific operations:
- **Create/Edit screens** - Data entry forms for courses, topics, notes, quizzes, and reference lists
- **Delete screens** - Confirmation prompts before deletion
- **Study Guide Generation** - Select quiz, auto-generate from topics/notes, optional save

### NFR-1 Compliance
✅ **Maximum 3 Levels of Navigation**

The prototype clearly demonstrates that no user action requires navigating more than 3 levels deep:
- **Level 1:** Main Menu
- **Level 2:** Feature-specific menu
- **Level 3:** Specific action screen

All paths return to the previous level, ensuring simple and intuitive navigation.

### CRUD Operations Coverage

All manageable entities support full CRUD operations:

| Entity | Create | Read/View | Update/Edit | Delete |
|--------|--------|-----------|-------------|--------|
| Courses | ✅ | ✅ | ✅ | ✅ |
| Topics | ✅ | ✅ | ✅ | ✅ |
| Notes | ✅ | ✅ | ✅ | ✅ |
| Quizzes | ✅ | ✅ | ✅ | ✅ |
| Reference Lists | ✅ | ✅ | ✅ | ✅ |

**Special Cases:**
- **UpComing Quizzes:** Display only (auto-sorted by date per FR-12)
- **Study Guide:** Auto-generated from quiz topics/notes (can save/delete, but not manually edit)

### Functional Requirements Coverage

All 13 functional requirements are represented in the prototype:

- **FR-1, FR-2:** Course creation and viewing (Courses menu)
- **FR-3, FR-4:** Topic addition and viewing (Course Topics menu)
- **FR-5, FR-6:** Note addition and viewing (Course Notes menu)
- **FR-7, FR-8, FR-9:** Reference list management (Course Reference Lists menu)
- **FR-10:** Quiz creation (Course Quizzes menu)
- **FR-11:** Link topics to quizzes (within Create/Edit Quizzes)
- **FR-12:** View upcoming quizzes sorted by date (UpComing Quizzes menu)
- **FR-13:** Generate study guide showing topics and notes for selected quiz (Study Guide menu)

### Design Principles

The prototype follows these key design principles:

1. **View-First Approach:** Each entity management screen defaults to showing the list of items first
2. **Consistent Navigation:** All screens have clear "Return to [Previous Level]" options
3. **Shallow Hierarchy:** Maximum 3 levels ensures simplicity (NFR-1)
4. **Course-Centric:** All content is organized around courses as the primary entity
5. **Auto-Generated Content:** Study guides are dynamically generated from existing data (topics/notes)
6. **Clear Actions:** Each screen clearly labels available operations