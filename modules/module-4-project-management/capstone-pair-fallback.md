# Mini-capstone guide, appendix: Pair capstone (fallback)

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 4 — Mini-capstone · **Time:** Day 2, 1:35–2:35 (60 minutes, including a 2-minute show-and-tell) · **You need:** your laptop with Antigravity and GitHub CLI, and your partner

> [!NOTE]
> **Use this appendix only when your coach says so.** The usual capstone runs in your office's own GitHub organization ([capstone guide](capstone-guide.md)). Coaches switch to this pair version when the cohort comes from several offices, when the office organization or its invitations were not ready two days before the workshop, or when the office prefers not to use an organization. The scoring rubric is the same.

In the capstone you run the whole workflow once, like a small office project from request to filing:

**Issue** (the request) → **Branch** (a safe copy) → **C-R-I-S-P prompt** (your instructions to the assistant) → **AI draft** → **5-point review** → **Commit and Pull Request** → **Partner review and merge**.

> **Scenario:** Your office needs a reusable **event announcement template** plus a short **guide for staff** on how to use it.

Your coach scores the **process**, not the polish. A plain template that you reviewed carefully scores higher than a fancy one nobody checked.

> [!CAUTION]
> **Use sample information only.** Invent the event, the date, and the contact. Never type real names, ID numbers, or other personal data into a prompt or a file. This is a requirement under the Data Privacy Act of 2012 (RA 10173).

## Roles

You work in **one repository**: Partner A's. Partner A creates and drafts; Partner B reviews and merges. If the coach says there is time, swap roles in Partner B's repository for a second round.

| Partner A (owner of the repository) | Partner B (collaborator) |
|---|---|
| Creates the Issue and the branch | Watches the Issue and the project board |
| Drafts with Antigravity and commits | Reviews the draft with the 5-point checklist |
| Opens the Pull Request | Reviews and approves the Pull Request |
| Answers the review comments | Merges and checks that the Issue closed |

## Before you start

- [ ] Partner B is already a **collaborator** on Partner A's repository and accepted the invitation (Lab 4.2).
- [ ] Partner A has the repository **on the laptop and open in Antigravity** (Labs 2.2 and 3.2).
- [ ] Antigravity's **approval mode** says **Request Review**, not **Turbo**.
- [ ] Antigravity's **Interface Layout** is **Software Engineering** (**Settings** → **General**). The simpler **Knowledge Work** layout hides the **Review** and **Commit** buttons.
- [ ] Partner A has the **project board** `Office tasks` from Module 4, linked to the repository and shared with Partner B. If not, Partner A creates it now with the steps below (about 2 minutes).

> [!NOTE]
> **Using a different AI assistant?** If you already use another capable assistant (for example Claude, ChatGPT or Copilot), you may use it instead of Antigravity. Use the same C-R-I-S-P prompt and the same 5-point review. Switch to your branch first (Step 2), then save both files in the `docs` folder of your repository. To commit, ask Antigravity: `Commit both files on my branch with the message "<your message>" and push it.` Check that the command names your branch, not `master`, before you allow it. Tell the coach which assistant you use.

## Set up the board (Module 4, with the coach)

A project board is like a whiteboard with three columns of sticky notes: **Todo**, **In Progress**, **Done**. Each card is one Issue. Everyone creates one in Module 4; in the capstone you use Partner A's.

