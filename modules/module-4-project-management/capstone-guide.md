# Mini-capstone guide: Your office's real task list

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 4 — Mini-capstone · **Time:** Day 2, 1:35–2:35 (60 minutes, including a 2-minute show-and-tell) · **You need:** your laptop with Antigravity and GitHub CLI, your office's records repository on the laptop, and your Issue

In the capstone you run the whole workflow once, on a real task from your own office, from request to filing:

**Issue** (the request) → **Branch** (a safe copy) → **C-R-I-S-P prompt** (your instructions to the assistant) → **AI draft** → **5-point review** → **Commit and Pull Request** → **Review and merge**.

> **Scenario:** Your office now keeps its records in its own **GitHub organization**, a shared office space on GitHub, inside one **private records repository**. Before today, your office's **clerk** wrote **one Issue for each of you**: a real task such as a notice of meeting, a documentation summary, an activity report or your updated CV. Each Issue names who does the task and who checks it.

These are the six steps on the slides: Lab 4.2 practiced the Issue, branch, Pull Request and merge, and Modules 2–3 the prompt and the review. Only two things change: the work happens in **your office's repository**, and **the clerk writes the Issue**.

Your coach scores the **process**, not the polish. A plain notice that you reviewed carefully scores higher than a fancy one nobody checked.

> [!CAUTION]
> **Real task, placeholders in the prompt.** The repository is private, but **every member of your office can open every file**, **Git keeps every version** even after you delete something, and **Antigravity sends the files it reads to Google**. So:
>
> - The assistant drafts with **`[PLACEHOLDER]`s**. You type the real names, dates and venues into the file yourself, **after** the 5-point review, never into the prompt.
> - A **CV** holds professional content only: education, positions, trainings, publications. No home address, personal phone number, birthdate, civil status, photo, signature or ID numbers.
> - **Photos** go in only with the consent of the people in them, and you **never ask the assistant to open them**. Describe the event in your own words.
> - **Never** put student records, grades or other sensitive personal information in the repository. This is a requirement under the Data Privacy Act of 2012 (RA 10173). See the [data privacy one-pager](../../templates/data-privacy-one-pager.md).

## Roles

Every Issue names an **assignee** and a **reviewer**. The clerk pairs you, and you sit beside your pair on Day 2: **you review your seatmate's Issue, and your seatmate reviews yours** (or, in a group of three, the next person's). So each of you does both jobs: first your own task, then your seatmate's review.

| Assignee (does the task) | Reviewer (checks the task) | Clerk (keeps the list) |
|---|---|---|
| Reads the Issue, comments "Starting now", moves the card | Watches the Issue for questions | Wrote the Issues before the workshop |
| Makes the branch from the Issue | Opens the Pull Request when asked | Answers questions in Issue comments |
| Drafts with Antigravity, reviews, fills in real details | Checks the work against the Issue's **done criteria** | Keeps the `Office tasks` board current |
| Commits and opens the Pull Request | Comments, requests changes or approves | Names a new reviewer if one is absent |
| Answers review comments | Merges; checks the Issue closed | Also does their own Issue as an assignee |

**House rules** (many people work in one repository at the same time):

- **Write only the files and folder your Issue names.** Never edit `README.md`, `AGENTS.md`, `MEMORY.md`, anything in `templates/`, or another person's folder.
- **Never commit to `master`.** Always work on the branch made from your Issue.

## Before you start

**Before Day 2:**

- [ ] You **accepted the invitation** to your office's organization. GitHub emails it, and it also shows at [github.com/settings/organizations](https://github.com/settings/organizations). Invitations **expire after 7 days**; if yours did, tell your office's focal person.
- [ ] You are **signed in to GitHub CLI**: in PowerShell, `gh auth status` shows your account. If not, type `gh auth login` and follow Step 4 of the Pre-Workshop Kit.

**During the 1:20–1:35 break** (a coach can help):

- [ ] You are sitting beside **the reviewer named in your Issue**. If not, move now.

