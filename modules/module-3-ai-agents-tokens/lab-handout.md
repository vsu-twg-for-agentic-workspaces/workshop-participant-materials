# Lab 3.2: Prompt makeover with Antigravity

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 3 — AI Agents & Token Management · **Time:** Day 2, 10:30–11:15 (45 minutes), then Part D after M3.3, 11:35–11:50 · **You need:** Antigravity, your partner, and the printed Prompt Cheat Sheet and Token-Budget Worksheet

A **prompt** is the request you type to an AI assistant, like the work request slip you hand to a new staff member. A vague slip gets vague work back. In this lab you take five vague slips, rewrite them with **C-R-I-S-P**, and hand one to an **agent**: an assistant that does the work itself, like a staff member who drafts the memo and files it, asking your approval along the way.

You use **Antigravity**, Google's free AI agent app, signed in with the Google account you used in Lab 2.2.

## Objective

By the end of this lab you will have rewritten **5 weak prompts** with C-R-I-S-P, compared a weak answer with an agent's work with your partner, reviewed the file the agent saved in your repository and had the agent fix it, saved your Task 1 and Task 3 prompts in your repository as `docs/my-prompts.md` with a clear commit, and completed the Token-Budget Worksheet.

## Before you start

- [ ] You finished Lab 2.2: Antigravity is open, you are signed in, and your repository is open as a **project**. Its name shows above the message box, next to **master**.
- [ ] You know your partner for today.
- [ ] You have the printed **Prompt Cheat Sheet** and **Token-Budget Worksheet**.
- [ ] Antigravity's **approval mode** (the **Local Permissions** menu, with a lock icon, under the message box) still says **Request Review**, not **Turbo**, as you set it in Lab 2.2. Turbo lets the agent act without asking you.
- [ ] Antigravity's **Interface Layout** is still **Software Engineering** (**Settings** → **General**), as you set it in Lab 2.2. The simpler **Knowledge Work** layout hides the **Review** and **Commit** buttons.
- [ ] The **Commit** button works for you. It needs **Git for Windows** (Pre-Workshop Kit); you used it in Lab 2.2, Part C. If it is missing, see the table at the end.

> [!NOTE]
> **If Antigravity asks you to sign in again,** click **Continue with Google**. Your browser opens so you can sign in; when it asks **Open Antigravity?**, click **Open**.
>
> ![Left: the Antigravity sign-in screen. Right: the browser asks to open Antigravity after you sign in.](../../assets/images/lab-3-2/01-sign-in-and-browser-prompt.png)

> [!CAUTION]
> **Use sample information only.** Use the sample details in this handout. Never type student names, ID numbers, grades, home addresses, or other personal data into a prompt. This is a requirement under the Data Privacy Act of 2012 (RA 10173).

## C-R-I-S-P in one minute

Each letter is one thing the assistant needs to know: **C** Context · **R** Role · **I** Instruction · **S** Specifics · **P** Parameters. Page 1 of your Prompt Cheat Sheet explains each one with an example.

## Part A: Rewrite five weak prompts (12 minutes)

Each task below has a weak one-line prompt and some **sample details**. On your own, rewrite each prompt in the box under it: one line per letter, using the sample details. Do not look at the cheat sheet yet; you compare with it at the end of Part B.

### Task 1 · Travel memo

**Weak prompt:** `Write a memo about the training.`  
**Save as:** `docs/travel-memo.md` (add "save it as docs/travel-memo.md" to your **Instruction** line)  
**Sample details:** You are an administrative officer at VSU Tolosa. Travel dates: November 10–12, 2026. Destination: VSU Main Campus, Baybay City, Leyte. Purpose: the Capacity Building in Using AI Agents and Workflows in the University workshop. The memo goes to the Office of the President.

<div class="write-in">

| Part | Your rewrite |
|---|---|
| **C** | |
| **R** | |
| **I** | |
| **S** | |
| **P** | |

</div>

### Task 2 · Event announcement

**Weak prompt:** `Announce our event.`  
**Save as:** `docs/event-announcement.md` (add "save it as docs/event-announcement.md" to your **Instruction** line)  
**Sample details:** Event: Records Management Orientation for faculty and staff. Date: December 4, 2026, 9:00 AM. Venue: the college function hall. Registration: reply to the department office's email by December 1, 2026.

<div class="write-in">

| Part | Your rewrite |
|---|---|
| **C** | |
| **R** | |
| **I** | |
| **S** | |
| **P** | |

</div>

