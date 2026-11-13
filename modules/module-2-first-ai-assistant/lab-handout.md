# Lab 2.2: First AI assistant chat in your repository

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 2 — First AI assistant hands-on · **Time:** Day 1, 2:45–3:15 (30 minutes) · **You need:** your laptop with Antigravity, Git for Windows and GitHub Desktop installed (Pre-Workshop Kit), and your partner

An **AI assistant** is like a capable office aide: you ask in plain words, and it explains, drafts, or revises. **Antigravity** is an editor with an assistant built in. This assistant is also an **agent**: it can read and change the files in your repository, like an aide who not only advises you but also edits the document and files it, asking your approval along the way.

You use the **free tier of Antigravity**, signed in with the Google account from the Pre-Workshop Kit.

## Objective

By the end of this lab you will have your Lab 1.2 repository **on your laptop and open in Antigravity**, asked the assistant **three kinds of questions** (explain, summarize, revise), saved **one result** in your repository with a clear commit, and sorted **8 cards** into safe and unsafe to paste.

## Before you start

- [ ] You finished Lab 1.2: you have your own **private** repository on github.com with a `README.md` and a `docs/` folder.
- [ ] You finished the Pre-Workshop Kit: **Antigravity**, **Git for Windows** and **GitHub Desktop** are installed, and you are signed in to Antigravity and GitHub Desktop. If you installed Git while Antigravity was open, close Antigravity and open it again.
- [ ] You know your partner for today.
- [ ] Antigravity's **Interface Layout** is **Software Engineering** (**Settings** → **General**). The simpler **Knowledge Work** layout hides the **Review** and **Commit** buttons.
- [ ] Antigravity's **approval mode** (the lock icon next to the message box) says **Default**, not **Turbo**. Turbo lets the agent take every step, such as running commands on your laptop, without asking you. Click it and choose **Default**.

![The approval-mode list under the message box, with Default and Turbo](../../assets/images/lab-3-2/03-approval-mode-picker.png)

> [!CAUTION]
> **Use sample information only.** Use the sample details in this handout. Never type student names, ID numbers, grades, home addresses, or other personal data into a prompt. This is a requirement under the Data Privacy Act of 2012 (RA 10173).

## Part A: Put your repository on your laptop (8 minutes)

Your repository lives on github.com. Antigravity works on files that are on your laptop, and it cannot copy a repository by itself. To **clone** is to make a copy on your laptop that stays linked to the online one, like downloading a shared folder that remembers where it came from. **GitHub Desktop** does this for you.

1. On github.com, open your repository. Click the green **Code** button, then **Open with GitHub Desktop**. When your browser asks **Open GitHub Desktop?**, click **Open**.

   ![The Code menu on github.com with Open with GitHub Desktop marked](../../assets/images/lab-2-2/00-code-open-with-github-desktop.png)
2. The **Clone a repository** window already holds your repository's address and suggests a folder inside **Documents**. Keep the suggestion (or click **Choose…** to pick another folder you can find again), then click **Clone**.

   ![The Clone a repository window with the repository address, the local path, and the Clone button](../../assets/images/lab-2-2/01-clone-dialog.png)

3. When the bar finishes, GitHub Desktop says **No local changes**. Click **Show in Explorer** to see the folder. Your files are there.

   ![GitHub Desktop after the clone, with the Show in Explorer button](../../assets/images/lab-2-2/02-clone-done.png)

4. Open **Antigravity**. In the left panel, click the **Create New Project** button (the folder icon with a plus, beside **Projects**). A window titled **Open workspace** opens. Pick the folder named after your repository, then click **Select Folder**.
5. Antigravity asks for a **Project name**. Keep the suggested name and click **Create**. Check that your repository's name shows above the message box, next to **master**. You are ready to type your first request.

## Part B: Ask three kinds of questions (10 minutes)

Type each request in the agent panel and send it. Press **Shift+Enter** for a new line if **Enter** sends the message. Keep the default model. Each message uses part of your free usage limit, like load on a prepaid phone, so send each request **once**.

1. **Explain a file.** Type: `Explain what the file MEMORY.md is for, in simple words for a new staff member. Answer in the chat only. Do not create or change any files.`
2. **Summarize a policy.** Type the line below, then paste the sample rule under it. The rule is written for this lab; it is not a real VSU policy.

   `Summarize this sample office rule in three bullet points for staff with no legal background. Answer in the chat only. Do not create or change any files.`

   ```text
   Sample office rule: Staff shall submit leave requests to their
   immediate supervisor at least three (3) working days before the
   intended leave, using the prescribed form. Emergency leave may be
   filed within two (2) working days after the staff member returns.
   ```