- [ ] **Put your office's repository on your laptop**, as in [Lab 2.2, Part A](../module-2-first-ai-assistant/lab-handout.md): on github.com, open your organization, then the records repository, and note its full name (the **organization** name, a slash, and the **repository** name). In **Documents**, make a new, empty folder with the repository's name. In Antigravity, **Create New Project** (the folder icon with a plus) → pick that folder → **Select Folder** → **Create**.
- [ ] **Ask the agent to clone it:** `Clone the GitHub repository <organization>/<repository> into this folder with GitHub CLI. Put the files directly in this folder, not in a new subfolder.` Check the command before you allow it: `gh repo clone <organization>/<repository> .` The office repository's name then shows above the message box, next to **master**.
- [ ] Antigravity's **approval mode** says **Request Review**, not **Turbo**.
- [ ] Antigravity's **Interface Layout** is **Software Engineering** (**Settings** → **General**). The simpler **Knowledge Work** layout hides the **Review** and **Commit** buttons.
- [ ] The **office board** opens: on github.com, open your organization, click **Projects** → `Office tasks`, then the board tab. Your Issue's card is in **Todo**.

> [!NOTE]
> **Using a different AI assistant?** If you already use another capable assistant (for example Claude, ChatGPT or Copilot), you may use it instead of Antigravity. Use the same C-R-I-S-P prompt and the same 5-point review. Switch to your branch first (Step 2), then save the file in the folder your Issue names. To commit, ask Antigravity: `Commit <your file> on my branch with the message "<your message>" and push it.` Check that the command names your branch, not `master`, before you allow it. Tell the coach which assistant you use.

## Step 1: Read your Issue (5 minutes) — Assignee

1. On github.com, open your office's repository and click **Issues**. Click your Issue: it is the one with your username under **Assignees**.
2. Read the four things you need, and find each one in the Issue:

   | In the Issue | What it tells you |
   |---|---|
   | **Assignee** | You. You do this task. |
   | **Reviewer** | The person who checks your work and merges it. You choose them in Step 5. |
   | **Deliverable files and folder** | The exact folder and file names to create. You write **only** these. |
   | **Done criteria** | What the reviewer checks. Your draft must meet every line. |

3. In the comment box at the bottom of the Issue, type `Starting now` and click **Comment**. If something in the Issue is unclear, ask here: the clerk answers in the comments.
4. Open the office board and drag your card from **Todo** to **In Progress**.

## Step 2: Create the branch (5 minutes) — Assignee

1. On your Issue, on the right, under **Development**, click **Create a branch** (1). Keep the suggested name and the source **master** (2). Under **What's next?**, keep **Checkout locally** (3). Click the copy icon beside the **Branch name** to copy it, then click **Create branch** (4).

   ![Creating the branch from the Issue: 1 Create a branch, 2 source master, 3 Checkout locally, 4 Create branch](../../assets/images/capstone/08-create-branch.png)

2. In **Antigravity**, in your office repository's project, ask the agent (paste your branch's name):

   `Switch this repository to the branch <branch name> from GitHub. Fetch it first. Do not change any files.`

   Check each command before you allow it: first `git fetch origin` (get the new branch from GitHub), then `git switch` or `git checkout` with your branch's name.

## Step 3: Prompt the assistant (15 minutes) — Assignee

