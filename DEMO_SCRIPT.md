# Demo script: Campus Recruitment Manager

Video: [DEMO_VIDEO.mp4](./DEMO_VIDEO.mp4) (51 s, Live Web)

| Time | On screen | Narration |
|---|---|---|
| 0:00-0:08 | Title card | Campus hiring needs three groups to agree: students, companies, and the placement cell. This portal gives each one a clear role. |
| 0:08-0:14 | Architecture diagram | Companies post drives, the placement cell approves them, and only then can eligible students apply. |
| 0:14-0:21 | A company registers | A company signs up first. Its account stays locked until the placement cell approves it. |
| 0:21-0:27 | The placement cell approves | The admin signs in, sees the pending company and approves it. |
| 0:27-0:34 | The company posts a drive | Now the company can post a job drive, with a minimum grade and a deadline. |
| 0:34-0:44 | Approval, then a student applies | The drive needs approval too. After that, a student registers, opens the list of drives and applies. |
| 0:44-0:51 | How to run and status | It creates its own database on the first run. Change the default admin password before using it with real people. |

<!-- detailed-video:start -->
## Detailed video

Video: [DEMO_VIDEO_DETAILED.mp4](./DEMO_VIDEO_DETAILED.mp4) (3:14, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | The server never checks the deadline | A student could apply late, or with too low a grade, and the app would still accept it. Two checks are missing. |
| 0:07 | The problem, on the live app | On a campus, students, companies and the placement cell all need to agree. Usually, that means spreadsheets. |
| 0:14 | The problem, on the live app | Here, each group has its own place. First, a company signs up. Its account is locked until it is approved. |
| 0:21 | The problem, on the live app | The placement cell signs in, sees the new company, and approves it. |
| 0:26 | From job to application | Now the company posts a job, with a minimum grade and a deadline. |
| 0:31 | From job to application | The job needs approval too. After that, a student registers and applies. |
| 0:44 | What it can do | These are the main features. Student, company and admin roles. Admin approval for companies and drives. Eligibility check by CGPA. |
| 0:54 | What it can do | Also: application status tracking. Blacklist and activate accounts. |
| 0:59 | Architecture | Students, companies and the placement cell are the three roles. |
| 1:03 | Architecture | One Flask file holds all the routes. |
| 1:06 | Architecture | SQLAlchemy describes the tables as Python classes, and SQLite stores them. |
| 1:12 | One run, step by step | Here is one run, step by step. A company registers. Admin approves the company. The company creates a drive. |
| 1:21 | One run, step by step | Then: admin approves the drive. An eligible student applies, and the company updates the status. |
| 1:29 | How the code is organised | The code has 5 main parts: application, models, database, templates and explanation. |
| 1:36 | How the code is organised | The best place to start reading is the first one. Its job: all routes. |
| 1:41 | Two small guards | Two decorators protect the pages. One asks if you are signed in. The other asks for the right role. |
| 1:49 | Approved, or invisible | A new company starts as pending. It cannot publish anything on its own. |
| 1:54 | Approved, or invisible | The user and the company profile are saved together, so there is never one without the other. |
| 2:00 | Applying for a job | When a student applies, the server checks that the job is approved, and that this is the first application. |
| 2:07 | Applying for a job | But two checks are missing. It never looks at the deadline, or at the minimum grade. |
| 2:12 | Why the grade is hard to check | The grade is stored as plain text, so the program cannot compare it. A number column would solve this. |
| 2:20 | Size of the code | The whole project is about 1,616 lines. |
| 2:24 | Size of the code | It has no automated tests. The approval rules are clear, so tests for them would be short. |
| 2:31 | Design choices | Why is it built this way? Two approvals keep unknown recruiters away from students. |
| 2:37 | Design choices | Another choice: SQLAlchemy models keep the relations in one file. |
| 2:42 | What a reviewer should know | Approving something uses a simple link. A bad website could make the admin's browser open it. A form with a token is safer. |
| 2:51 | What a reviewer should know | The default admin password is in the code. |
| 2:54 | What a reviewer should know | And no emails are sent, so everyone has to check the site. |
| 2:59 | Run it yourself | To run it yourself, there are two commands. You find them in the README. |
| 3:03 | Run it yourself | Its status today: completed, live tested locally. |
| 3:08 | Closing card | Next: check the deadline and the grade on the server, then add tests. |

<!-- detailed-video:end -->
