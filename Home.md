  # CS690 Final Project - Mia's Learning Management System

**Student:** Jim Joudrey
**Course:** CS690 - Software Engineering
**Project:** Learning Management System for Mia

---

## Navigation

- [Home](Home)
- [UI Prototype](UI-Prototype)
- [GitHub Repository](https://github.com/jjoudrey/CS690-Project)
- [Issues Tracker](https://github.com/jjoudrey/CS690-Project/issues)

---

## Assigned Scenario: A Day in the Life of Mia

### Morning

Mia wakes up and checks her calendar. She's juggling a few online courses—one on programming, another on marketing, and a personal goal to learn Spanish. There's a quiz coming up in her marketing class, but she's not sure what topics to focus on.

She thinks about reviewing her notes but realizes they're spread across multiple notebooks, random files on her computer, and bookmarked web pages. "I'll figure it out later," she mutters, heading out the door.

### Late Morning

At work, Mia takes a quick coffee break and opens her programming course dashboard. She feels a little lost. Did she finish the module on functions, or was that the one on loops? She scrolls through the lessons but can't remember where she left off.

Her coworker Mark mentions how he tracks his learning progress in a spreadsheet. Mia considers it but quickly dismisses the idea—it feels like too much effort.

### Lunch

Over lunch, Mia chats with her friend Carla, who is also learning Spanish. "I keep a list of new words I've learned and review them weekly," Carla says. Mia nods, thinking that sounds helpful. But where would she even keep such a list? Her notebook is already cluttered, and apps for everything feel overwhelming.

### Afternoon

Mia gets a notification from her marketing course about an upcoming quiz. The reminder mentions topics she's already studied, but she isn't sure how well she knows them. "I should keep track of what I've mastered and what needs work," she thinks but doesn't take any action.

### Evening

Back home, Mia tries to review her Spanish notes. She spends 10 minutes flipping through pages before finding the verb conjugation chart she needs. Frustrated by the disorganization, she decides to focus on something else and calls it a night.

---

## Business Requirement

**BR-1:** The system shall provide a course-centric learning management platform where students can organize course topics, study notes, reference lists, and upcoming assessments to improve study efficiency and exam preparation.

---

## Use Cases

### UC-1: Manage Courses
Create and view courses as the primary organizational unit

### UC-2: Organize Course Topics
Add and view topics/modules within courses

### UC-3: Manage Study Notes
Create and view notes for course topics

### UC-4: Manage Reference Lists
Create and maintain lists of key terms/concepts for courses (e.g., vocabulary, keywords, formulas)

### UC-5: Track Upcoming Assessments
Create quizzes/exams with dates and view upcoming deadlines

---

## Functional Requirements

### UC-1: Manage Courses

- **FR-1:** The system shall allow users to create a new course with a name and subject area (Priority: High) [[Issue #1](https://github.com/jjoudrey/CS690-Project/issues/1)]
- **FR-2:** The system shall allow users to view all created courses (Priority: High) [[Issue #2](https://github.com/jjoudrey/CS690-Project/issues/2)]

### UC-2: Organize Course Topics

- **FR-3:** The system shall allow users to add topics to a course (Priority: High) [[Issue #3](https://github.com/jjoudrey/CS690-Project/issues/3)]
- **FR-4:** The system shall allow users to view all topics for a selected course (Priority: High) [[Issue #4](https://github.com/jjoudrey/CS690-Project/issues/4)]

### UC-3: Manage Study Notes

- **FR-5:** The system shall allow users to add notes to a specific topic (Priority: High) [[Issue #5](https://github.com/jjoudrey/CS690-Project/issues/5)]
- **FR-6:** The system shall allow users to view all notes for a selected topic (Priority: High) [[Issue #6](https://github.com/jjoudrey/CS690-Project/issues/6)]

### UC-4: Manage Reference Lists

- **FR-7:** The system shall allow users to create named reference lists for a course (e.g., "Spanish Vocabulary," "C# Keywords") (Priority: Medium) [[Issue #7](https://github.com/jjoudrey/CS690-Project/issues/7)]
- **FR-8:** The system shall allow users to add entries to a reference list with a term and definition (Priority: Medium) [[Issue #8](https://github.com/jjoudrey/CS690-Project/issues/8)]
- **FR-9:** The system shall allow users to view all entries in a selected reference list (Priority: Medium) [[Issue #9](https://github.com/jjoudrey/CS690-Project/issues/9)]

### UC-5: Track Upcoming Assessments

- **FR-10:** The system shall allow users to create a quiz with name, date, and course (Priority: High) [[Issue #10](https://github.com/jjoudrey/CS690-Project/issues/10)]
- **FR-11:** The system shall allow users to link topics to a quiz (Priority: Medium) [[Issue #11](https://github.com/jjoudrey/CS690-Project/issues/11)]
- **FR-12:** The system shall display upcoming quizzes sorted by date (Priority: Low) [[Issue #12](https://github.com/jjoudrey/CS690-Project/issues/12)]
- **FR-13:** The system shall display a study guide showing topics and notes for a selected quiz (Priority: Low) [[Issue #13](https://github.com/jjoudrey/CS690-Project/issues/13)]

---

## Non-Functional Requirements

**NFR-1: Usability** - The system shall use an intuitive console menu structure with no more than 3 levels of navigation (Priority: Medium) [[Issue #14](https://github.com/jjoudrey/CS690-Project/issues/14)]

**Rationale:** Mia finds complex apps overwhelming and needs a simple interface she'll actually use. Reference lists and notes need to be as easy to access within the hierarchical course structure. A maximum of 3 navigation levels ensures the system remains simple and intuitive, preventing Mia from getting lost in deep menu hierarchies.

---

## Constraints

The system must adhere to the following constraints:

- **User Interface:** Console-based (text-only terminal application)
- **Technology Stack:** Must use .NET 10 (latest version)
- **Data Persistence:** All data must be stored locally using file-based persistence (JSON or similar format)
- **Architecture:** Course is the primary organizational entity - all other data is nested within or related to courses

---

## UI Prototype

See the complete UI prototype with navigation diagrams on the **[UI Prototype](UI-Prototype)** page.

**Quick Link:** [Interactive Excalidraw Diagram](https://excalidraw.com/#json=y9vTqz7Rz1b7nKeCMkQRg,pw8IQb3Te0TGj-8IzHtDyA)

The prototype demonstrates:
- 3-level navigation hierarchy (NFR-1 compliance)
- All 13 functional requirements
- Full CRUD operations for all entities
- Console-based interface mockups

---

## Prioritization

### High Priority (Iteration 1) - 7 Functional Requirements

**[FR-1](https://github.com/jjoudrey/CS690-Project/issues/1), [FR-2](https://github.com/jjoudrey/CS690-Project/issues/2), [FR-3](https://github.com/jjoudrey/CS690-Project/issues/3), [FR-4](https://github.com/jjoudrey/CS690-Project/issues/4), [FR-5](https://github.com/jjoudrey/CS690-Project/issues/5), [FR-6](https://github.com/jjoudrey/CS690-Project/issues/6), [FR-10](https://github.com/jjoudrey/CS690-Project/issues/10)**

**Rationale:** These requirements establish the core organizational structure where Mia can:
1. Create her Programming, Marketing, and Spanish courses
2. Add topics as she learns them (e.g., "Functions," "Loops" for Programming)
3. Add notes to each topic as she studies
4. Create her upcoming marketing quiz

**Value Delivered:** After Iteration 1, Mia has a working system where she can organize her scattered notes into a coherent structure. The system is functional and useful - she can capture all her learning materials in one place organized by course and topic, and she can create quizzes to track upcoming assessments.

**Key Problem Solved:** Addresses the core frustration of "notes spread across multiple notebooks, random files on her computer, and bookmarked web pages."

### Medium Priority (Iteration 2) - 4 Functional Requirements

**[FR-11](https://github.com/jjoudrey/CS690-Project/issues/11), [FR-7](https://github.com/jjoudrey/CS690-Project/issues/7), [FR-8](https://github.com/jjoudrey/CS690-Project/issues/8), [FR-9](https://github.com/jjoudrey/CS690-Project/issues/9)**

**Rationale:** These requirements add connection and organization features:
- Link quizzes to specific topics (solves "not sure what topics to focus on")
- Create and manage reference lists (like Carla's vocabulary tracking)
- Works generically for vocabulary (Spanish), keywords (Programming), or formulas (Marketing)

**Value Delivered:** After Iteration 2, Mia can link her marketing quiz to specific topics (Market Segmentation, Consumer Psychology) so she knows exactly what to study. She can also build vocabulary lists for Spanish and keyword lists for Programming, addressing Carla's approach to organized learning.

**Key Problem Solved:** Addresses "There's a quiz coming up in her marketing class, but she's not sure what topics to focus on" and enables systematic vocabulary/keyword tracking like Carla does.

### Low Priority (Final Version) - 2 Functional Requirements

**[FR-12](https://github.com/jjoudrey/CS690-Project/issues/12), [FR-13](https://github.com/jjoudrey/CS690-Project/issues/13)**

**Rationale:** These are dashboard and summary features that provide high-level views:
- See all upcoming quizzes at a glance
- Generate comprehensive study guides for exam preparation

**Value Delivered:** After the final version, Mia gets a complete overview of her upcoming commitments and can generate study guides that show all topics and notes for a specific quiz in one consolidated view.

**Key Problem Solved:** Addresses "Mia gets a notification from her marketing course about an upcoming quiz" - she can now see all her quizzes in one place and get a complete study guide for efficient preparation.

---

## Domain Model Summary

The system is built around a course-centric model with the following key entities:

1. **Course** - Primary organizational entity (e.g., "Spanish 101", "C# Programming")
2. **Topic** - Belongs to a Course (e.g., "Functions", "Verb Conjugation")
3. **Note** - Belongs to a Topic (study materials, explanations, examples)
4. **Quiz** - Belongs to a Course, links to Topics (assessments with dates)
5. **ReferenceList** - Belongs to a Course (named collections like "Vocabulary", "Keywords")
6. **ReferenceEntry** - Belongs to a ReferenceList (term + definition pairs)

### Key Relationships

- Course → has many Topics
- Topic → has many Notes
- Course → has many Quizzes
- Quiz → links to many Topics (many-to-many)
- Course → has many ReferenceLists
- ReferenceList → has many ReferenceEntries

---

## Success Criteria

The project will be considered successful if:

1. **After Iteration 1:** Mia can organize all her courses, topics, and notes in one place and create quizzes
2. **After Iteration 2:** Mia can link quizzes to topics (knowing what to study) and maintain reference lists for different courses
3. **After Final Version:** Mia can see all upcoming quizzes and generate study guides, making exam preparation efficient

The system should eliminate the frustration of scattered notes, unclear quiz preparation, and lack of organization that currently plagues Mia's learning experience.

---

## Project Links

- **GitHub Repository:** https://github.com/jjoudrey/CS690-Project
- **Issues Tracker:** https://github.com/jjoudrey/CS690-Project/issues
- **UI Prototype:** [View Prototype](UI-Prototype)
- **Interactive Diagram:** [Excalidraw](https://excalidraw.com/#json=y9vTqz7Rz1b7nKeCMkQRg,pw8IQb3Te0TGj-8IzHtDyA)