1. In **Antigravity**, look at the branch name next to your project name, above the message box. It must show your branch's name, the one you copied in Step 2. If it still says `master`, stop and raise your hand.
2. Start a **new conversation** (one conversation per task keeps the assistant focused).
3. Write your prompt in the **C-R-I-S-P** parts: **C**ontext, **R**ole, **I**nstruction, **S**pecifics, **P**arameters ([prompt cheat sheet](../../templates/prompt-cheatsheet.md)). Type it as separate lines, using **Shift+Enter** for a new line. Pick the **starter for your task type** below and replace each `<…>` with the details from your Issue. Keep the **Parameters** line as it is. The forms are in your office repository's `templates/` folder; the same files are in the [office-records template](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/tree/master/templates).

   **Notice of meeting** (FM-VSU-05):

   ```text
   Context: I work in <office> at Visayas State University. This repository holds our office records; templates/notice-of-meeting.md is our working copy of the FM-VSU-05 Notice of Meeting.
   Role: Act as an office secretary who writes clear, formal notices.
   Instruction: Copy templates/notice-of-meeting.md to <folder from the Issue>/notice-of-meeting.md and fill it in for <the meeting named in the Issue>.
   Specifics: The proposed agenda is: <agenda items from the Issue>. Keep the form's layout and form code. Formal but friendly, one page.
   Parameters: Use [PLACEHOLDER] for real names, dates and venues; write only in <folder from the Issue>; do not edit any other file.
   ```

   **Documentation summary or activity report** (FM-VSU-14):

   ```text
   Context: I work in <office> at Visayas State University. This repository holds our office records; templates/activity-report.md is our working copy of the FM-VSU-14 Activity Report.
   Role: Act as an office staff member who writes short, factual activity reports.
   Instruction: Copy templates/activity-report.md to <folder from the Issue>/activity-report.md and draft it for this activity: <in your own words: what it was, who it was for, what happened>.
   Specifics: Three objectives as a, b, c; a narrative of three short paragraphs. Do not open, read or describe any photos.
   Parameters: Use [PLACEHOLDER] for real names, dates and venues; write only in <folder from the Issue>; do not edit any other file.
   ```

   For a **documentation summary**, use `templates/documentation-summary.md` and the file name `documentation-summary.md` instead.

   **Updated CV:**

   ```text
   Context: I work in <office> at Visayas State University. This repository holds our office records; templates/cv-template.md is our professional CV layout.
   Role: Act as a records officer who formats CVs consistently.
   Instruction: Copy templates/cv-template.md to <folder from the Issue>/cv-<year>.md and arrange these items under its headings: <your degrees, positions, trainings and publications as short lines, with no personal details>.
   Specifics: Newest items first in each table. Leave a section empty with one [PLACEHOLDER] row if I gave no items for it. Professional content only.
   Parameters: Use [PLACEHOLDER] for real names, dates and venues; write only in <folder from the Issue>; do not edit any other file.
   ```

   **Any other task** (attendance sheet, minutes, accomplishment report and others):

   ```text
   Context: I work in <office> at Visayas State University. This repository holds our office records; <the template the Issue names> is our starting form.
   Role: Act as <the office role that usually writes this record>.
   Instruction: <the Task line of the Issue>. Start from <the template> and save the result as <file and folder from the Issue>.
   Specifics: <the Done criteria from the Issue, one per sentence>.
   Parameters: Use [PLACEHOLDER] for real names, dates and venues; write only in <folder from the Issue>; do not edit any other file.
   ```

   The slide shows the notice of meeting starter, shortened to fit the screen. Copy your starter from this guide.

4. Send it once. When the agent says it is done, it lists the file it created. If it asks to allow a step, read what it will do and allow that one step only.
5. If something is missing or too long, send **one** follow-up that names the problem, for example: `Add "Approval of the previous minutes" as the first agenda item and keep the notice to one page.` Prompts that you improve once or twice score higher than a one-shot prompt.

## Step 4: Review the draft (8 minutes) — Assignee

An AI draft is like a first draft from a new staff member: useful, but you sign it, so you check it.

1. Click **Review** under the agent's reply to read the file. Go through the [5-point checklist](../../templates/ai-review-checklist.md):

   - ✅ **Facts** — Are names, dates, and figures correct? Does it match the Issue's done criteria?
   - ✅ **Sources** — Is anything cited that cannot be verified?
   - ✅ **Tone** — Does it fit our office and audience?
   - ✅ **Privacy** — Does it expose or request sensitive data?
   - ✅ **Ownership** — Have I read and edited it as *my* work?

2. Fix at least **one thing** by asking the assistant, because the file view is read-only (you cannot type in it). Name the fix in the same conversation, for example: `In <your file>, move the agenda under the meeting details and delete the closing paragraph I did not ask for.` Then click **Review** again to check: red lines were removed, green lines were added. Keep the `[PLACEHOLDER]`s while you talk to the assistant.
3. Leave the `[PLACEHOLDER]`s in the file for now. You type the real names, dates and venues on github.com in Step 5, so they never go into the chat.

## Step 5: Commit, fill in the real details, and open the Pull Request (12 minutes) — Assignee

