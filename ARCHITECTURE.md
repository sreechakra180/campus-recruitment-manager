# Architecture: Campus Recruitment Manager

## Overview

Placement cells track drives and applications in spreadsheets, and approvals get lost. Connects students, recruiters and the placement cell in one approval flow.

## Diagram

```mermaid
flowchart LR
  n0["Student<br/><small>Apply and track</small>"]
  n1["Company<br/><small>Create drives</small>"]
  n2["Placement cell<br/><small>Approve</small>"]
  n3["Flask routes<br/><small>app.py</small>"]
  n4["SQLAlchemy models<br/><small>models.py</small>"]
  n5["SQLite<br/><small>placement.db</small>"]
  n0 --> n1
  n0 --> n2
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Application | `app.py` | All routes |
| Models | `models.py` | Users, drives, applications |
| Database | `database.py` | Engine and default admin |
| Templates | `templates/` | Pages for each role |
| Explanation | `PROJECT_EXPLANATION.md` | Line-by-line guide |

## Data flow

1. A company registers
2. Admin approves the company
3. The company creates a drive
4. Admin approves the drive
5. An eligible student applies, and the company updates the status

## Key design decisions

- Two approvals keep unknown recruiters away from students
- SQLAlchemy models keep the relations in one file

## Limitations and current status

**Status:** Completed - live tested locally

- The default admin password is in the code
- Approvals use GET links
- No emails are sent
- Applying does not check the drive's deadline or the minimum grade (`eligibility` is stored as text)
