---
marp: true
theme: vsu-workshop
paginate: true
footer: Visayas State University · Capacity Building in AI Agents & Workflows
title: Module 4 — Project management and mini-capstone
---

<!--
MODULE 4 SLIDE DECK · Day 2, 11:30–2:45

Covers M4.1 project management (11:30–12:20), lunch (12:20–1:00), M4.2 Lab 4.2 (1:00–1:20), the break and set-up
(1:20–1:35), the mini-capstone with show-and-tell (1:35–2:35), and the closing (from 2:35) of training-design.md §7–8.
Speaker notes sit in comments like this one; they do not appear on the slides.

Sources:
- M4.1 topics and analogies: modules/module-4-project-management/README.md and training-design.md §8.
- Board follow-along: modules/module-4-project-management/capstone-board-setup.md (coach script).
- Lab slides summarize modules/module-4-project-management/lab-handout.md (Lab 4.2, issue #15).
- Capstone slides summarize modules/module-4-project-management/capstone-guide.md: the office capstone
  (issues #126 and #128). Each participant resolves one real office Issue written by the office's clerk,
  in the office's own GitHub organization, and reviews a seatmate's.
- Appendix slides after the closing summarize capstone-pair-fallback.md: the earlier pair capstone.
- Rubric and completion standard: training-design.md §11.2 (same wording as the capstone guide and
  capstone-scoring-sheet.md).
- Closing: training-design.md §11.3–11.4 and §14, and templates/participant-web-app-card.md.
  The web app sends no email: certificates are downloaded unsigned, and printed copies are signed in ink.

FACILITATORS, before delivery:
- Workshop web app (M20, #35): when it is live, replace the QR placeholder on the "Rate the workshop"
  slide with the QR code image and the short workshop link (`<frontend_url>?event=<event_id>`,
  web-app/README.md), then rebuild the HTML and PDF.
- Re-check the GitHub screens (Development > Create a branch, Projects > New view > Board, Manage access)
  within 1 week of delivery; GitHub changes its layout often.
- Office capstone: with the clerk, hold back one participant's Issue for the live demo on the Issues slide
  (training-design.md §5, T−1). Seats on Day 2 follow the clerk's list of reviewer pairs.
- Pair fallback: when the cohort spans several offices, the office organization or its invitations were not
  ready at T−2, or the office declined, use the pair wording in the break slide's notes, show "How we score",
  skip the other office capstone slides (up to "Show-and-tell"), and present the appendix after the closing
  instead. Then return to "Closing".

Build from the repository root (Node.js 18 or newer; the PDF step uses Chrome or Edge):

  npx @marp-team/marp-cli@4.5.1 modules/module-4-project-management/slides/slides.md --theme-set templates/marp-vsu-theme.css -o modules/module-4-project-management/slides/slides.html
  npx @marp-team/marp-cli@4.5.1 modules/module-4-project-management/slides/slides.md --theme-set templates/marp-vsu-theme.css --pdf --allow-local-files -o modules/module-4-project-management/slides/slides.pdf

Build the PDF while online so the theme fonts load. Present from the PDF if the venue Wi-Fi is weak.
All examples use sample data only.
-->

<!-- _class: title -->
<!-- _header: Day 2 · Module 4 -->
<!-- _paginate: skip -->

# Projects and the mini-capstone

## Capacity Building in Using AI Agents and Workflows in the University

Jomari Joseph A. Barrera · Kyle Anthony F. Nierras · Graeme Xyber N. Pastoril · DCST

<!--
11:30. Show while the room settles after the Module 3 Q&A. Last module of the workshop: today ends with the capstone, the evaluation form and a group photo.
-->

---

<!-- _class: divider -->
<!-- _header: M4.1 · 11:30–12:20 -->

# Organize the work

Sessions, boards, Issues, branches, and Pull Requests

---

<!-- _header: M4.1 · Goals -->

# Today, you will

- Keep one focused session per task
- Track work on a board: Todo to Done
- Turn requests into Issues
- Ask a partner to review before merging
- Run the whole workflow in the capstone

> One small office project, from request to filing.

<!--
11:30–11:32. Schedule: M4.1 until 12:20, lunch 12:20–1:00, Lab 4.2 1:00–1:20, break and set-up 1:20–1:35, capstone 1:35–2:35, closing from 2:35.
-->

---

<!-- _header: M4.1 · The workflow on one page -->

# From request to filing, in six steps

![w:1100 Six steps in a row, each with its office counterpart: 1 Issue, the request slip; 2 Branch, a photocopy to mark up; 3 Prompt and draft, instructions to an aide; 4 Review, checking before you sign; 5 Pull Request, routing for approval; 6 Merge, filing the official copy](../../../assets/images/module-4/workflow-strip.svg)

You already know steps 2 to 4. Today adds the **request** and the **approval**.

<!--
11:32–11:34. This is the map: the concept slides show this strip with their own step highlighted, and the capstone walks all six. Point at each box and its office counterpart. Branches came from Module 1; prompts and review from Modules 2 and 3. New today: Issues (step 1) and Pull Requests (steps 5 and 6).
-->

---

<!-- _header: M4.1 · First, add your partner -->

# Give your partner a key

- A private repository is a locked office
- Your partner needs a key: **collaborator**
- Open your Lab 1.2 repository → **Settings**
- **Collaborators** → **Add people**
- Type your partner's username → **Add**
- Raise your hand if **Confirm access** blocks you

<!--
11:34–11:37. Do this before the concepts: Lab 4.2 at 1:00 expects each partner to be a collaborator already (capstone-board-setup.md, "Start of M4.1"). Confirm access is GitHub's safety check, like showing your ID before changing who may enter the office. Participants who sign in with Google may have no GitHub password; add the partner for them. The invitation is accepted in Lab 4.2, Part A.
FACILITATORS: a screenshot of Settings > Collaborators (sample account) would complete this slide; none exists yet in assets/images.
-->

---

<!-- _header: M4.1 · Sessions -->

# One session per task

![w:1000 The six-step workflow with step 3, Prompt and draft, highlighted](../../../assets/images/module-4/workflow-strip-draft.svg)

- Think of one meeting with one agenda
- A **session** is one conversation with the agent
- New task, new conversation: a clear desk

<!--
11:37–11:41. Links back to Module 3: the context window is the agent's desk; a long, mixed conversation fills the desk with papers for other tasks, costs tokens, and confuses the agent. You do this in the capstone, Step 3. Our own team does the same: AGENTS.md asks for one session per fix or task.
Ask: "What happens in a meeting with five agendas?" Take one answer.
-->

---

<!-- _header: M4.1 · Project board -->

# A board shows all the work at a glance

![w:1000 A board named Office tasks with three columns. Todo holds two Issue cards, In Progress holds Add office hours to the README, assigned to Partner A, and Done holds one closed card. An arrow shows a card moving to Done when its Issue closes](../../../assets/images/module-4/project-board.svg)

<!--
11:41–11:44. Analogy first: labeled folders on a shelf, or a whiteboard of sticky notes. On GitHub, a project can be a board: columns Todo, In Progress, Done; each card is one Issue. You build this board yourself in a few minutes.
Many AI tools also have "projects" that keep chats and files for one topic together (for example, one per office report). Same idea: label the folder, keep related work inside. Today we use GitHub's project board.
Office capstone: "Your office already has a board with the same name in its organization. Today you build your own to learn how; in the capstone you use the office's board."
-->

---

<!-- _header: M4.1 · Issues -->

# Issues: the request slip

![w:1000 The six-step workflow with step 1, Issue, highlighted](../../../assets/images/module-4/workflow-strip-issue.svg)

- An **Issue** is one piece of work, with a clear title
- A **label** sorts it, like a colored tab
- An **assignee** says who does it

<!--
11:44–11:48. Analogy first: a request slip on a clipboard, with room for discussion underneath. Example title from the lab: "Add office hours to the README". The Issue page itself appears on the Lab 4.2 slides. Never type student names, ID numbers or grades into an Issue (RA 10173).
Live demo Issue (office capstone): on the facilitator's screen, open the office repository > Issues > New issue > Office task, and fill in the held-back participant's task while the clerk reads out the details. Set Assignees, the label, and Projects > Office tasks. Say: "Your clerk already wrote one of these for each of you. Look for yours at the break." If time is short, do this at the capstone opening (1:35) instead.
-->

---

<!-- _header: M4.1 · Branches -->

# Branches: the photocopy from Module 1

![w:1000 Three steps from Module 1. 1, make a copy: the original memo is master, the main copy; a photocopy is your branch. 2, edit the copy while master stays untouched. 3, merge back: master now has the changes](../../../assets/images/module-1/branch-photocopy.svg)

New today: make the branch **from the Issue**, and GitHub links the two.

<!--
11:48–11:52. Recall, do not re-teach: "Who remembers this picture from yesterday morning?" Let a participant explain the three steps. The official copy, master, stays clean.
Making the branch from the Issue (Development > Create a branch) is what links them; Lab 4.2 Part C does this in the browser; in the capstone the agent then switches the laptop to it.
-->

---

<!-- _header: M4.1 · Pull Requests -->

# A Pull Request is a memo routed for signature

![w:1060 Four stations. 1, Partner A opens the Pull Request, with a routing slip that says Closes number 1. 2, Partner B reads Files changed: red lines removed, green lines added. 3, Partner B comments, then approves. 4, merge: the change is filed in master and Issue number 1 closes](../../../assets/images/module-4/pr-routing.svg)

<!--
11:52–11:57. Plain words: "Please review my changes before they go live." Walk the four stations. Green lines are added, red lines are removed. The words Closes, Fixes or Resolves followed by the Issue number link the PR to the Issue, so merging closes the Issue by itself. You cannot approve your own Pull Request.
-->

---

<!-- _header: M4.1 · Review and approval -->

# A second pair of eyes on AI output

![w:1000 Two review comments on the same Pull Request. Left, not useful: "Looks good!", which names nothing checked. Right, useful: it walks the 5-point check, Facts, Sources, Tone, Privacy, and Ownership, and asks to replace a full name and mobile number on line 6 with [Name] and [Contact number] before approving](../../../assets/images/module-4/review-comment.svg)

<!--
11:57–12:00. Same 5-point checklist as Modules 2 and 3 (templates/ai-review-checklist.md); this slide shows what it looks like inside a Pull Request. The reviewer leaves one useful comment, not only "looks good". In the capstone, you run the 5-point check on your own draft; your reviewer checks the Pull Request against the Issue's done criteria and leaves a comment like the useful one here.
-->

---

<!-- _header: M4.1 · Follow along (1 of 2) -->

![bg right:42% contain The Office tasks board with the View 2 tab and one Issue card in Todo](../../../assets/images/capstone/07-board-card-in-todo.png)

# Build your board with us

- **Profile** → **Projects** → **New project**
- **+ New view** → **Board** (opens **View 2**)
- **⋯** → **Settings** → name it `Office tasks`

> Your board is the **View 2** tab. Open it every time.

<!--
12:00–12:05. Follow-along from capstone-board-setup.md. New project opens an untitled TABLE (View 1) with no template; remind the room to click View 2. Switching View 1's layout to Board does not stay after a reload. The screenshot shows where you are heading: the View 2 tab and the columns.
-->

---

<!-- _header: M4.1 · Follow along (2 of 2) -->

![bg right:42% contain Manage access: Manage access, the partner's username, Role Write, and Invite](../../../assets/images/capstone/05-board-manage-access.png)

# Share it, then link it

- **Manage access** → partner's username
- Role: **Write** → **Invite**
- Repository → **Projects** → **Link a project**

<!--
12:05–12:10. Invite adds the partner at once; there is nothing to accept, and the partner may get an email about it. A board on a personal account is private by default; being a repository collaborator does not give access to it.
Office capstone: "In the capstone you will not need your own board: the office board is ready." (Lab 4.2 still uses the partner as a collaborator.)
-->

---

<!-- _header: M4.1 · Watch the card move -->

![bg right:42% contain Adding the Issue to the board: + Add item, the repository, and the Issue](../../../assets/images/capstone/06-board-add-item.png)

# Cards move as work gets done

- Point at **Todo** → **+ Add item**
- Type `#`, pick the repository and Issue
- Drag the card to **In Progress**
- Close the Issue: the card goes to **Done**

<!--
12:10–12:15. Demo on the facilitator board with the sample Issue. Typing only the Issue number in + Add item does nothing: type # first. Before M4.1, check Workflows: Item closed and Pull request merged are On. If the card does not move, check the Item closed workflow, then drag it.
Office capstone: "In the capstone the same thing happens on the office board when your reviewer merges."
-->

---

<!-- _header: M4.1 · The whole workflow -->

# Now you know every step

![w:1100 The six-step workflow from request to filing: Issue, Branch, Prompt and draft, Review, Pull Request, Merge](../../../assets/images/module-4/workflow-strip.svg)

Lab 4.2: steps 1, 2, 5 and 6 in the browser. Capstone: all six, with the AI.

<!--
12:15–12:18. The same strip as at 11:32. Ask a pair to say the six steps in their own office words ("request, photocopy, draft, check, route, file"). Lab 4.2 practices Issue, branch, Pull Request and merge without the AI; the capstone adds the C-R-I-S-P prompt and the 5-point review.
-->

---

<!-- _header: M4.1 · Stretch (demo only) -->

# Going further, later

- **Issue templates:** a pre-printed request form
- **Milestones:** a deadline for a group of Issues
- **Automation rules:** cards that move by themselves

> Watch only. You do not need these today.

<!--
12:18–12:20. Short facilitator demo if time allows; skip if the room is behind. Automation: the built-in "Item closed" workflow they just saw is one example.
-->

---

<!-- _class: divider -->
<!-- _header: M4.2 · Lab 4.2 · 1:00–1:20 -->

# Lab 4.2: Issues and a Pull Request

Your handout has every step. These slides are the map.

<!--
1:00. Hand out the printed Lab 4.2 handout (4 pages). Pairs sit together. Browser only: no Antigravity until the capstone. 20 minutes: A 2, B 4, C 5, D 3, E 6.
-->

---

<!-- _header: Lab 4.2 · Map -->

# Five parts, 20 minutes

| Part | What you do | Time |
|---|---|:-:|
| **A** | Accept your partner's invitation | 2 min |
| **B** | Create three Issues | 4 min |
| **C** | Make a branch and change a file | 5 min |
| **D** | Open a Pull Request | 3 min |
| **E** | Review your partner's and merge | 6 min |

Raise your hand if you have a question or get stuck.

<!--
Catch-up shortcut: if someone is behind at 1:05, they skip the third Issue and go straight to Part C.
-->

---

<!-- _header: Lab 4.2 · Parts A and B -->

![bg right:40% contain The New issue form: title, description, assignee, documentation label, and Create](../../../assets/images/capstone/04-new-issue.png)

# Parts A and B: accept, then plan

- **A:** open the GitHub email → **Accept invitation**
- **B:** **Issues** → **New issue**
- First title: `Add office hours to the README`
- Tick the **documentation** label
- Click **assign yourself** → **Create**
- Make two more Issues the same way

<!--
1:00–1:06. No email? Open github.com/OWNER/REPOSITORY/invitations while signed in, or check Spam. Other two titles in the handout: "Add a contact line to the README" and "Create a sample event announcement template". Check: 3 open Issues, each with a label and an assignee.
-->

---

<!-- _header: Lab 4.2 · Part C -->

![bg right:40% contain An Issue page showing the documentation label, the assignee, and the branch under Development](../../../assets/images/lab-4-2/01-issue-label-assignee-branch.png)

# Part C: branch from the Issue

- Open **Add office hours to the README**
- **Development** → **Create a branch**
- Keep the name and source **master**
- **Code** tab → choose your branch
- Edit `README.md`: add the office hours line
- **Commit directly to** your branch

<!--
1:06–1:11. The screenshot shows the result: the branch listed under Development on the Issue page. The line: "Office hours: Monday to Friday, 8:00 AM to 5:00 PM." (sample). Check the branch name beside the file path before editing; if it says master, do not commit. Leave Commit Email as it is.
-->

---

<!-- _header: Lab 4.2 · Part D -->

# Part D: open the Pull Request

- **Pull requests** → **Compare & pull request**
- Keep the title
- Description: `Closes #1` (your Issue number)
- **Reviewers** → choose your partner
- **Create pull request**

<!--
1:11–1:14. No yellow bar? New pull request, choose your branch next to compare. The Issue now shows under Development on the PR page.
-->

---

<!-- _header: Lab 4.2 · Part E -->

![bg right:40% contain A merged Pull Request with the approval, the merge, and the linked Issue marked Closed](../../../assets/images/lab-4-2/02-merged-pull-request.png)

# Part E: review and merge

- Open your **partner's** Pull Request
- **Files changed:** correct? Any personal data?
- **Review changes** → **Approve** + one comment
- **Merge pull request** → **Confirm merge**
- Check **Issues**: it closed by itself

<!--
1:14–1:20. Now you are Partner B in your partner's repository. Approve greyed out = you are on your own PR. If the Issue did not close, check that the description says Closes # and the number; close it by hand and raise your hand.
-->

---

<!-- _header: Lab 4.2 · Checkpoint -->

# Checkpoint: show your partner

- ✅ 3 Issues, each with a label and assignee
- ✅ A branch made from an Issue, with a commit
- ✅ Your PR says `Closes #…` and names your partner as reviewer
- ✅ You approved and merged your partner's
- ✅ The Issue closed automatically

> Not done yet? Raise your hand. Coaches come to you.

<!--
1:20. Walk the room and confirm. Anyone not finished completes it at the break. The office capstone does not use this collaborator access (everyone works in the office repository); only the pair fallback needs it, in Partner A's repository.
-->

---

<!-- _class: divider -->
<!-- _header: Break and set-up · 1:20–1:35 -->

# 15-minute break

Sit beside the reviewer named in your Issue. Clone your office's repository. Your Issue tells you your role.

<!--
1:20–1:35. Before people stand up: "You are the assignee on your own Issue and the reviewer on your seatmate's." Seats follow the clerk's list of reviewer pairs. During the break, each participant (capstone guide, "Before you start"): makes an empty folder in Documents named after the office repository, opens it in Antigravity (Create New Project), asks the agent to clone the office repository into it with GitHub CLI (gh repo clone organization/repository .), checks the approval mode says Request Review and the Interface Layout is Software Engineering, and opens the office board (organization > Projects > Office tasks). Coaches help anyone who cannot see the organization or whose invitation expired (the focal person or the facilitator co-owner re-sends it).
Pair fallback: say instead "Choose Partner A now: the capstone uses that person's repository", and present the appendix slides after the closing.
-->

---

<!-- _class: divider -->
<!-- _header: Mini-capstone · 1:35–2:35 -->

# Mini-capstone

Your office's real tasks, from Issue to merge

<!--
1:35. Hand out the printed capstone guide (8 pages). Coaches carry the scoring sheet (capstone-scoring-sheet.pdf). If the live demo Issue was not shown in M4.1, show it now (notes on the Issues slide).
-->

---

<!-- _header: Mini-capstone · Scenario -->

# Your office's real task list

- One real office task each, written as an Issue
- Your **clerk** wrote it, in **your office's repository**
- The assistant drafts with `[PLACEHOLDER]`s
- **You** type the real details after the review
- CVs: professional content only
- We score the **process**, not the polish

> A plain notice you checked beats a fancy one nobody did.

<!--
1:35–1:38, quickly: participants read the scenario, the scoring and the roles in their guide. Real tasks: a notice of meeting, a documentation summary, an activity report, an updated CV, and others.
Data rule (CAUTION box in the guide): every member of the office can open every file, Git keeps every version, and Antigravity sends the files it reads to Google. So: placeholders in the prompt; real names, dates and venues typed into the file after the 5-point review, never into the prompt; CVs hold professional content only (no home address, personal phone number, birthdate, civil status, photo, signature or ID numbers); photos only with the consent of the people in them, and the assistant never opens them; never student records, grades or other sensitive personal information (RA 10173).
House rules: write only the files and folder your Issue names; never commit to master.
Timing for the 60 minutes, following the guide's per-step minutes: scenario, scoring and roles 1:35–1:38; Step 1 1:38–1:43 (5 minutes); Step 2 1:43–1:48 (5); Step 3 1:48–2:03 (15); Step 4 2:03–2:11 (8); Step 5 2:11–2:23 (12); Step 6 2:23–2:33 (10); show-and-tell 2:33–2:35, inside the hour. The kickers show no minutes.
-->

---

<!-- _header: Mini-capstone · How we score -->

# What "Proficient" looks like

| Criterion | Aim for this (3: Proficient) |
|---|---|
| **Issue & planning** | Clear title and description |
| **Prompt quality** | Uses most C-R-I-S-P parts |
| **Review of AI output** | Checks facts and tone |
| **Commit & PR** | Clear message and PR |
| **Collaboration** | Active pairing |

**Certificate of completion:** 3 or higher on at least 4 of 5 criteria.

<!--
About a minute, before the steps start, so everyone knows how they are scored. Only the "3: Proficient" column is on screen; the full four-level rubric (1 Beginning to 4 Strong) is in the capstone guide and on the coaches' scoring sheet, with the same wording as training-design.md §11.2. Point out what earns a 4: a labeled and assigned Issue; all C-R-I-S-P parts plus one follow-up prompt; checking privacy too, and editing; a PR description with the linked Issue; giving useful review feedback.
Completion standard, quoted from training-design.md §11.2: "Score of 3 or higher on at least 4 of 5 criteria to receive the certificate of completion; otherwise, a certificate of participation plus a follow-up coaching slot." Say it kindly: the coaching slot is support, not a penalty. Unfinished today? The Week 1 online clinic can help.
The wording does not change; the clerk writes the Issues, so we read the evidence by role (capstone-scoring-sheet.md):
- Issue & planning: as assignee, a branch made from the Issue, a comment on the Issue, and the card moved to In Progress. For clerks, the Issues you wrote: clear, labeled and assigned, with a reviewer, a due date and done criteria.
- Prompt quality: a C-R-I-S-P prompt built from the Issue's details, with at least one follow-up prompt.
- Review of AI output: the 5-point check, at least one edit, and the real details filled in after the review.
- Commit & PR: a clear commit message; a PR description saying what you did and checked; Closes #N; the reviewer from the Issue requested.
- Collaboration: the review you give your seatmate as the named reviewer (a useful comment against the done criteria, Request changes when needed, the merge). Clerks: also your replies in Issue comments.
The board is not scored. Coaches enter the scores in the web app's Sheet before the evaluation form opens.
-->

---

<!-- _header: Mini-capstone · Roles -->

# Your Issue names your roles

| Assignee (does the task) | Reviewer (checks it) | Clerk (keeps the list) |
|---|---|---|
| Reads the Issue, branches | Named in the Issue | Wrote the Issues |
| Drafts, reviews, fills in | Checks the done criteria | Answers in comments |
| Commits, opens the PR | Comments, approves | Keeps the board current |
| Answers review comments | Merges | Names a new reviewer |

You do both: your own task first, then your seatmate's review.

<!--
Everyone is the assignee on their own Issue and the reviewer named in a seatmate's (in a group of three, the next person's). No swap round: everyone already does both jobs. Clerks also do their own Issue as assignees. Questions about the task itself go in an Issue comment for the clerk; the facilitator co-owner fixes permissions or re-sends invitations.
Using another assistant (Claude, ChatGPT, Copilot) is fine: same prompt, same review; switch to the branch first, save the file in the Issue's folder, then ask Antigravity to commit it on the branch and push.
-->

---

<!-- _header: Mini-capstone · Steps 1 and 2 -->

![bg right:40% contain The Create a branch window with source master and Checkout locally](../../../assets/images/capstone/08-create-branch.png)

# Steps 1–2: read your Issue, branch

- **Issues** → the one with you as **Assignee**
- Find the reviewer, files, and done criteria
- Comment `Starting now`; card to **In Progress**
- **Create a branch** → **Checkout locally**; copy its name
- Ask the agent: *Switch to the branch* `<name>` *from GitHub. Fetch it first.*
- Above the message box: not **master**

<!--
1:38–1:48 (Step 1, 5 minutes; Step 2, 5 minutes). Step 1 is reading the Issue, not creating one: assignee, reviewer, deliverable files and folder, done criteria. Unclear Issue? Ask in an Issue comment; the clerk answers there. The office board: organization > Projects > Office tasks.
The agent runs git fetch origin, then git switch (or git checkout) with the branch name; participants check both commands before allowing them. Branch not found: they copied part of the name or skipped Create branch, or the agent skipped the fetch. Wrong repository: the open Antigravity project must be the office repository's folder, not their own Lab repository. Not logged in: gh auth login in PowerShell (Kit Step 4). Push refused or no Create a branch: the account may have Read instead of Write access; the focal person or facilitator co-owner fixes it.
-->

---

<!-- _class: prompt -->
<!-- _header: Mini-capstone · Step 3 · C-R-I-S-P -->

# Prompt the assistant: a notice of meeting

```text
Context: I work in <office> at Visayas State University.
  templates/notice-of-meeting.md is our copy of the FM-VSU-05 form.
Role: Act as an office secretary who writes clear, formal notices.
Instruction: Copy templates/notice-of-meeting.md to <folder from the
  Issue>/notice-of-meeting.md and fill it in for <the meeting>.
Specifics: The proposed agenda is: <agenda items from the Issue>.
  Keep the form's layout and form code. Formal but friendly, one page.
Parameters: Use [PLACEHOLDER] for real names, dates and venues;
  write only in <folder from the Issue>; do not edit any other file.
```

<!--
1:48–2:03 (15 minutes). This is one starter, shortened to fit the screen: the notice of meeting (FM-VSU-05); the full wording is in the guide. The guide, Step 3, has the others: documentation summary or activity report (FM-VSU-14), updated CV, and "any other task" (attendance sheet, minutes, accomplishment report). Everyone uses the starter for their own task type and replaces each <…> with the details from the Issue. Keep the Parameters line as it is: placeholders for real names, dates and venues; write only in your Issue's folder; do not edit any other file.
Before sending: Antigravity shows the branch name (not master) next to the project name; start a NEW conversation (one session per task). Indented lines continue the same part. Copy from the printed guide, not the screen: each part is one line there, with Shift+Enter between parts. Send once; allow one step at a time. Then ONE follow-up that names the problem, e.g. "Add 'Approval of the previous minutes' as the first agenda item and keep the notice to one page." Iterating scores higher on the rubric.
-->

---

<!-- _header: Mini-capstone · Step 4 -->

# Step 4: review the draft

- Click **Review** under the agent's reply
- **You** run the 5-point check
- Does it meet every done criterion?
- Fix **at least one thing**: ask the agent
- Keep the `[PLACEHOLDER]`s for now

> An AI draft is a new staff member's first draft. You sign it.

<!--
2:03–2:11 (8 minutes). The assignee runs the 5-point check (Facts, Sources, Tone, Privacy, Ownership) on their own draft; the reviewer checks the work again in Step 6. The file view in Review is read-only (no typing, no Ctrl+S), so the fix goes to the agent in the same conversation; the [PLACEHOLDER]s stay in. The real details are typed in Step 5 with the pencil on github.com, never into the prompt (#133).
No Review button: Settings > General > Interface Layout > Software Engineering. If the agent changed other files: "Undo your change to every file except <your file>."
Catch-up shortcut: behind at 2:03? Skip the second prompt; go to Step 5 with the first draft after one fix, and type the real details there.
-->

---

<!-- _header: Mini-capstone · Steps 5 and 6 -->

![bg right:38% contain An office Pull Request: 1, the description says Closes #4, what was added in the meeting's folder, and the five checks ticked; 2, the reviewer named in Issue 4, with the Issue linked under Development; 3, Request changes with the needs-revision label, or Approve and Merge pull request](../../../assets/images/module-4/office-pull-request.svg)

# Steps 5–6: commit, review, merge

- **You:** **Commit** to your branch → **Push**
- **You:** real details with the pencil on github.com
- **You:** PR with `Closes #…`, your checks and reviewer
- **Reviewer:** check each done criterion; comment
- **Reviewer:** missing? **Request changes**
- **Reviewer:** **Approve** → **Merge**; card to **Done**

<!--
2:11–2:33 (Step 5, 12 minutes; Step 6, 10 minutes). The figure is drawn with sample data (assets/images/module-4/office-pull-request.svg); point at 1 (description), 2 (reviewer and linked Issue) and 3 (the reviewer's two choices). Replace it with a dated screenshot once the test organization exists (#126). Commit message example: "Add notice of meeting for the January faculty meeting". The Commit window must say your branch, not master, and list only the file your Issue names. If Commit says master: stop and ask the agent to switch to the branch first (the draft comes along). Push asks to sign in: Sign in with your browser. Real details: on github.com choose the branch in the branch menu, open the file, click the pencil (Edit this file), check the branch beside the file path is not master, replace every [PLACEHOLDER], Commit changes with "Fill in the real details" and Commit directly to the branch, as in Lab 4.2 Part C. The PR description already holds the office checklist: fill in Closes # with the Issue number, say what you did, tick what you really checked.
Reviewer: open the linked Issue in a second tab to see its done criteria; leave a useful comment that says which criterion is met or what is missing. Something missing: Request changes with exactly what to fix, and add the needs-revision label; the assignee fixes it with the pencil on github.com, on the same branch. Then Approve, Merge pull request, Confirm merge; check that the Issue closed and its card is in Done (drag it if not).
Reviewer absent: the assignee comments on the Issue and the clerk names a new reviewer. A commit straight to master cannot be blocked on a free private repository: the coach reverts it with the participant (the agent runs git revert on that commit and pushes; the coach checks the command first), and the participant redoes the work on the Issue branch.
-->

---

<!-- _header: Mini-capstone · Show-and-tell -->

# Show-and-tell: two people

- What was your Issue?
- What did you improve after the first draft?
- What did your reviewer catch?

<!--
2:33–2:35, inside the capstone's 60 minutes (training-design.md §7): call on two people only, one minute each. The show-and-tell is part of the hour, so Step 6 ends at 2:33. Coaches finish scoring from the Issue, the prompt, the Pull Request and the review each person gave.
-->

---


<!-- _class: divider -->
<!-- _header: Closing · 2:35–2:45 -->

# Closing

Evaluation, certificates, next steps, and a group photo

---

<!-- _header: Closing · Two days -->

# What you can do now

- ✅ Keep your office files in one folder that remembers every change
- ✅ Ask an AI assistant to explain, draft, and revise your documents
- ✅ Write clear prompts and stay within a token budget
- ✅ Track tasks and review changes like a small team
- ✅ Check every AI answer before you use it

> Yesterday morning these were promises. Today you did each one.

<!--
2:35, under a minute. These are the five outcomes from the Day 1 opening slide ("By the end of Day 2, you will be able to"), now ticked. Point at each and name where they did it: Lab 1.2, Lab 2.2, Lab 3.2, Lab 4.2 and the capstone, and the 5-point check in every lab.
-->

---

<!-- _header: Closing · Rate the workshop -->
<!-- _class: two-column -->

# Rate the workshop

### Scan or open

**[ QR code: add when the web app is live ]**<br>Link: `____________________`

### Then, in 3 minutes

- Tap **Workshop evaluation (Day 2)**
- Type your registered email
- Rate 1–5 and confirm your name
- Tap **Submit evaluation**

<!--
2:35–2:39. PLACEHOLDER until the workshop web app (M20, #35) is live: replace the bold line with the QR code image and the blank with the short workshop link (<frontend_url>?event=<event_id>), then rebuild. Only participants marked present can submit; "We could not find an attendance record" means see a facilitator. Fallback if the app fails: printed evaluation forms (training-design.md §11.4).
-->

---

<!-- _header: Closing · Your certificate -->

# Getting your certificate

- Submitting the form makes it ready
- **Check my certificate:** email **and** full name
- Download or print the **unsigned** PDF
- Signed copies: printed and signed in ink
- The website sends **no email**

<!--
2:39–2:40. Tell the room how signed copies will reach them (pick-up point or office). If "Check my certificate" finds nothing: the email and name must match registration, and the coach may still be entering scores; try again later. Anyone can check a certificate's control number on the Verify page.
-->

---

<!-- _header: Closing · Next steps -->

# After today

- **Week 1:** optional online clinic
- **Weeks 2–4:** help channel; replies in 2 working days
- **Day 30:** a 3-question survey by email
- **Month 2–3:** "Automating one real task in your office"
- **Monthly:** community of practice drop-in

> Pick one office task this week and try the workflow.

<!--
2:40–2:42. Source: training-design.md §14. The Day 30 survey is one email sent by hand to everyone in BCC. Share the slides, repository template and follow-up kit today.
-->

---

<!-- _class: closing -->
<!-- _header: Group photo -->
<!-- _paginate: skip -->

# Thank you

## Group photo · Push your work before you leave

Visayas State University · TWG for Agentic Workspaces

<!--
2:42–2:45. Group photo. Remind everyone to push their work. Collect any printed evaluation forms if the fallback was used.
-->

---

<!-- _class: divider -->
<!-- _header: Appendix · Pair capstone · Fallback only -->

# Appendix: pair capstone

Fallback only. An event announcement template, from Issue to merge, in Partner A's repository.

<!--
Use these slides only for the pair fallback (capstone-pair-fallback.md): when the cohort spans several offices, when the office organization or its invitations were not ready at T−2, or when the office declined. Then skip the office capstone slides and present this appendix from 1:35, and return to "Closing" at 2:35.
At the 1:20 break, say instead: "Choose Partner A now: the capstone uses that person's repository. Partner A opens it in Antigravity before 1:35." (In Lab 4.2 everyone was both.) During the break, Partner A opens the Lab 1.2 repository in Antigravity and checks the approval mode says Request Review and the Interface Layout is Software Engineering. Coaches help anyone whose board is not set up yet.
1:35: hand out the printed pair fallback (7 pages). The rubric and the "How we score" slide are the same as for the office capstone: show that slide, then continue here.
-->

---

<!-- _header: Appendix · Pair capstone · Scenario -->

# Your office needs a template

- A reusable **event announcement template**
- Plus a short **guide for staff**
- Work in pairs, in **Partner A's** repository
- Invent the event, date, and contact
- We score the **process**, not the polish

> A plain template you checked beats a fancy one nobody did.

<!--
Pair fallback only. Timing (the pair guide's own minutes, inside 1:35–2:35): Steps 1–2 by 1:48, Step 3 by 2:03, Step 4 by 2:11, Steps 5–6 by 2:33, show-and-tell 2:33–2:35. Sample data only (RA 10173): no real names or ID numbers in the prompt or the files.
-->

---

<!-- _header: Appendix · Pair capstone · Roles -->
<!-- _class: two-column -->

# Two roles, one repository

### Partner A: owner

- Creates the Issue and branch
- Drafts with Antigravity, commits
- Opens the Pull Request
- Answers review comments

### Partner B: reviewer

- Watches the Issue and the board
- Reviews with the 5-point checklist
- Approves the Pull Request
- Merges; checks the Issue closed

<!--
Pair fallback only. If there is time at the end, swap roles in Partner B's repository for a second round. Using another assistant (Claude, ChatGPT, Copilot) is fine: same prompt, same review; ask Antigravity to commit on the branch and push.
-->

---

<!-- _header: Appendix · Pair capstone · Steps 1 and 2 -->

![bg right:40% contain The Create a branch window with source master and Checkout locally](../../../assets/images/capstone/08-create-branch.png)

# Steps 1–2: Issue and branch

- Issue: `Create event announcement template`
- Description, **assignee**, **documentation** label
- Add it to the board in **Todo**
- **Create a branch** → **Checkout locally**; ask the agent to switch to it
- Check the branch above the message box is not **master**
- Drag the card to **In Progress**

<!--
Pair fallback only, 1:38–1:48. Description example: "A template with blanks for the event name, date, time, place and contact, plus a one-page guide for staff." Branch not found: copy the whole name from the Create a branch window, and make sure the agent runs git fetch origin before it switches.
-->

---

<!-- _class: prompt -->
<!-- _header: Appendix · Pair capstone · Step 3 · C-R-I-S-P -->

# Prompt the assistant

```text
Context: I work in a university department office.
  This folder holds our office records, templates and guides.
Role: Act as an office assistant who writes clear, friendly notices.
Instruction: Create docs/event-announcement-template.md, a fill-in template
  for announcing a department event, and docs/event-announcement-guide.md,
  a short guide for staff on how to use it.
Specifics: Use plain language, mark every blank as [PLACEHOLDER],
  and keep each file under one page.
Parameters: Write only these two files. Do not edit any other file.
  Use only sample details, never real personal data.
```

<!--
Pair fallback only, 1:48–2:03. Before sending: Antigravity shows the branch name (not master) next to the project name; start a NEW conversation (one session per task). Indented lines continue the same part. Copy from the printed pair fallback, not the screen. Send once; allow one step at a time. Then ONE follow-up that names the problem, e.g. "Shorten the guide to five steps and add a line about accessibility support." Iterating scores higher on the rubric.
-->

---

<!-- _header: Appendix · Pair capstone · Step 4 -->

# Step 4: review the draft together

- Click **Review** under the agent's reply
- Partner B leads the 5-point check
- Is the sample event clearly a sample?
- Any real names, IDs, or contacts?
- Partner A fixes **at least one thing**
- Ask the agent; check it in **Review**

> An AI draft is a new staff member's first draft. You sign it.

<!--
Pair fallback only, 2:03–2:11. The file view in Review is read-only (no typing, no Ctrl+S), so Partner A names the fix to the agent in the same conversation, then clicks Review again. No Review button: Settings > General > Interface Layout > Software Engineering. If the agent changed other files: "Undo your change to the other files and keep only the two new ones."
-->

---

<!-- _header: Appendix · Pair capstone · Steps 5 and 6 -->

![bg right:38% contain A Pull Request whose description says Closes #3, linked to the Issue under Development](../../../assets/images/capstone/01-pull-request-closes-issue.png)

# Steps 5–6: commit, review, merge

- **A:** **Commit** to your branch → **Push**
- **A:** Pull Request: what you added and checked
- **A:** `Closes #…` and Partner B as reviewer
- **B:** one useful comment → **Approve**
- **B:** **Merge**; Issue closes, card goes to **Done**

<!--
Pair fallback only, 2:11–2:33. Commit message example: "Add event announcement template and staff guide". If Commit says master: stop and ask the agent to switch to the branch first (the draft comes along). Push asks to sign in: Sign in with your browser. Request changes is fine too: Partner A fixes and commits again.
Catch-up shortcut: behind at 2:03? Skip the second prompt and the swap round; go to Step 5 after one fix.
-->

---

<!-- _header: Appendix · Pair capstone · Show-and-tell -->

# Show-and-tell: one minute per pair

- What was your Issue?
- What did you improve after the first draft?
- What did your partner's review catch?

<!--
Pair fallback only, 2:33–2:35: call on two pairs only, one minute each. Coaches finish scoring from the Issue, the prompt, the Pull Request and its review. Then go back to the "Closing" divider.
-->
