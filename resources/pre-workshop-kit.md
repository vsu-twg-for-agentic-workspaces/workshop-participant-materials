# Pre-Workshop Kit: get ready before Day 1

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Workshop dates:** [Day 1 date] and [Day 2 date] · **Venue:** [venue]  
**Finish this kit by:** [T−7 date], one week before Day 1

Welcome! This kit helps you set up four free tools before the workshop, so that on Day 1 you spend your time learning, not signing up. It takes about **30 minutes**. You need your laptop and a Google account (your `@vsu.edu.ph` account or a personal Gmail account). This kit and all the workshop handouts are also online at **[github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials)**.

> [!IMPORTANT]
> **Not registered yet?** Register on the workshop website first: **[workshop registration link]**. Use your `@vsu.edu.ph` email and your full name exactly as it should appear on your certificate. You will use the same email and name on Day 2 for the evaluation and to download your certificate.

> [!IMPORTANT]
> **Stuck at any step?** Ask in the help channel: **[help channel link]**. The facilitators reply within one working day. You can also email **[facilitator contact email]** or join the online clinic on **[T−5 date, time]**.

## Key dates

| By | What to do | Steps |
|---|---|---|
| **Now** | Register on the workshop website, if you have not yet | — |
| **[T−7 date]** | Create your GitHub account, install Antigravity, Git for Windows and GitHub CLI | 1–4 |
| **[T−5 date]** | Join the online clinic if anything is stuck | — |
| **Day 1, 8:30** | Arrive for check-in and the Wi-Fi check | — |

## Your checklist

Tick each box as you finish. Have this checklist ready on Day 1, on your phone or printed.

- [ ] I registered on the workshop website (see the note above the key dates)
- [ ] I have a GitHub account with a professional username (Step 1)
- [ ] Antigravity is installed on my laptop, I can sign in, and its layout is **Software Engineering** (Step 2)
- [ ] Git for Windows is installed (Step 3)
- [ ] GitHub CLI is installed, and `gh auth status` says I am logged in (Step 4)
- [ ] My laptop charger and a mobile hotspot are ready for Day 1

> [!CAUTION]
> **Keep your details private.** When you ask for help, describe the problem in words, or share a screenshot with your email and personal details covered. Never post passwords or recovery codes in the help channel or a group chat.

## Step 1: Create a GitHub account (5 minutes)

**GitHub** is like a Google Drive for project folders that remembers every change you make. In the workshop, you keep your office's documents and templates there.

