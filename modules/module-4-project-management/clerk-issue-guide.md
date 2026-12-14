# Clerk guide: Writing your office's capstone Issues

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 4 — Mini-capstone · **For:** the office clerk(s) · **When:** before the workshop; Issues ready by **the day before the workshop (T−1)** · **You need:** a browser, your GitHub account (a member of the office's organization), and the list of participants with their GitHub usernames

In the workshop's mini-capstone, every participant does **one real task for your office** and files it in the office's private records repository on GitHub. You, the clerk, write the task list. This guide shows you how. You do **not** need to know GitHub yet: the office's **Issue form** asks for everything, one box at a time.

## What you are making

An **Issue** is a request slip, like a job order on a clipboard with room for discussion underneath. Each Issue asks **one person** to do **one task**, and names **one other person** to check it.

| You write (in the form) | Example |
|---|---|
| **Task** | Create the notice of meeting for the January faculty meeting |
| **Assignee** | The person who does it |
| **Reviewer** | The person who checks it and files it (merges it) |
| **Deliverable files and folder** | `meetings/2027-01-20-faculty-meeting/notice-of-meeting.md` |
| **Due date** | The end of the capstone: Day 2, 2:35 PM |
| **Done criteria** | What the reviewer checks before filing it |

During the capstone (Day 2, 1:35–2:35 PM), each participant opens their Issue, drafts the record with an AI assistant, checks it, and sends it to the reviewer. You watch the list and answer questions.

> [!CAUTION]
> **Data rule.** The repository is private, but **every member of the office can open every file**, and Git keeps old versions even after deletion. So an Issue never asks for home addresses, personal phone numbers, birthdates, civil status, photos of people without their consent, signatures, ID numbers, student records or grades (Data Privacy Act of 2012, RA 10173). **Ask for a CV, never a Personal Data Sheet (PDS).** Tick the form's **Data privacy** box to confirm this on every Issue. See the [data privacy one-pager](../../templates/data-privacy-one-pager.md).

## Before you start

- [ ] You **accepted the invitation** to the office's organization (GitHub emails it; it also shows at [github.com/settings/organizations](https://github.com/settings/organizations)).
- [ ] You can open the office's records repository and its **Issues** tab, and the organization's **Projects** → `Office tasks` board. The focal person set these up with the [focal-person setup guide](office-org-setup-guide.md).
- [ ] You have the **participant list with GitHub usernames**. Ask the focal person if you do not.

## Part 1: Plan the list (15 minutes)

1. **One Issue per participant,** including every clerk. A clerk's own Issue is written by a co-clerk or the office head, so that clerks can earn the certificate of completion too.
2. **Pick tasks the office really needs,** sized for **about 15 minutes** of work: one record, one file. Good choices:

   | Task | Form in your repository | Label |
   |---|---|---|
   | Notice of meeting for a specific meeting | `templates/notice-of-meeting.md` (FM-VSU-05) | `notice` |
   | Activity report or documentation summary for a specific meeting or activity | `templates/activity-report.md` (FM-VSU-14) or `templates/documentation-summary.md` | `documentation` |
   | Updated CV for the year (faculty and staff) | `templates/cv-template.md` | `personnel-records` |
   | Attendance sheet for a specific activity | `templates/attendance-sheet.md` (FM-VSU-07) | `documentation` |
   | Abridged minutes of a specific meeting | `templates/minutes-of-meeting.md` (FM-VSU-08) | `minutes` |
   | Accomplishment report for a specific month | `templates/accomplishment-report.md` (FM-VSU-13) | `report` |

   You can open every form in the [office-records template](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/tree/master/templates); your office's repository has the same files in its `templates/` folder.

3. **Every task includes something the AI drafts.** If the task is an upload (photos or scanned files), pair it with a written part: a documentation summary, an activity report or a list of the files. Every participant is scored on their prompt.
4. **One person per file.** Two people may work on the same meeting, but never on the same file. Give each meeting its own folder, `meetings/YYYY-MM-DD-short-name/`, and each CV its own folder, `personnel/cv/firstname-lastname/`.
5. **Pair reviewers by seat, both ways.** Seatmates review each other: if **A** reviews **B**'s Issue, then **B** reviews **A**'s. This is the workshop's usual pairing, and it matches the assignee and reviewer roles on the slides. If the number of participants is odd, make one group of three: **A** reviews **B**, **B** reviews **C**, and **C** reviews **A**. **These pairs sit together on Day 2:** send the list of pairs to the facilitators with your Issues at T−1, and they arrange the seats.

## Part 2: Write one Issue with the form (3 minutes each)

1. Open the office's records repository on github.com and click **Issues** → **New issue**. Choose **Office task** (click **Get started** if GitHub shows it).
2. Fill in every box except the optional notes. GitHub does not stop you from skipping a box in a private repository, so check them yourself. The grey example text in each box shows what to write. Use the participant's **GitHub username**, starting with `@`, for the assignee and the reviewer.
3. Tick the **Data privacy** box, then click **Create**.
4. On the right side of the new Issue, set three GitHub fields. The form cannot set them for you:
   - **Assignees:** choose the same person you typed as the assignee. GitHub lists only people who have **accepted** their invitation to the organization; if the person is not listed yet, leave it and set it after the T−2 check.
   - **Labels:** `office-task` is already there; add the label for the task type from the table in Part 1.
   - **Projects:** choose `Office tasks`. The card appears in **Todo** on the board. (If the focal person turned on the board's auto-add rule, the card may already be there.)
5. Read the Issue once more as if you were the assignee: could you start without asking anything?

> [!TIP]
> **Write the first Issue together with a facilitator,** on a call or in person, then copy its pattern for the rest. A facilitator also creates **one Issue live** during the workshop as a demonstration, so leave one participant's task for that if the facilitator asks.

## Part 3: Three worked examples

Copy these and change the details in brackets to your office's real meetings and people.

### Example 1: Notice of meeting (FM-VSU-05)

| Box | What to write |
|---|---|
| **Task** | Create the notice of meeting for the [January 2027] faculty meeting |
| **Related meeting or record** | [January 20, 2027] faculty meeting |
| **Assignee** | `@[assignee-username]` |
| **Reviewer** | `@[seatmate-username]` |
| **Deliverable files and folder** | Folder: `meetings/[2027-01-20]-faculty-meeting/` · File: `notice-of-meeting.md` (start from `templates/notice-of-meeting.md`, FM-VSU-05) |
| **Due date** | [Workshop Day 2 date], 2:35 PM |
| **Done criteria** | Follows the FM-VSU-05 layout with every field filled in · The agenda lists [approval of the previous minutes, the semester calendar, other matters] · Real names, date, time and venue typed in after the 5-point review |
| **Notes for the assignee** | The meeting is in [the department conference room] at [2:00 PM]; the head of office signs the notice. |
| **Labels** (sidebar) | `office-task`, `notice` |

Form: [`notice-of-meeting.md`](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/blob/master/templates/notice-of-meeting.md)

### Example 2: Documentation with an activity report (FM-VSU-14)

| Box | What to write |
|---|---|
| **Task** | Upload the documentation for the [records management seminar] and write its activity report |
| **Related meeting or record** | [Records management seminar, December 10, 2026] |
| **Assignee** | `@[assignee-username]` |
| **Reviewer** | `@[seatmate-username]` |
| **Deliverable files and folder** | Folder: `meetings/[2026-12-10]-records-management-seminar/` · Files: `activity-report.md` (start from `templates/activity-report.md`, FM-VSU-14) and, if you have consented photos, up to three photos in `documentation/` |
| **Due date** | [Workshop Day 2 date], 2:35 PM |
| **Done criteria** | Every FM-VSU-14 field is filled in · The narrative has three short paragraphs · The Documentation section lists each photo in the folder · Photos only of people who agreed |
| **Notes for the assignee** | Describe the seminar to the AI in your own words. Do not ask it to open the photos. |
| **Labels** (sidebar) | `office-task`, `documentation` |

Form: [`activity-report.md`](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/blob/master/templates/activity-report.md) · shorter alternative: [`documentation-summary.md`](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/blob/master/templates/documentation-summary.md)

### Example 3: Updated CV

| Box | What to write |
|---|---|
| **Task** | Submit your updated CV for [2027] for the office records |
| **Related meeting or record** | Office personnel records, [2027] |
| **Assignee** | `@[assignee-username]` |
| **Reviewer** | `@[seatmate-username]` |
| **Deliverable files and folder** | Folder: `personnel/cv/[firstname-lastname]/` · File: `cv-[2027].md` (start from `templates/cv-template.md`) |
| **Due date** | [Workshop Day 2 date], 2:35 PM |
| **Done criteria** | Uses every heading of the CV template · Trainings from the last three years are listed, newest first · No home address, personal phone number, birthdate, civil status, photo, signature or ID numbers |
| **Notes for the assignee** | Bring your current CV's list of degrees, positions and trainings. Leave out personal details. |
| **Labels** (sidebar) | `office-task`, `personnel-records` |

Form: [`cv-template.md`](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/blob/master/templates/cv-template.md)

## Part 4: Facilitator check (by T−1)

When every participant has an Issue (except the one held back for the live demo, if the facilitator asked), tell the facilitator co-owner. They check each Issue before the workshop: one task, one file, a named reviewer who is not the assignee, done criteria the reviewer can check, the right label, **Assignees** set (everyone accepted by T−2), the **Data privacy** box ticked, and nothing that breaks the data rule. Fix what they flag in the Issue itself: click **⋯** → **Edit** at the top of the Issue's description.

## Part 5: During the capstone (Day 2, 1:35–2:35 PM)

Keep the Issues list and the `Office tasks` board open side by side.

- **Answer questions in the Issue comments.** Participants ask there; reply in a comment so the answer stays with the task.
- **Keep the board current.** Each card should move from **Todo** to **In Progress** to **Done**. When a Pull Request is merged, its Issue closes and the card moves to **Done** by itself; drag any card that did not move.
- **An assignee is absent:** reassign the Issue. Change **Assignees** on the right to someone without a task, edit the **Assignee** line in the description, and tell the reviewer. If nobody is free, leave it for after the workshop.
- **A reviewer is absent or busy:** edit the **Reviewer** line in the description to another participant who has finished, and add a comment saying so. The assignee then chooses that person on their Pull Request.
- **Do your own Issue** as an assignee, like everyone else, using the [capstone guide](capstone-guide.md).

Your work as a clerk counts toward your score: the coach checks that the Issues you wrote are clear, labeled and assigned, with a reviewer, a due date and done criteria, and reads your replies in the comments.