1. On github.com, click your profile picture → **Your profile** → **Projects** tab → **New project**. GitHub opens a new, untitled project as a table.
2. Click **+ New view** → **Board**. A tab named **View 2** opens with the columns **Todo**, **In Progress** and **Done**. This tab is your board: open it whenever this guide says "the board".
3. Click **⋯** (top right) → **Settings**. Under **Project name**, type `Office tasks` and click **Save changes**.
4. Still in **Settings**, click **Manage access** (1). Under **Invite collaborators**, type your partner's GitHub username and choose it from the list (2). Keep **Role: Write** (3) and click **Invite** (4). GitHub adds your partner right away. A board is private until you share it, even with a repository collaborator.

   > [!NOTE]
   > **Your partner may get an email from GitHub** saying they were added to `Office tasks`. They can open the board from the link in that email, or from the **Projects** tab of your repository. They do not need to accept anything.

   ![Manage access: 1 Manage access, 2 the partner's username, 3 Role: Write, 4 Invite](../../assets/images/capstone/05-board-manage-access.png)

5. Open your repository, click the **Projects** tab, then **Link a project**. Tick `Office tasks` and click **Save**.

## Step 1: Create the Issue (5 minutes) — Partner A

1. On github.com, open your repository, click **Issues** → **New issue**.
2. Type the title `Create event announcement template` (1). In the description (2), say what you need, for whom, and what counts as done (for example, "A template with blanks for the event name, date, time, place and contact, plus a one-page guide for staff").
3. On the right, click **assign yourself** under **Assignees** (3). Click **Labels** and tick **documentation** (4). Click **Create** (5).

   ![New issue form: 1 title, 2 description, 3 assignee, 4 documentation label, 5 Create](../../assets/images/capstone/04-new-issue.png)

4. Add the Issue to the board. Open the board, point at the **Todo** column, and click **+ Add item** (1). A box opens at the bottom of the page: type `#`, choose your repository (2), then choose the Issue (3).

   ![Adding the Issue to the board: 1 + Add item, 2 the repository, 3 the Issue](../../assets/images/capstone/06-board-add-item.png)

   The Issue's card appears in **Todo** on the **View 2** board:

   ![The Office tasks board: 1 the View 2 board tab, 2 the Issue card in Todo](../../assets/images/capstone/07-board-card-in-todo.png)

## Step 2: Create the branch (5 minutes) — Partner A

1. Open the Issue. On the right, under **Development**, click **Create a branch** (1). Keep the suggested name and the source **master** (2). Under **What's next?**, keep **Checkout locally** (3). Click the copy icon beside the **Branch name** to copy it, then click **Create branch** (4).

   ![Creating the branch from the Issue: 1 Create a branch, 2 source master, 3 Checkout locally, 4 Create branch](../../assets/images/capstone/08-create-branch.png)

2. A branch is a safe copy: working on it means your changes will not touch the official copy, called **master**. In **Antigravity**, ask the agent to switch to it. Paste your branch's name where it says `<branch name>`:

   `Switch this repository to the branch <branch name> from GitHub. Fetch it first. Do not change any files.`

   Antigravity shows each command before it runs it. Check them, then allow them: first `git fetch origin` (get the new branch from GitHub), then `git switch` or `git checkout` followed by your branch's name.

3. On the board, drag the card to **In Progress**.

> [!NOTE]
> Partner B does not need the branch on their laptop: they review on github.com. To work on a branch later, ask the agent the same way: "Switch this repository to the branch `<branch name>` from GitHub. Fetch it first."

## Step 3: Prompt the assistant (15 minutes) — Partner A, with Partner B reading along

1. In **Antigravity**, look at the branch name next to your project name, above the message box. It must show your branch's name, the one you copied in Step 2. If it still says `master`, stop and raise your hand.
2. Start a **new conversation** (one conversation per task keeps the assistant focused).
3. Write your prompt in the **C-R-I-S-P** parts: **C**ontext, **R**ole, **I**nstruction, **S**pecifics, **P**arameters. Type it as separate lines, using **Shift+Enter** for a new line. Use this sample, and change the wording to fit your office:

   ```text
   Context: I work in a university department office. This folder holds our office records, templates and guides.
   Role: Act as an office assistant who writes clear, friendly notices.
   Instruction: Create docs/event-announcement-template.md, a fill-in template for announcing a department event, and docs/event-announcement-guide.md, a short guide for staff on how to use it.
   Specifics: Use plain language, mark every blank as [PLACEHOLDER], and keep each file under one page.
   Parameters: Write only these two files. Do not edit any other file. Use only sample details, never real personal data.
   ```

4. Send it once. When the agent says it is done, it lists the two files it created. If it asks to allow a step, read what it will do and allow that one step only.
5. If something is missing or too long, send **one** follow-up that names the problem, for example: `Shorten the guide to five steps and add a line about accessibility support.` Prompts that you improve once or twice score higher than a one-shot prompt.

## Step 4: Review the draft (8 minutes) — Partner B leads, Partner A edits

An AI draft is like a first draft from a new staff member: useful, but you sign it, so you check it. Click **Review** under the agent's reply to read both files, then go through the **5-point checklist** ([`ai-review-checklist.md`](../../templates/ai-review-checklist.md)):

- ✅ **Facts** — Are names, dates, and figures correct? Is the sample event clearly a sample?
- ✅ **Sources** — Is anything cited that cannot be verified?
- ✅ **Tone** — Does it fit our office and audience?
- ✅ **Privacy** — Does it expose or request sensitive data?
- ✅ **Ownership** — Have I read and edited it as *my* work?

Partner A fixes at least **one thing** by asking the assistant, because the file view is read-only (you cannot type in it). Name the fix in the same conversation, for example: `In docs/event-announcement-guide.md, replace the sample venue with [PLACEHOLDER].` Then click **Review** again to check: red lines were removed, green lines were added.

## Step 5: Commit and open the Pull Request (12 minutes) — Partner A

1. In the **Review** panel, click the blue **Commit** button. Keep **Include unstaged changes** ticked. Check that the window says it will commit to **your branch**, not `master`.
2. Type a clear message such as `Add event announcement template and staff guide` and click **Commit**. When the button changes to **Push**, click it. To check, open your repository on github.com, click the **Code** tab, open the branch menu (it says **master**), and choose your branch. The `docs` folder shows the two new files.
3. On github.com, open your repository's **Pull requests** tab and click **Compare & pull request**. In the description, say what you added and what you checked, then add `Closes #` followed by the Issue number. Choose Partner B as **Reviewer** and click **Create pull request**.

![A Pull Request whose description says Closes #3, linked to the Issue under Development](../../assets/images/capstone/01-pull-request-closes-issue.png)

## Step 6: Review, merge, and update the board (10 minutes) — Partner B

1. Open the Pull Request and click **Files changed**. Read both files. Leave at least one **useful** comment: say what works or what to change, not only "looks good".
2. Click **Review changes**, choose **Approve** (or **Request changes** if you found a problem; Partner A fixes it and commits again), and click **Submit review**.
3. Click **Merge pull request** and **Confirm merge**. Check that the Issue closed by itself and that its card moved to **Done** on the board. If the card did not move, drag it.

## Show-and-tell (2 minutes, inside the 60)

The coach calls on two pairs at 2:33. Each pair says, in one minute: what was the Issue, what did you improve after the first draft, and what did your partner's review catch?

## How the coach scores your work

The coach scores each pair from the Issue, the prompt, the Pull Request and its review. Scoring is on **process**, not on polish.

| Criterion | 1: Beginning | 2: Developing | 3: Proficient | 4: Strong |
|---|---|---|---|---|
| **Issue & planning** | Missing | Vague title | Clear title and description | Clear, labeled, and assigned |
| **Prompt quality** | One-line prompt | Partially structured | Uses most C-R-I-S-P parts | Uses all parts and iterates |
| **Review of AI output** | None | Superficial | Checks facts and tone | Checks facts, tone, and privacy, and edits |
| **Commit & PR** | Unclear | Basic | Clear message and PR | Clear message, PR description, linked Issue |
| **Collaboration** | Passive | Some sharing | Active pairing | Gives useful review feedback |

> **Completion standard:** Score of **3 or higher** on at least 4 of 5 criteria to receive the certificate of completion; otherwise, a certificate of participation plus a follow-up coaching slot.

## Checkpoint ✅

Show the coach when every box is ticked:

- [ ] The **Issue** has a clear title, a description, a label, and an assignee
- [ ] The **branch** was made from the Issue
- [ ] The prompt used the **C-R-I-S-P** parts, and you improved the draft at least once
- [ ] The draft passed the **5-point review**, with at least one edit
- [ ] The **Pull Request** has a clear message and `Closes #…`, was approved by your partner, and is **merged**
- [ ] The Issue closed and its card is in **Done**

## If you get stuck

- **Raise your hand** when you have a question or are stuck. Ask your partner first, then the coach.
- **Catch-up shortcut:** if you are behind at 2:03, skip the second prompt and the swap round, and go to Step 5 with the first draft after one fix.

| What you see | What to do |
|---|---|
| The agent says your branch **does not exist** (for example `invalid reference`) | Check that you clicked **Create branch** on the Issue and copied the whole name. Ask the agent again: it must run `git fetch origin` before it switches. |
| Antigravity still says `master`, or it shows an old project with **Missing Folder** | Stop and raise your hand. The coach opens the right folder with you. |
| There is no **Review** button under the agent's reply | Antigravity is in the simplified layout. Click **Settings** (bottom left) → **General** → **Interface Layout** → **Software Engineering**, then close Settings. The **Review** button appears. |
| Partner B cannot open the board | Partner A checks **⋯** → **Settings** → **Manage access** on the board. Meanwhile, Partner B follows the board on Partner A's screen. |
| The agent changed files you did not ask for | Ask: "Undo your change to the other files and keep only the two new ones." |
| **Commit** says it will commit to `master` | Stop. Ask the agent to switch to your branch first (Step 2), then commit. Your draft comes with you. |
| **Push** asks you to sign in | Choose **Sign in with your browser**, approve, then click **Push** again. |
| There is no **Compare & pull request** bar | Click **New pull request**, choose your branch next to **compare**, and click **Create pull request**. |
| **Approve** is greyed out | Only Partner B can approve Partner A's Pull Request. |
| Antigravity is not working | Copy the draft text into the file on github.com instead: open the branch, click **Add file** → **Create new file**, type `docs/event-announcement-template.md`, paste, and commit to the branch. Do the same for `docs/event-announcement-guide.md`. Tell the coach. |