1. Open [github.com/signup](https://github.com/signup) in Chrome, Edge, or Firefox.
2. Sign up with an email you check every day, or click **Continue with Google**. You may use your `@vsu.edu.ph` account or a personal account.
3. Choose a **professional username**, such as `juan-delacruz` or `jdelacruz-vsu`. Avoid random numbers and nicknames.
4. Solve the puzzle, then open the code GitHub emails you and type it in.

> [!TIP]
> Your username is public, and colleagues will see it. Pick one you are happy to share with your supervisor.

## Step 2: Install Antigravity, your AI assistant (15 minutes)

An **AI assistant** is like a capable office aide who drafts, explains, and revises documents when you ask in plain words. In the workshop, everyone uses the **free tier of Google Antigravity**, so you do not need any approval to take part.

1. On your laptop, open [antigravity.google](https://antigravity.google) and download the installer for your computer.
2. Run the installer and keep the default settings. If the laptop asks for an administrator password, ask your office's IT contact.
3. Open Antigravity and **sign in with any Google account** (a personal Gmail account or your `@vsu.edu.ph` account). If your VSU account shows an error, use a personal Gmail account.
4. If Antigravity asks **What best describes your work?**, pick **Software Engineering**, even if another choice sounds closer to your job. The labs need its **Review**, **Commit** and **Push** buttons.
5. Leave it open for a minute so it can finish setting up, then close it.

> [!IMPORTANT]
> **Used Antigravity before, or picked another answer?** The question does not appear again. Click **Settings** (bottom left) → **General** → **Interface Layout** → **Software Engineering**, then close Settings. The simpler **Knowledge Work** layout hides the **Review** and **Commit** buttons.
>
> ![Antigravity Settings, General page: Interface Layout with Knowledge Work and Software Engineering; Software Engineering is selected](../assets/images/pre-workshop-kit/01-interface-layout-settings.png)

> [!NOTE]
> **Cannot install software on your laptop?** Tell us in the help channel before **[T−7 date]**. We will help you at the clinic or pair you with a seat buddy on Day 1.

## Step 3: Install Git for Windows (5 minutes)

**Git** is the engine that remembers every change to a folder, like "Track Changes" for a whole project. You never open it yourself, but Antigravity needs it for its **Commit** and **Push** buttons. Without it, those buttons are missing and no message tells you why.

> [!NOTE]
> **Using a Mac?** Steps 3 and 4 are written for Windows laptops. Tell us in the help channel before **[T−7 date]** and we will send you the Mac steps.

1. Open [git-scm.com/download/win](https://git-scm.com/download/win) and download the installer for your computer. It starts automatically.
2. Run the installer. Click **Next** on every screen to keep the default settings, then click **Install** and **Finish**. If the laptop asks for an administrator password, ask your office's IT contact.
3. **Check:** open the Start menu and type **Git Bash**. If it appears in the list, Git is installed.

   > ![Windows Start menu with Git Bash typed in the search box; Git Bash appears as the best match](../assets/images/pre-workshop-kit/02-git-bash-start-menu.png)

4. If Antigravity is open, close it completely and open it again.

## Step 4: Install GitHub CLI and sign in (5 minutes)

**GitHub CLI** is a small helper that lets Antigravity work with GitHub for you: you ask in plain words, and the agent does it. In Lab 2.2 the agent uses it to copy your repository onto your laptop (a **clone**, like downloading a shared folder that stays linked to the online copy). GitHub CLI has no window: you sign in once by typing two **commands** (typed instructions, like a line you dictate to the laptop instead of clicking a button), and after that the agent uses it.

1. Open [cli.github.com](https://cli.github.com) and click **Download for Windows**. Run the installer and keep the default settings. If the laptop asks for an administrator password, ask your office's IT contact.
2. Open the Start menu, type **PowerShell**, and open **Windows PowerShell** (a window with a blinking cursor). Type `gh auth login` and press **Enter**. Answer its four questions with the arrow keys and **Enter**: **GitHub.com**, then **HTTPS**, then **Yes** to *Authenticate Git with your GitHub credentials?*, then **Login with a web browser**.
3. It shows a **one-time code** such as `ABCD-1234`. Press **Enter**: your browser opens. Sign in with the GitHub account from Step 1, type the code, and click **Authorize GitHub**. Back in PowerShell, it says **Logged in as** your username.
4. **Check:** type the command below and press **Enter**. It should say **Logged in to github.com account** followed by your username.

   ```text
   gh auth status
   ```

5. Close PowerShell. If Antigravity is open, close it completely and open it again.

## Optional tips

You do not need these for the workshop. They make your GitHub account easier to recognize and safer.

- **Show your name on your profile (2 minutes).** Click your **profile photo** (top right) → **Settings** → **Public profile**, type your name in **Name**, then click **Update profile**. Colleagues can then tell that the account is yours.
- **Add your VSU email (3 minutes).** If you signed up with a personal email, go to **Settings** → **Emails**, add your `@vsu.edu.ph` email, and click the verification link GitHub sends to your VSU inbox. Your personal email can stay as the primary email.
- **Turn on two-factor sign-in (10 minutes).** **Two-factor authentication (2FA)** works like an ATM: you need both the card (your password) and the PIN (a code on your phone). Go to **Settings** → **Password and authentication** → **Enable two-factor authentication**, choose an authenticator app, and **save your recovery codes** somewhere safe, away from your phone. If you lose your phone **and** your recovery codes, you can lose your account.

## Optional: GitHub Education (teaching faculty)

**GitHub Education** gives verified teachers free extras. It is a **bonus**: you take part fully in the workshop without it.

| Option | Who can use it | What you get | Effort |
|---|---|---|---|
| **Antigravity free tier** (everyone) | Anyone with a Google account | The AI assistant used in all labs; free-tier usage limits | About 15 minutes, no documents |
| **GitHub Education** (optional bonus) | Teaching faculty only | Free GitHub Pro and free GitHub Copilot Pro while you stay verified (GitHub checks again every month) | About 20 minutes plus a dated proof of employment; approval is not guaranteed |

Teaching faculty can apply after the workshop. Ask us and we will walk you through it.

## What to bring on Day 1

- Your **laptop** and **charger**
- Your **smartphone**, in case Google asks you to confirm your sign-in to Antigravity
- A **mobile hotspot** in case the Wi-Fi is slow
- This **checklist**, with the boxes ticked (on your phone or printed)

## Frequently asked questions

**Why do I need Git and GitHub CLI?**  
Git saves your work (**Commit**) and sends it to GitHub (**Push**). GitHub CLI lets Antigravity reach your GitHub account, so the agent can copy your repository onto your laptop and switch to your task's branch for you.

**Do I have to type commands in the workshop?**  
Only the two in Step 4, once. In the labs, Antigravity types the commands and asks your permission first.

**Do I need to know how to code?**  
No. The workshop is for non-technical faculty and staff. If you can use Word or Google Docs, you are ready.

**Is any of this paid?**  
No. GitHub and the free tier of Antigravity cost nothing.

**Can I get GitHub Copilot for free?**  
Teaching faculty can apply for GitHub Education after the workshop. Ask us and we will walk you through it. You do not need Copilot for the workshop.

**Can I use my personal email for GitHub?**  
Yes. You can also add your `@vsu.edu.ph` email later (see *Optional tips*).

**Will I put real office records into AI tools during the workshop?**  
No. You use sample data only. The Data Privacy Act of 2012 (RA 10173) protects personal information, and we show you how to work safely on Day 1.

---

*Facilitators: Barrera · Nierras · Pastoril*