### Task 3 · Meeting minutes

**Weak prompt:** `Make minutes from my notes.`  
**Save as:** `docs/meeting-minutes.md` (add "save it as docs/meeting-minutes.md" to your **Instruction** line)  
**Sample details:** Copy these rough notes into your prompt. They list people by position only.

```text
staff mtg nov 5 2026 - dept head, secretary, records officer, 2 staff
- new filing labels for all cabinets, records officer, end of nov
- office hours poster needs update, secretary, by nov 13
- next mtg dec 3
```

<div class="write-in">

| Part | Your rewrite |
|---|---|
| **C** | |
| **R** | |
| **I** | |
| **S** | |
| **P** | |

</div>

### Task 4 · Policy explainer

**Weak prompt:** `Explain this policy.`  
**Sample details:** Copy this sample office rule into your prompt. It is written for this lab; it is not a real VSU policy. The readers are administrative staff with no legal background.

```text
Sample office rule: All requests for certified true copies of office
records shall be filed at the Records Section using the prescribed
request form and shall be released within three (3) working days upon
payment of the corresponding fee, subject to verification of the
identity of the requesting party.
```

<div class="write-in">

| Part | Your rewrite |
|---|---|
| **C** | |
| **R** | |
| **I** | |
| **S** | |
| **P** | |

</div>

### Task 5 · Frequently asked questions (FAQ)

**Weak prompt:** `Make an FAQ.`  
**Sample details:** Topic: requesting documents from the department office. Readers: incoming students. Questions the office often gets: When is the office open? How long does a request take? What do I need to bring?

<div class="write-in">

| Part | Your rewrite |
|---|---|
| **C** | |
| **R** | |
| **I** | |
| **S** | |
| **P** | |

</div>

## Part B: Pair swap — chat answer vs. agent (15 minutes)

Every message you send uses part of your Antigravity usage limit, like load on a prepaid phone. To save it, partners **split the runs**: for each task, one of you sends the weak prompt and the other gives the rewrite to the agent. Each of you sends **one** message per task.

1. **Weak prompt (chat only).** In Antigravity, click **New Conversation** (top of the left panel) to start a new one; a new one for each task keeps old messages from mixing into the answer. Check that your repository's name still shows above the message box. Keep the default model. Type the weak prompt and add this line, so the agent only answers: `Answer in the chat only. Do not create or change any files.` Send it.
2. **Rewrite (agent).** Start another new conversation. Type your rewrite with its **Save as** line, pressing **Shift+Enter** for each new line if **Enter** sends the message. Send it.
3. **Watch what the agent does.** In **Request Review** mode the agent may read your repository and write the file without asking. If Antigravity asks you to allow a step, read what it will do, then allow that one step only. Do not switch to **Turbo**.
4. When the agent says it is done, click the **Review** button under its reply to see the new file, or click the **+** at the top of the right panel, choose **Open File**, and pick the file. Read it. Check every line: placeholders such as `[Name]`, and anything you did not give it.
5. Put your screens side by side and fill in one row of the table. Then do **Task 3** with roles swapped, so each partner gets one agent-made file. If time allows, do **Task 2**; Tasks 4 and 5 stay on paper.

<div class="write-in compare">

| Task | Weak answer: what is missing or guessed? | Agent's file: what is better? | Facts to check before use |
|---|---|---|---|
| 1 | | | |
| 3 | | | |
| 2 | | | |

</div>

> [!WARNING]
> **Check the facts in every answer.** Assistants fill gaps with confident guesses (a name, a room, a fee, a deadline). Mark anything you did not give it, and review with the 5-point checklist: ✅ Facts · ✅ Sources · ✅ Tone · ✅ Privacy · ✅ Ownership.

**Compare with the cheat sheet (3 minutes).** Compare each rewrite with the strong version on your Prompt Cheat Sheet and add anything you missed. Tasks 1 to 5 match the cheat sheet's prompts **1** (travel memorandum, also the *weak vs. strong* example), **2** (event announcement), **3** (meeting minutes), **4** (policy explainer), and **8** (FAQ).

## Part C: Fix the agent's file and save your prompts (10 minutes)