1. In the **Review** panel, click the blue **Commit** button. Keep **Include unstaged changes** ticked. Check that the window says it will commit to **your branch**, not `master`, and that it lists only the file your Issue names.
2. Type a clear message that says what you did, such as `Add notice of meeting for the January faculty meeting`, and click **Commit**. When the button changes to **Push**, click it.
3. **Fill in the real details on github.com**, the same way you edited `README.md` in Lab 4.2, Part C. Open your office's repository on github.com, open the branch menu (it says **master**) and choose your branch. Open your file and click the pencil icon (**Edit this file**). Check that the branch name beside the file path is your branch and not **master**. Replace every `[PLACEHOLDER]` with the real names, dates and venues. Click **Commit changes…**, write `Fill in the real details`, choose **Commit directly to the … branch**, and click **Commit changes**.
4. Click **Compare & pull request** on the yellow bar. The description already holds the office's checklist:
   - Replace the comment after `Closes #` with your Issue number, for example `Closes #4`.
   - Under **What I did**, say which file you added.
   - Under **What I checked**, tick the five boxes you really checked.
5. On the right, click **Reviewers** and choose **the reviewer named in your Issue**. Click **Create pull request**.

![A Pull Request whose description says Closes #3, linked to the Issue under Development](../../assets/images/capstone/01-pull-request-closes-issue.png)

## Step 6: Review and merge your seatmate's work (10 minutes) — Reviewer

When your seatmate's Pull Request asks for your review, switch roles.

1. Open the Pull Request (it is under **Pull requests**, with **Review requested**). Open the linked Issue in a second tab so you can see its **done criteria**.
2. Click **Files changed** and read the file. Check it against **each line of the done criteria**, and check that it changes only the files the Issue names.
3. Leave at least one **useful** comment: say which done criterion is met or what is missing, not only "looks good".
4. Click **Review changes**:
   - Something missing? Choose **Request changes**, say exactly what to fix, and click **Submit review**. Add the `needs-revision` label to the Pull Request. Your seatmate fixes it with the pencil on github.com, on the same branch, and you review again.
   - Everything done? Choose **Approve** and click **Submit review**.
5. Click **Merge pull request** and **Confirm merge**. Check that the Issue closed by itself and that its card moved to **Done** on the board. If the card did not move, drag it.

## Show-and-tell (2 minutes, inside the 60)

The coach calls on two people at 2:33, one minute each. Step 6 ends then, even if a merge is still open. In one minute: what was your Issue, what did you improve after the first draft, and what did your reviewer catch?

## How the coach scores your work

The coach scores each person from their Issue, their prompt, their Pull Request, and the review they gave. Scoring is on **process**, not on polish.

| Criterion | 1: Beginning | 2: Developing | 3: Proficient | 4: Strong |
|---|---|---|---|---|
| **Issue & planning** | Missing | Vague title | Clear title and description | Clear, labeled, and assigned |
| **Prompt quality** | One-line prompt | Partially structured | Uses most C-R-I-S-P parts | Uses all parts and iterates |
| **Review of AI output** | None | Superficial | Checks facts and tone | Checks facts, tone, and privacy, and edits |
| **Commit & PR** | Unclear | Basic | Clear message and PR | Clear message, PR description, linked Issue |
| **Collaboration** | Passive | Some sharing | Active pairing | Gives useful review feedback |

> **Completion standard:** Score of **3 or higher** on at least 4 of 5 criteria to receive the certificate of completion; otherwise, a certificate of participation plus a follow-up coaching slot.

The wording is the same as on the slide. Because the clerk writes the Issues, the coach reads the evidence by role:

| Criterion | What the coach looks for |
|---|---|
| **Issue & planning** | **Assignee:** the branch was made from the Issue, you commented on the Issue, and the card moved to **In Progress**. **Clerk:** the Issues you wrote are clear, labeled and assigned, with a reviewer, a due date and done criteria. |
| **Prompt quality** | A C-R-I-S-P prompt built from the Issue's details, with at least one follow-up prompt |
| **Review of AI output** | The 5-point check, at least one edit, and the real details filled in after the review |
| **Commit & PR** | A clear commit message; a Pull Request description saying what you did and checked; `Closes #N`; the reviewer from the Issue requested |
| **Collaboration** | **As the reviewer:** a useful comment that checks the work against the done criteria; **Request changes** when needed; the merge. **Clerk:** also your replies in Issue comments. |

## Checkpoint ✅

Show the coach when every box is ticked:

- [ ] You commented on your **Issue** and moved its card to **In Progress**
- [ ] The **branch** was made from the Issue
- [ ] The prompt used the **C-R-I-S-P** parts, and you improved the draft at least once
- [ ] The draft passed the **5-point review**, with at least one edit, and the real details were typed in after it
- [ ] Your **Pull Request** has a clear message, `Closes #…`, and the reviewer from your Issue, and it is **merged**
- [ ] You **reviewed** your seatmate's Pull Request with a useful comment and merged it
- [ ] Both Issues are closed and their cards are in **Done**

## If you get stuck

- **Raise your hand** when you have a question or are stuck. Ask your seatmate first, then the coach. Questions about the task itself go in an Issue comment for the clerk.
- **Catch-up shortcut:** if you are behind at 2:03, skip the second prompt and go to Step 5 with the first draft after one fix, and type the real details there.

**Access and setup:**

| What you see | What to do |
|---|---|
| You cannot see the office organization or repository, or the invitation **expired** | Tell the coach. The focal person or the facilitator co-owner re-sends the invitation; accept it at [github.com/settings/organizations](https://github.com/settings/organizations). Meanwhile, follow your seatmate's screen. |
| Antigravity has **your own** Lab repository open instead of the office's, or the office repository is not on your laptop | Click **Create New Project** and pick the office repository's folder. If it is not on your laptop, clone it now (see **Before you start**). |
| The agent says your branch **does not exist** (for example `invalid reference`) | Check that you clicked **Create branch** on the Issue and copied the whole name. Ask the agent again: it must run `git fetch origin` before it switches. |
| The clone or the fetch fails with **not logged in** or **authentication** | GitHub CLI is not signed in. Open PowerShell, type `gh auth login`, and follow Step 4 of the Pre-Workshop Kit. |
| Antigravity still says `master`, or it shows an old project with **Missing Folder** | Stop and raise your hand. The coach opens the right folder with you. |
| **Push** is refused with a permission message, or you cannot create a branch | Your account may have **Read** instead of **Write** access. Tell the coach; the focal person or facilitator co-owner fixes the organization's member permission. |

**During the steps:**

| What you see | What to do |
|---|---|
| Someone **committed straight to `master`** | Raise your hand. A free private repository cannot block this, so the coach undoes the commit with you (the agent runs `git revert` on that commit and pushes it, after the coach checks the command) and you redo the work on your branch. |
| GitHub says your branch **has conflicts** | Someone else changed the same file. Check that you wrote only the file your Issue names. Raise your hand; the coach helps you resolve it. |
| Your **reviewer is absent** or busy | Comment on the Issue. The clerk names a new reviewer in the Issue; choose that person under **Reviewers** on your Pull Request. |
| There is no **Review** button under the agent's reply | Antigravity is in the simplified layout. Click **Settings** (bottom left) → **General** → **Interface Layout** → **Software Engineering**, then close Settings. |
| The agent changed files you did not ask for | Ask: "Undo your change to every file except `<your file>`." |
| **Commit** says it will commit to `master` | Stop. Ask the agent to switch to your branch first (Step 2), then commit. Your draft comes with you. |
| The pencil page on github.com shows **master** beside the file path | Stop. Open the branch menu, choose your branch, open the file again, then click the pencil. |
| **Push** asks you to sign in | Choose **Sign in with your browser**, approve, then click **Push** again. |
| There is no **Compare & pull request** bar | Click **Pull requests** → **New pull request**, choose your branch next to **compare**, and click **Create pull request**. |
| **Approve** is greyed out | You cannot approve your own Pull Request. The reviewer named in the Issue approves it. |
| You cannot move cards on the board | Tell the clerk; they move it for you. The rubric does not score the board. |
| Antigravity is not working | Open your branch on github.com, click **Add file** → **Create new file**, type the path from your Issue, paste the draft from another assistant, and commit to your branch. Tell the coach. |

## Appendix: Pair capstone (fallback)

When the cohort comes from several offices, when the office organization or its invitations were not ready two days before the workshop, or when the office prefers not to use an organization, the coach runs the earlier **pair** version instead: an event announcement template in Partner A's own repository. Its steps are in the [pair capstone appendix](capstone-pair-fallback.md). The rubric is the same.
