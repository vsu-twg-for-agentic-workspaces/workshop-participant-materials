---
marp: true
theme: vsu-workshop
paginate: true
footer: Visayas State University · Capacity Building in AI Agents & Workflows
title: Module 1 — GitHub foundations and conventions
---

<!--
MODULE 1 SLIDE DECK · Day 1, 9:00–12:00

Covers the Opening (9:00–9:30), M1.1 (9:30–10:15), M1.2 Lab 1.2 (10:30–11:30)
and M1.3 (11:30–12:00) of training-design.md §6. Speaker notes sit in comments
like this one; they do not appear on the slides.

Build from the repository root (Node.js 18 or newer; the PDF step uses Chrome or Edge):

  npx @marp-team/marp-cli@4.5.1 modules/module-1-github-foundations/slides/slides.md --theme-set templates/marp-vsu-theme.css -o modules/module-1-github-foundations/slides/slides.html
  npx @marp-team/marp-cli@4.5.1 modules/module-1-github-foundations/slides/slides.md --theme-set templates/marp-vsu-theme.css --pdf --allow-local-files -o modules/module-1-github-foundations/slides/slides.pdf

Build the PDF while online so the theme fonts load. Present from the PDF if the venue Wi-Fi is weak.
All examples use sample data only.
-->

<!-- _class: title -->
<!-- _header: Day 1 · Module 1 -->
<!-- _paginate: skip -->

# GitHub foundations and conventions

## Capacity Building in Using AI Agents and Workflows in the University

Jomari Joseph A. Barrera · Kyle Anthony F. Nierras · Graeme Xyber N. Pastoril · DCST

<!--
9:00. Show this slide while participants settle. Facilitators introduce themselves in one sentence each.
-->

---

<!-- _class: divider -->
<!-- _header: Opening · 9:00–9:30 -->

# Welcome

Two days, one goal: let AI and GitHub carry your routine office work.

---

<!-- _header: Opening -->

# By the end of Day 2, you will be able to

- Keep your office files in one folder that remembers every change
- Ask an AI assistant to explain, draft, and revise your documents
- Write clear prompts and stay within a token budget
- Track tasks and review changes like a small team
- Check every AI answer before you use it

> No programming needed. If you can use Word or Google Docs, you are ready.

<!--
Read the outcomes in plain words. Stress "no programming".
-->

---

<!-- _header: Opening -->

# How we work together

- **Do first, explain after:** you try, then we explain
- **Seat buddy:** help each other before calling a coach
- **Small wins:** each part ends with something saved
- **Ask anytime:** there are no silly questions here
- **Phones on silent;** laptops open

<!--
Point out the seat pairing done at registration. Remind them the M1.3 buffer exists so nobody is left behind.
-->

---

<!-- _header: Opening · Data privacy -->

# One question before you paste anything

An AI chat box is like the counter of an office **outside VSU**. Whatever you hand over leaves your desk.

> **Could this text, alone or together with other details, point to a real person?**
> If **yes**, do not paste it. Change it first.

<!--
Matches templates/data-privacy-one-pager.md (M16). The puzzle-piece idea: one detail alone shows nothing; several together show the whole face (RA 10173, Sec. 3(g)).
-->

---

<!-- _class: two-column -->
<!-- _header: Opening · Data privacy -->

# Safe vs. unsafe to paste

### ❌ Do not paste

- Class lists with names and mobile numbers
- Grade sheets with student names
- Student, employee, or government ID numbers
- Medical certificates or counseling notes

### ✅ Paste this instead

- "Student A, Student B" with no contact details
- Five made-up rows ("Student 1: 1.75")
- A placeholder such as `[ID number]`
- "A student missed two sessions for a medical reason."

<!--
All examples are made up and come from the M16 card. Data Privacy Act of 2012 (RA 10173). The full card is handed out in Module 2.
-->

---

<!-- _header: Opening · Data privacy -->

# What to do instead

- Replace names with labels: "Student A", `[Name]`
- Delete numbers that point to one person
- Blur rare details: "a second-year student"
- Ask the AI to make sample data for you
- Share only what the task needs
- Fill in the real details yourself, by hand

> In this workshop, use **sample data only**. When unsure, do not paste.

<!--
Steps 1–6 of "What to do instead" in the M16 card. "Share only what the task needs" is RA 10173 Sec. 11(d): "adequate and not excessive".
-->

---

<!-- _header: Opening · Demo -->

# Watch an AI agent finish a small task