3. **Revise a file.** Type: `Revise README.md so its first paragraph says in one sentence what this repository is for and who should use it. Keep the rest of the file the same.`

In **Default** mode the agent may read your repository and edit the file without asking. If Antigravity asks you to allow a step, read what it will do, then allow that one step only. Do not switch to **Turbo**.

> [!WARNING]
> **Check the facts in every answer.** Assistants fill gaps with confident guesses (a name, a room, a date). Check each answer against your own file, and review it with the 5-point checklist: ✅ Facts · ✅ Sources · ✅ Tone · ✅ Privacy · ✅ Ownership.

Talk with your partner (2 minutes): which answer was most useful? Did either of you find a sentence the assistant guessed?

## Part C: Save your result (7 minutes)

1. When the agent says it is done, click the **Review** button under its reply. Read the change in `README.md`. Is the new first sentence true? Delete or fix anything you did not ask for, and press **Ctrl+S**.
2. In the **Review** panel, click the blue **Commit** button. Keep **Include unstaged changes** ticked, type `Revise README opening line with AI assistant` in the message box, and click **Commit**. A message says **Commit succeeded**.
3. The blue button now reads **Push**. Click it to send your commit to GitHub. The first time, a window may ask you to sign in to GitHub: choose **Sign in with your browser**, approve in the browser, then click **Push** again.
4. Open your repository on github.com, click **Commits**, and check that your message is at the top.

## Part D: Safe or unsafe to paste? (5 minutes)

With your partner, cut out the 8 cards from the separate **card-sort sheet** your coach gives you. Sort them into two piles: **safe to paste** and **do not paste**. Then compare with your **Data Privacy Card** (the "Safe vs. unsafe to paste" table). Ask yourselves: **Could this text, alone or together with other details, point to a real person?**

## Checkpoint ✅

Show your partner or the coach when every box is ticked:

- [ ] Your repository is **on your laptop** and open in Antigravity
- [ ] You asked the assistant **three kinds of questions**: explain, summarize, revise
- [ ] Your README change is on **github.com** with a clear commit message (click **Commits**)
- [ ] All **8 cards** are sorted, and you checked them with the Data Privacy Card

## If you get stuck

- **Help cards:** put the 🟢 **green card** on your laptop when you finish a part, the 🟡 **yellow card** when you have a question, and the 🔴 **red card** when you are stuck.
- **Partner first:** ask your partner, then the floating coach: Graeme Xyber N. Pastoril walks the room and goes to red cards first.
- **Catch-up shortcut:** if you are behind at 3:05, skip question 2, do the sorting cards at the break, and go straight to Part C.

| What you see | What to do |
|---|---|
| Your browser does not open GitHub Desktop | Open GitHub Desktop yourself. Click **File** → **Clone repository**, pick your repository from the list, and continue from step 2. |
| Antigravity opens an empty or wrong folder | Click **Create New Project** again and pick the folder named after your repository. Open it in **Show in Explorer** first if you are not sure which one it is. |
| **Set Project Name** says the name already exists | Add your initials to the name, for example `dept-office-records-jp`, then click **Create**. |
| A message that you reached a usage or rate limit | Stop sending. Let your partner run the next request and read their screen. Tell the coach. |
| The agent changed or moved a file you did not ask for | Ask the agent: "Undo your change to that file." |
| The answer has names, rooms, or dates you did not give | The assistant guessed. Fix it in the file, or ask again with the real detail. |
| There is no **Review** button under the agent's reply | Antigravity is in the simplified layout. Click **Settings** (bottom left) → **General** → **Interface Layout** → **Software Engineering**, then close Settings. The **Review** button appears. |
| There is no **Commit** button, or **Commit** says there is nothing to commit | No button: Git is missing, or Antigravity was open while Git was installed. Close Antigravity completely and open it again; if it is still missing, raise the 🔴 red card. Nothing to commit: the agent has not changed any file yet. |
| **Push** asks you to sign in, or says it failed | Sign in with your browser when asked, then click **Push** again. If it still fails, raise the 🔴 red card. |