1. **Fix the agent's file.** In this version of Antigravity the file view is read-only (you cannot type in it), so ask the agent to make the change. Go back to the conversation where the agent made your file and name each fix: the placeholders such as `[Name]` or `[Date]` with the sample value to put in (a sample role, never a real name), and anything you did not ask for. For example: `In docs/travel-memo.md, replace [Date] with November 2, 2026 and delete the Travel Summary section I did not ask for.` The agent replies after a few seconds and lists what it changed. Click **Review** under its reply to check the change: red lines were removed, green lines were added.
2. **Save your prompts.** Ask the agent to save your Task 1 and Task 3 rewrites in a new file. In the same conversation, type: `Create a new file docs/my-prompts.md. Save the two prompts below in it exactly as I wrote them.` Then type or paste your two rewrites under that line, one block per task, in this layout (the sample shows Task 1). If you also ran Task 2, write "three prompts" and add it. Tasks 4 and 5 stay on your handout.

   ```markdown
   # My C-R-I-S-P prompts

   ## 1. Travel memo
   - **Context:** ... **Role:** ... **Instruction:** ...
   - **Specifics:** ... **Parameters:** ...
   ```

3. Save and send your work the same way as in Lab 2.2, Part C. Open the **Review** panel (click **Review** under the agent's reply). Click the blue **Commit** button, keep **Include unstaged changes** ticked, type `Add my agent-made file and C-R-I-S-P prompts` in the message box, and click **Commit**. A message says **Commit succeeded**.

   ![The Commit window with a message typed in](../../assets/images/lab-3-2/04-commit-dialog.png)

4. The blue button now reads **Push**. Click it to send your commit to GitHub. **Push succeeded** means your commit is on GitHub. If it asks you to sign in, do what you did in Lab 2.2, then click **Push** again.

   Open your repository on github.com and check that both files are in `docs/`.


## Part D: Token budget (11:35–11:50)

After the facilitator's talk on models and usage limits (M3.3, 11:15–11:35), you plan a month of AI use on paper with the printed **Token-Budget Worksheet** (no Antigravity needed). **On your own (10 minutes, 11:35–11:45),** fill in the table for the 6 tasks, using the figures printed on the worksheet. The worksheet's **effort levels** (Low / Medium / High) are the same setting Antigravity shows in the model picker inside the message box; you do not need to change it today. **With your partner (about 5 minutes, 11:45–11:50),** compare totals and answer the four questions while the facilitator goes over the answers; correct your worksheet and keep it.

## Checkpoint ✅

Show your partner or the coach when every box is ticked:

- [ ] **5 rewritten prompts**, one line for each C-R-I-S-P letter, on this handout
- [ ] A **comparison table** with at least two rows filled in with your partner
- [ ] An **agent-made file** in `docs/` that you reviewed and fixed (by asking the agent)
- [ ] `docs/my-prompts.md` and the agent's file in your repository on github.com with a clear commit message (click **Commits** to see it)
- [ ] A **completed Token-Budget Worksheet**

## If you get stuck

- **Raise your hand** when you have a question or are stuck; a coach will come to you. When you finish a part, help your neighbor or try the Stretch task.
- **Partner first:** ask your partner; you share the runs in this lab.
- **Floating coach:** a facilitator walks the room as the floating coach and comes to raised hands.
- **Catch-up shortcut:** if you are behind at 11:00, rewrite Tasks 1 and 3 only, run Task 1 with your partner, fix the agent's file, and save those prompts. Rewrite the other tasks on paper during the 11:50–12:00 open Q&A or at home.

| What you see | What to do |
|---|---|
| A message that you reached a usage or rate limit | Stop sending. Let your partner run both prompts for the next task and read their screen, or keep rewriting on paper. Tell the coach. |
| The agent changed or moved a file you did not ask for | Ask the agent: "Undo your change to that file." For weak prompts, add the "Answer in the chat only" line. |
| The agent created a file even though you wrote "Answer in the chat only" | Ask: "Delete the file you just created and answer in the chat only." Then check the **Review** panel shows no changes before you continue. |
| The answer has names, rooms, or fees you did not give | The assistant guessed. Mark them under **Facts to check** and add the real detail in **Specifics**. |
| There is no **Review** button under the agent's reply | Antigravity is in the simplified layout. Click **Settings** (bottom left) → **General** → **Interface Layout** → **Software Engineering**, then close Settings. The **Review** button appears. |
| There is no **Commit** button, or **Commit** says there is nothing to commit | No button: Git is missing, or Antigravity was open while Git was installed. Close Antigravity completely and open it again; if it is still missing, raise your hand. Nothing to commit: the agent has not changed any file yet. |
| You cannot find **Push** | It appears only after a successful commit. If it asks for GitHub sign-in, follow the steps from Lab 2.2, then click **Push** again. |