- We give an agent one plain-language request
- It reads the files in a folder
- It drafts a document and saves it
- We check the result with the 5-point checklist

> By Day 2, you will do this yourself.

<!--
"WOW" DEMO, 5 minutes. Suggested: in a sample repository, ask an agent (Claude Code, Copilot agent mode, or Antigravity) to "Create a one-page memo template for announcing office hours, following AGENTS.md." Show it reading AGENTS.md and saving the file. Use sample data only. Prepare a recorded fallback in case of Wi-Fi trouble.
-->

---

<!-- _class: divider -->
<!-- _header: M1.1 · 9:30–10:15 -->

# What is Git? What is GitHub?

A folder that remembers, and a place to keep it.

---

<!-- _header: M1.1 · Before and after -->

# One memo, two ways of keeping it

![w:960 Left, the traditional way: memo.docx, memo-final.docx, memo-final-v2.docx, memo-FINAL-revised.docx and an emailed copy, so nobody knows which is the latest or who changed what. Right, with Git and GitHub: one file, memo.md, with a history of three changes, newest on top, each with who and when, kept in one shared copy online](../../../assets/images/module-1/traditional-vs-git.svg)

<!--
Start on the left: "Does this look familiar?" Let them laugh at memo-FINAL-revised.docx. Ask: "Which one would you send to the Dean?" Nobody can be sure, and nobody knows who changed the venue or why.
Then the right: one file, and every saved change is listed with what changed, when, and who. The newest is on top. The old versions are not lost; they are in the history.
Name the two parts only now: the history is Git; the shared online copy is GitHub. The next slide puts names on them. All names and times are made up.
-->

---

<!-- _class: two-column -->
<!-- _header: M1.1 · Git vs. GitHub -->

# Track Changes, for a whole folder

### Git: the memory

Like **Track Changes** or a Google Docs **version history**, but for every file in a folder. It records who changed what, and when.

### GitHub: the online home

Like **Google Drive** for those folders. It stores them online, so your team can see, share, and review the work.

<!--
Activity (3 min): open any Google Doc → File → Version history. Ask: "What if every file in your office folder had this?" That is Git. GitHub is where the folder lives online.
-->

---

<!-- _header: M1.1 · Repository -->

# A repository is a folder that remembers

- One project, one repository ("repo")
- Holds your documents, templates, and images
- Remembers every saved version
- Lets you open any older version again
- Can be **private**: only you and those you invite

> Think of a filing cabinet that keeps a photocopy of every page you ever changed.

---

<!-- _header: M1.1 · Folder tree -->

# A good folder tree tells people where things are

![w:760 Folder window for dept-office-records: README.md, a docs folder opened to show leave-policy.md, office-hours-guide.md and meeting-minutes, then templates, data and assets folders, each with a plain description](../../../assets/images/module-1/folder-tree.svg)

<!--
Activity (3 min): participants draw their own office's tree on paper before they build it in the lab. Ask: "Where would a new staff member look for the leave form?"
-->

---

<!-- _header: M1.1 · README -->

# The README is the cover page of the binder

- **What** this repository is for
- **Why** it exists
- **What's inside:** the folders
- **How** to use it
- **Who** to contact

> GitHub shows `README.md` first, below the file list.

---

<!-- _header: M1.1 · Markdown -->

# Markdown: plain text with a few symbols

