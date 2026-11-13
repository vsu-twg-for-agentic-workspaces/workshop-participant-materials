# Lab 1.2: Create a repository, folder tree, and README

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 1 — GitHub Foundations & Conventions · **Time:** Day 1, after the morning break (60 minutes) · **You need:** a web browser only

A **repository** is a shared folder that remembers every change. Each saved change is a **commit**: a snapshot of your files with a short note that says what you did. In this lab you make your own repository for your office, organize it into folders, and save three changes with clear notes.

## Objective

By the end of this lab you will have your own **private** repository with **4 folders**, a **README** that works as your office's front page, and **3 commits** with clear messages.

## Before you start

- [ ] You are signed in to GitHub. If you do not have an account yet, raise your 🔴 red card; a coach will help you set one up using the Pre-Workshop Kit (from your office's memorandum or the public workshop repository).
- [ ] You use Chrome, Edge, or Firefox on a laptop.
- [ ] You know your office's name and two or three things it does.

> [!CAUTION]
> **Use sample information only.** Never type real student records, grades, ID numbers, phone numbers, or home addresses into your repository. This is a requirement under the Data Privacy Act of 2012 (RA 10173). The examples in this handout are samples you may copy.

> [!NOTE]
> Your GitHub home page may show a **Join GitHub Education** banner. Close it for now; we cover GitHub Education in Module 2.

## Part A: Make your own copy of the template (10 minutes)

A **template** is like a blank form your office photocopies: everyone starts from the same layout, then fills in their own details.

1. Open the workshop template: <https://github.com/vsu-twg-for-agentic-workspaces/participant-repo-template>
2. Click the green **Use this template** button (boxed in blue below), then **Create a new repository** if a menu appears.

   ![The template page with the Use this template button at the top right](../../assets/images/lab-1-2/01-use-this-template.svg)

3. Fill in the form:
   - **Owner:** your own username (it is already selected).
   - **Repository name** (1 in the picture): short, lowercase, words joined with hyphens. Example: `dept-office-records`, or your office's short name such as `registrar-forms`.
   - **Description:** one sentence. Example: *Sample forms, guides, and records for a VSU department office.*
   - **Include all branches:** leave it **Off**.

   ![The General section with the repository name filled in](../../assets/images/lab-1-2/02-create-repository-details.svg)

4. Under **Choose visibility**, change **Public** to **Private** (2), then click **Create repository** (3).

   ![Visibility set to Private, and the Create repository button](../../assets/images/lab-1-2/03-create-repository-visibility.svg)

> [!IMPORTANT]
> GitHub selects **Public** by default, which means anyone on the internet can see your files. Choose **Private** so that only you, and people you invite, can see your office's work.

Your new repository opens. It already has three folders (`assets/`, `docs/`, `templates/`) and two files. `README.md` is the front page you will fill in. `MEMORY.md` is a briefing sheet for AI assistants, like the notes you leave for a new staff member; leave it as it is, because you use it in Lab 2.2.

## Part B: Commit 1 — add a `data/` folder (15 minutes)

GitHub keeps a folder only when there is a file inside it, the way an empty drawer in a filing cabinet has nothing to label. So you create the folder and its first file in one step.

1. On your repository's main page, click **Add file** → **Create new file**.
2. In the file name box, type `data/`. The slash turns `data` into a folder. Then type the file name `office-contacts-sample.md`.

   ![The editor with data/ turned into a folder and the sample contact list typed in](../../assets/images/lab-1-2/04-new-file-in-data-folder.svg)

3. In the large box, type this sample list. List roles only, never real names or phone numbers.

   ```markdown
   # Office contacts (sample)

   > Sample data only. No real names, phone numbers, or personal emails.

   | Role | Handles | Where to find |
   |---|---|---|
   | Department Head | Approvals and signatures | Department office |
   | Department Secretary | Forms, memos, and schedules | Front desk |
   | Records Officer | Filing and document requests | Records room |
   ```

4. Click **Commit changes...** (top right). In the window that opens, type `Add data folder with sample contact list` in the **Commit message** box (1). Leave **Extended description** empty.

   ![The Commit message box at the top of the Commit changes window](../../assets/images/lab-1-2/05-commit-message.svg)

5. Keep **Commit directly to the `master` branch** selected, then click **Commit changes** (2). A **branch** is like a working copy of your folder; `master` is the main copy that everyone sees.

   ![The bottom of the window with Commit directly to the master branch selected and the Commit changes button](../../assets/images/lab-1-2/06-commit-changes-button.svg)

> [!TIP]
> GitHub may fill in a suggested message for you, written by its AI assistant. Replace it with your own words: you are the one who knows why you made the change. Leave **Commit Email** as it is.

## Part C: Commit 2 — add a guide in `docs/` (10 minutes)

1. Click your repository's name (top left) to go back to the main page, then open the **docs** folder.
2. Click **Add file** → **Create new file** and name the file `office-hours.md`.
3. Type a short guide for your office. Sample you may copy:

   ```markdown
   # Office hours and services
   This guide tells students and staff when the department office is open and what it can help with.

   ## Office hours
   | Day | Hours |
   |---|---|
   | Monday to Friday | 8:00 AM to 12:00 noon, 1:00 PM to 5:00 PM |
   | Weekends and holidays | Closed |
   ```

4. Click **Commit changes...**, type the message `Add office hours guide`, and click **Commit changes**.

## Part D: Commit 3 — make the README your office's front page (15 minutes)

The README is the first thing people see when they open your repository, like the cover page of a binder. You write it in **Markdown**: plain text with a few symbols for formatting. `#` makes a heading, `-` makes a bullet, and `[text](link)` makes a link.

1. Go back to the main page. Below the file list, click the **pencil icon** on the README box.
2. Replace the sample text under each heading with your office's details. Add `data/` to the Contents list and link to your new guide. Sample:

   ```markdown
   # Department Office Records
   Sample forms, guides, and records for a VSU department office.

   ## Purpose
   This repository keeps our office's guides, templates, and sample records in one place, with a history of every change.

   ## Contents
   - `docs/` — documents and guides, such as the [office hours guide](docs/office-hours.md)
   - `templates/` — reusable templates, such as memos
   - `data/` — sample records (sample data only, never real personal data)
   - `assets/` — images and other media

   ## How to use
   Open a folder to find what you need. Copy a template before you fill it in.

   ## Contact
   Department Secretary · Department Office · Department of Sample Studies
   ```

3. Click the **Preview** tab to check your page: headings appear in large text and your link appears in blue.
4. Click **Commit changes...**, type `Update README for department office records`, and click **Commit changes**.

### Writing a good commit message

A commit message is the note on a snapshot. Months from now, it tells you and your colleagues what changed without opening the files.

| ✅ Clear | ❌ Unclear | Why |
|---|---|---|
| Add office hours guide | Create office-hours.md | Says *what* the file is for, not only its name |
| Update README for department office records | update | Names the file and the change |
| Add data folder with sample contact list | final changes v2 | Version words belong in the history, not in messages |

Start with an action word (**Add**, **Update**, **Fix**, **Remove**), say what changed, and keep it short.

## Checkpoint ✅

Show your screen to your seat buddy or the coach when every box is ticked:

- [ ] **4 folders** on the main page: `assets/`, `data/`, `docs/`, `templates/`. GitHub may show `assets/images` as one entry; that is still the `assets/` folder.
- [ ] A **README** with your office's title, purpose, a Contents list that includes `data/`, and a working link to your guide (if you took the catch-up shortcut and skipped Part C, leave out the guide link for now)
- [ ] **3 meaningful commits**: click **Commits** (the clock icon above the file list) to see them. The count shows **4**: your three plus *Initial commit*, which GitHub made when it copied the template.

![The finished repository with four folders and the latest commit message](../../assets/images/lab-1-2/07-checkpoint-repository.svg)

![The commit history showing the three new commits above the initial commit](../../assets/images/lab-1-2/08-checkpoint-commit-history.svg)

## If you get stuck

- **Help cards:** put the 🟢 **green card** on your laptop when you finish a part, the 🟡 **yellow card** when you have a question, and the 🔴 **red card** when you are stuck.
- **Seat buddy:** ask the person next to you first; you are a team for this lab.
- **Floating coach:** Graeme Xyber N. Pastoril walks the room and goes to red cards first.
- **Catch-up shortcut:** if you are behind after 45 minutes, do Part A, then Part B (the `data/` folder and its file), then Part D (the README) without the guide link. Finish Part C during the M1.3 buffer, then add the link to your README.

| What you see | What to do |
|---|---|
| No **Use this template** button, or a "404" (page not found) page | Check that you are signed in, then open the template link again. |
| "Repository name already exists" | Add your office's short name, e.g. `dept-office-records-cas`. |
| You created the repository as **Public** | Open **Settings** → scroll to **Danger Zone** → **Change repository visibility** → **Private**. |
| The slash did not create a folder | Use a forward slash `/`, not a backslash `\`. |
| You misspelled the folder name | Click the start of the file name box and press **Backspace** to edit the folder part. |
| **Commit changes** is greyed out | Give the file a name, and type something in the file or change it. |
| The README link opens a "404" (page not found) page | Check the spelling and letter case: `docs/office-hours.md`. |
