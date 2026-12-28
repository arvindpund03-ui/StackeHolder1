# Set A: Stakeholder Identification and User Story Creation

## 1. Stakeholder Identification

Stakeholders are the people who are involved in or affected by the system.

| Sr. No. | Stakeholder | Role | Responsibility |
|---|---|---|---|
| 1 | Admin | System Manager | Manage users, books and system settings. |
| 2 | Librarian | Library Manager | Issue and return books and maintain records. |
| 3 | Student | System User | Search books, borrow books and check due dates. |
| 4 | Teacher | Faculty User | Search and borrow academic reference books. |
| 5 | Developer | Software Developer | Develop, test and maintain the system. |
| 6 | Database Administrator | Database Manager | Maintain and secure database records. |

## 2. User Story Creation

User stories describe system requirements from the user's point of view.

**Agile User Story Format:**

As a [role], I want [goal], so that [benefit].

### User Stories

1. As an Admin, I want to manage user accounts, so that I can control system access.

2. As a Student, I want to search books by title or author, so that I can find books easily.

3. As a Librarian, I want to issue books to students, so that students can borrow books.

4. As a Student, I want to check book availability, so that I know which books are available.

5. As a Student, I want to view borrowed books and due dates, so that I can return books on time.

6. As a Librarian, I want to accept returned books, so that book records remain updated.

7. As an Admin, I want to generate reports, so that I can monitor library activities.

8. As a Student, I want to reserve books, so that I can borrow books when they become available.

9. As a Teacher, I want to search academic reference books, so that I can use them for teaching and research.

10. As an Admin, I want to maintain system security, so that user information remains protected.

## Conclusion

Stakeholder identification helps understand the roles and responsibilities of different users. User stories help developers understand user requirements and develop a user-friendly system using Agile methodology.
# Set B: Acceptance Criteria, Definition of Ready and Definition of Done

## 1. Acceptance Criteria (Given–When–Then)

### User Story 1: Login to System
- **Given:** The user has a registered account.
- **When:** The user enters a valid username and password.
- **Then:** The system allows the user to log in successfully.

### User Story 2: Search Books
- **Given:** The user is on the library system.
- **When:** The user searches for a book by title or author.
- **Then:** The system displays matching books.

### User Story 3: Check Book Availability
- **Given:** The user selects a book.
- **When:** The user checks its availability.
- **Then:** The system displays whether the book is available or not.

### User Story 4: Issue Books
- **Given:** The student is registered and the book is available.
- **When:** The librarian issues the book.
- **Then:** The system records the book issue successfully.

### User Story 5: Return Books
- **Given:** The student has borrowed a book.
- **When:** The librarian accepts the returned book.
- **Then:** The system updates the book status to Available.

### User Story 6: View Due Dates
- **Given:** The student has borrowed books.
- **When:** The student opens the borrowed books section.
- **Then:** The system displays the borrowed books and their due dates.

## 2. Definition of Ready (DoR) Checklist

A user story is ready for development when:

- [ ] The user story is clear and understandable.
- [ ] Acceptance criteria are defined.
- [ ] Requirements are discussed and understood.
- [ ] Business value is identified.
- [ ] Dependencies are identified.
- [ ] Required designs and documents are available.
- [ ] The development team has estimated the story.

## 3. Definition of Done (DoD) Checklist

A user story is considered complete when:

- [ ] All requirements are implemented.
- [ ] All acceptance criteria are fulfilled.
- [ ] Code is written and reviewed.
- [ ] Unit and functional testing is completed.
- [ ] All major bugs are fixed.
- [ ] The feature is integrated into the system.
- [ ] Documentation is completed.
- [ ] Product Owner approves the work.

## Conclusion

Acceptance Criteria define the conditions that a user story must satisfy. Definition of Ready ensures that a story is ready for development. Definition of Done ensures that the completed work meets the required quality standards.
# Set C: Agile Board Mapping

## Agile Board

| Backlog | To Do | In Progress | Review | Done |
|---|---|---|---|---|
| US-07: Generate Reports | US-02: Search Books | US-03: Issue Books | US-04: Check Book Availability | US-01: Manage User Accounts |
| US-08: Reserve Books | US-05: View Due Dates | US-06: Return Books | US-09: Search Academic Books | US-10: Maintain System Security |

## Description

- **Backlog:** User stories planned for future development.
- **To Do:** User stories ready to be started.
- **In Progress:** User stories currently under development.
- **Review:** User stories waiting for review and testing.
- **Done:** User stories that are completed and approved.

## Conclusion

The Agile board helps the team organize user stories, track development progress, and manage work efficiently.
