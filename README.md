# Campus Recruitment Manager

Connects students, recruiters and the placement cell in one approval flow.

<!-- demo:start -->
[![Watch the demo of Campus Recruitment Manager](./demo-thumbnail.jpg)](https://drive.google.com/file/d/1b98NssmlzGqGyXHP-SJtDJalXy6n7eB3/view)

**[Watch the video on Google Drive](https://drive.google.com/file/d/1b98NssmlzGqGyXHP-SJtDJalXy6n7eB3/view)** (3:14, AI voice) · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Completed - live tested locally
<!-- demo:end -->

## The problem

Placement cells track drives and applications in spreadsheets, and approvals get lost.

## What it does

- Student, company and admin roles
- Admin approval for companies and drives
- Eligibility check by CGPA
- Application status tracking
- Blacklist and activate accounts

## How it works

```mermaid
flowchart LR
    n00["Student<br/>Apply and track"]
    n10["Company<br/>Create drives"]
    n11["Placement cell<br/>Approve"]
    n20["Flask routes<br/>app.py"]
    n30["SQLAlchemy models<br/>models.py"]
    n40["SQLite<br/>placement.db"]
    n00 --> n10
    n00 --> n11
    n10 --> n20
    n11 --> n20
    n20 --> n30
    n30 --> n40
```

## Components

| Part | Where | What it does |
|---|---|---|
| Application | `app.py` | All routes |
| Models | `models.py` | Users, drives, applications |
| Database | `database.py` | Engine and default admin |
| Templates | `templates/` | Pages for each role |

## Design decisions

- Two approvals keep unknown recruiters away from students
- SQLAlchemy models keep the relations in one file

## Run it

```
pip install -r requirements.txt
python app.py
```

## Built with

Python, Flask, SQLAlchemy, SQLite, Bootstrap

## Known limits

- The default admin password is in the code
- Approvals use GET links
- No emails are sent

## Not in this repository

- The database: the app makes a new one when it starts
