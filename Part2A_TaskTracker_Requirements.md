# Part 2A: Task Tracker — Requirements Document

## Overview

So basically a command-line tool where you can add tasks, list them, mark 'em done, edit them, delete them. Tasks get saved to a file so they don't disappear when you close the terminal. You can also filter by priority or whether a task is finished or not.

---

## **Requirements**

Functional Requirements

1. Create task - the system shall accept user input for a task title, description, due date and priority level. The system shall assign a unique task ID, record the creation of timestamp, set status to OPEN and save the task to persistent storage. A tsk mist not be created if the title I empty r exceeds 20 char.
2. List task - the system shall display all tasks in a table format showing Task id, Title,Priority, Due Date, Status and days until due. The user shall be able to filter by status and priority using command line flags. If no tasks match the filter , the system shall display “no tasks found” instead of an empty table.
3. Mark task complete-  the system shall accept a task ID and update the task’s status to “complete”. The system shall record the completion timestamp. If the task ID does not exist, the system shall display an error message: Task [ID] not found
4. Delete Task - The system shall accept a task ID and permanently remove that task from storage. If the task ID does not exist, the system shall display an error message: "Task [ID] not found." Deleted tasks cannot be recovered.
5. Edit Task - The system shall accept a task ID and allow the user to update any of the following fields: title, description, due date, or priority. The system shall validate the new values before saving. If a field is left blank during edit, that field shall not be modified. If the task ID does not exist, the system shall display an error message: "Task [ID] not found."

---



## Non-Functional Requirements

**1: Performance** Creating a task, listing with filters, or marking something done should be fast. Like, under half a second. Even if you've got a thousand tasks sitting there.

**2: Scalability** Should handle 1000+ tasks without turning into a slug. No noticeable lag, memory shouldn't blow up over 100 MB.

---



## Error Handling & Invalid Input Requirements

**1: Empty or Invalid Title** You can't create a task with no title or a title that's over 200 characters. If you try, you get: "Error: Title is required and must be between 1 and 200 characters. Please try again." Then you go back and try again.

**2: Invalid Due Date Format** Date needs to be YYYY-MM-DD. If it's not, the system says: "Error: Invalid date format. Use YYYY-MM-DD (e.g., 2026-12-25). Leave blank to skip." You get another chance to enter it right, or skip it.

**3: Invalid Task ID** Try to mark done, edit, or delete a task with an ID that doesn't exist? You get: "Error: Task [ID] not found. Use 'list' to see valid task IDs." Nothing happens, and you move on.

---



## Data Model

Here's what each task needs to store:


| Field Name     | Data Type                | Required | Default           | Notes                                                              |
| -------------- | ------------------------ | -------- | ----------------- | ------------------------------------------------------------------ |
| Task ID        | Integer                  | Yes      | Auto-generated    | Unique identifier, incrementing (1, 2, 3, ...)                     |
| Title          | String                   | Yes      | None              | Max 200 characters; must not be empty                              |
| Description    | String                   | No       | Empty string      | Max 1000 characters; user may leave blank                          |
| Due Date       | Date (YYYY-MM-DD)        | No       | None              | Optional; if provided, must be valid date in YYYY-MM-DD format     |
| Priority       | Enum (High, Medium, Low) | No       | Medium            | Determines sort order in list view                                 |
| Status         | Enum (Open, Complete)    | No       | Open              | Set to "Open" on creation; changed by user or mark-complete action |
| Created Date   | DateTime (ISO 8601)      | Yes      | Current timestamp | Automatically recorded at task creation; never modified            |
| Completed Date | DateTime (ISO 8601)      | No       | None              | Recorded only if Status is marked Complete; null if Open           |


---



## What You Actually Do With It

- **Add a task**: Run `add` or `create`, answer some prompts, boom it's saved.
- **See your tasks**: Run `list` or `tasks`, get a table. You can filter by done/not-done or priority if you want.
- **Mark something done**: Run `complete [ID]`, system logs when you did it.
- **Change something**: Run `edit [ID]`, update whatever fields you need.
- **Get rid of something**: Run `delete [ID]`, it's gone.
- **It remembers**: Everything saves automatically, so your tasks are still there next time you open the terminal.