![w:960 Left, the Edit tab: # Office hours, ## Services, two lines starting with a hyphen, **Closed** on holidays, and [Office hours guide](docs/guide.md). Right, the Preview tab: a big heading, a smaller heading, two bullet points, Closed in bold, and a blue link](../../../assets/images/module-1/markdown-edit-preview.svg)

`#` big heading · `##` smaller heading · `-` bullet · `**bold**` · `[text](link)` link

<!--
This is what GitHub shows in Lab 1.2 Part D: the Edit tab on the left, the Preview tab on the right. Point at each green symbol on the left, then at what it becomes on the right.
Markdown "speed round", 10 minutes if time allows: cover the right half (or hold a sheet of paper over it) and ask participants what each line will look like, then reveal the Preview.
Tip for the lab: leave an empty line between a list and the next paragraph, or GitHub joins them.
-->

---

<!-- _header: M1.1 · Commit -->

# A commit is a snapshot with a note

![w:1000 Three snapshot cards on a timeline, the three commits from Lab 1.2. Each card shows what changed, the note, and who and when: Add data folder with sample contact list; Add office hours guide; Update README for department office records, the latest](../../../assets/images/module-1/commit-snapshots.svg)

Like pressing **Save**, and writing why. You can open any snapshot again later.

<!--
These are the exact three commits participants make in Lab 1.2, so the picture doubles as a preview of the lab.
Walk one card from top to bottom: what changed, the note (the commit message), and who saved it and when. Git records the files, the time, and the name by itself; the note is the only part you write.
Point at the timeline: each commit is a step, the newest on the right. Many small commits beat one big one, because each step can be understood, or undone, on its own.
"Add office hours guide" tells your future self what changed. The names and times are made up.
-->

---

<!-- _header: M1.1 · Branch -->

# A branch is a working copy

![w:1000 Three steps. 1, make a copy: the original memo is master, the main copy; a photocopy is your branch. 2, edit the copy: two lines change on the branch while master stays untouched. 3, merge back: master now has the changes and everyone sees them](../../../assets/images/module-1/branch-photocopy.svg)

In today's lab, you save directly to the main copy, `master`.

<!--
The analogy: you would not scribble on the only signed copy of a memo. You photocopy it, mark up the photocopy, and replace the original only when the changes are ready.
Step 1: master is the main copy that everyone sees; the branch is your copy. Step 2: you change the branch; master stays safe. Step 3: merge, and master now has your changes.
Keep this short; branches return in M1.3 (the line diagram) and in Module 4 (Pull Requests). The participant template's main branch is called master.
-->

---

<!-- _header: M1.1 · Memory and standards files -->

# Files that brief your AI assistant

- An `AGENTS.md` or `MEMORY.md` file is a **briefing sheet**
- Like notes you leave for a new staff member
- AI assistants read it on their own, before they work
- It sets the team's tone, names, and rules
- Everyone's AI then follows the same standards

> Your lab template already has a `MEMORY.md`. Leave it as it is; you use it in Lab 2.2.

<!--
Show this workshop repository's AGENTS.md for one minute: writing standards, naming rules, privacy rule. Discuss: "What would you write in a briefing sheet for your office?" Training design §8, Appendix A ("Memory file", "Standards file").
-->

---

<!-- _class: closing -->
<!-- _header: Break · 15 minutes -->
<!-- _paginate: skip -->

# ☕ Break

## 15-minute break · Lab 1.2 next

Please be signed in to GitHub when you return.

---

<!-- _class: divider -->
<!-- _header: M1.2 · Lab 1.2 · 60 min -->

# Lab 1.2: your office's first repository

60 minutes · web browser only · handout pages 1–6

---

<!-- _header: Lab 1.2 · Goal -->

# What you will make

- Your own **private** repository
- **4 folders:** `assets/`, `data/`, `docs/`, `templates/`
- A **README** that is your office's front page
- **3 commits** with clear messages

> 🔒 Sample information only. No real names, grades, ID or phone numbers.

<!--
Hand out the printed Lab 1.2 handout. Anyone without a GitHub account raises a hand; a coach helps them using the Pre-Workshop Kit (from their office's memorandum or the public workshop repository).
-->

---

<!-- _header: Lab 1.2 · Part A · 10 min -->

# Part A: copy the template

![w:1100](../../../assets/images/lab-1-2/01-use-this-template.svg)

Open the template link on your handout → **Use this template** → **Create a new repository**

<!--
Template: github.com/vsu-twg-for-agentic-workspaces/participant-repo-template (must be public before the workshop). A template is like a blank form your office photocopies.
-->

---

<!-- _header: Lab 1.2 · Part A -->

# Name it, then make it private

- **Name:** lowercase, hyphens: `dept-office-records`
- **Description:** one sentence
- **Include all branches:** leave **Off**
- **Visibility:** change **Public** to **Private**
- Click **Create repository**

> ⚠️ Public means anyone on the internet can see your files.

<!--
Walk the room at this step: the Public default is the most common mistake. Fix: Settings → Danger Zone → Change repository visibility → Private.
-->

---

<!-- _header: Lab 1.2 · Part B · 15 min -->

# Commit 1: add a `data/` folder

![w:900](../../../assets/images/lab-1-2/04-new-file-in-data-folder.svg)

**Add file** → **Create new file** → type `data/` then `office-contacts-sample.md`

<!--
GitHub keeps a folder only when it has a file inside, like an empty drawer with nothing to label. The slash must be a forward slash. Participants type the sample table from the handout: roles only, no real names.
-->

---

<!-- _header: Lab 1.2 · Part B -->

# Save it with a clear note

![w:640](../../../assets/images/lab-1-2/05-commit-message.svg)

**Commit changes...** → message: `Add data folder with sample contact list` → **Commit changes**

<!--
Keep "Commit directly to the master branch" selected. If GitHub suggests an AI-written message, replace it with their own words.
-->

---

<!-- _header: Lab 1.2 · Parts C and D · 25 min -->

# Commits 2 and 3

- **Part C:** in `docs/`, create `office-hours.md`
  - Message: `Add office hours guide`
- **Part D:** click the **pencil** on the README
  - Fill in your office's details; add `data/` and a link to your guide
  - Check the **Preview** tab
  - Message: `Update README for department office records`

<!--
Sample text for both files is in the handout. The link is [office hours guide](docs/office-hours.md); letter case matters.
-->

---

<!-- _class: two-column -->
<!-- _header: Lab 1.2 · Commit messages -->

# Write the note your future self needs

### ✅ Clear

- Add office hours guide
- Update README for department office records
- Add data folder with sample contact list

### ❌ Unclear

- Create office-hours.md
- update
- final changes v2

<!--
Rule: start with an action word (Add, Update, Fix, Remove), say what changed, keep it short.
-->

---

<!-- _header: Lab 1.2 · Checkpoint ✅ -->

# Show your seat buddy

- **4 folders:** `assets/`, `data/`, `docs/`, `templates/`
- **README** with title, purpose, contents, and a working link
- **Commits** count shows **4**: your 3 plus *Initial commit*

![w:640](../../../assets/images/lab-1-2/08-checkpoint-commit-history.svg)

<!--
Checkpoint from the handout. GitHub may show assets/images as one entry; that still counts as assets/.
-->

---

<!-- _header: Lab 1.2 · Stuck? -->

# If you are behind after 45 minutes

- Do Part A, then Part B, then Part D
- Leave out the guide link for now
- Finish Part C in the M1.3 buffer, then add the link
- Raise your hand any time; our floating coach will come to you

> Common fixes are in the table on the handout's last page.

---

<!-- _class: divider -->
<!-- _header: M1.3 · 30 min -->

# Conventions and the workflow

Small habits that keep a shared folder tidy.

---

<!-- _class: two-column -->
<!-- _header: M1.3 · Naming -->

# Name files so anyone can find them

### ✅ Good names

- `office-hours.md`
- `memo-template.md`
- `leave-request-form.md`

### ❌ Hard to find

- `Office Hours FINAL.md`
- `memo v2 copy.md`
- `new document (3).md`

<!--
Rule: lowercase, words joined by hyphens, a name that says what is inside. No "final", "v2", or "copy": the commit history already keeps the versions.
-->

---

<!-- _header: M1.3 · Sorting game -->

# Good or bad? Sort them with your buddy

- `travel-memo-template.md`
- `update`
- `Revise travel memo tone`
- `FINAL final v2.docx`
- `Fix broken link in README`
- `changes`

<!--
"Good vs. bad" sorting game, 5 minutes. Answers: good = travel-memo-template.md, Revise travel memo tone, Fix broken link in README. Bad = update, FINAL final v2.docx, changes. Ask why for each. One purpose per change: one commit should do one thing.
-->

---

<!-- _header: M1.3 · Branch and workflow -->

# The main copy stays safe

![w:1000 Diagram: master stays on top; a branch splits off, gets two edits, and merges back after review](../../../assets/images/module-1/branch-and-merge.svg)

- Work on a branch; merge when it is reviewed

<!--
Trace the diagram with a finger: branch off, make two changes, merge back. In Module 4 you do this with an Issue and a Pull Request. This workshop's own repository works the same way: every change has an issue, a branch, and a review.
-->

---

<!-- _header: M1.3 · Recap -->

# What you did this morning

- Made a private **repository** for your office
- Organized it into **folders**
- Wrote a **README** in **Markdown**
- Saved **3 commits** with clear notes
- Met **branches** and **briefing files** for AI

> Next, Module 2: your first AI assistant chat, in this same repository.

<!--
Use the remaining buffer to help anyone still finishing Lab 1.2. Stretch (facilitator demo only, if time allows): .gitignore, LICENSE, a GitHub Actions run.
-->

---

<!-- _class: closing -->
<!-- _header: Lunch · until 1:30 -->
<!-- _paginate: skip -->

# Thank you

## Back at 1:30 sharp · Optional open clinic, then Module 2 at 2:00

Questions? Raise your hand or find us at the front.
