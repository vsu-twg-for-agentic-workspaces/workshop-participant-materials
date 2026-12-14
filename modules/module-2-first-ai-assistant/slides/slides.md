---
marp: true
theme: vsu-workshop
paginate: true
footer: Visayas State University · Capacity Building in AI Agents & Workflows
title: Module 2 — First AI agent hands-on
---

<!--
MODULE 2 SLIDE DECK · Day 1, 2:00–3:15

Covers M2.1 AI agent tour (2:00–2:25) and M2.2 Lab 2.2 (2:25–3:15; sign-in and approval mode first, then Parts A–D from 2:40) of training-design.md §6,
plus the responsible-use card sort (Lab 2.2, Part D). Speaker notes sit in comments like this one;
they do not appear on the slides.

The lab slides summarize modules/module-2-first-ai-assistant/lab-handout.md (issue #13). The privacy
slides use templates/data-privacy-one-pager.md. The tool slide uses
modules/module-3-ai-agents-tokens/model-comparison-table.md (last verified 2026-11-04).
FACILITATORS: re-verify Antigravity limits, Copilot sign-up status and GitHub Education terms
within 1 week of delivery, and update the tool and Education slides if anything changed.

Build from the repository root (Node.js 18 or newer; the PDF step uses Chrome or Edge):

  npx @marp-team/marp-cli@4.5.1 modules/module-2-first-ai-assistant/slides/slides.md --theme-set templates/marp-vsu-theme.css -o modules/module-2-first-ai-assistant/slides/slides.html
  npx @marp-team/marp-cli@4.5.1 modules/module-2-first-ai-assistant/slides/slides.md --theme-set templates/marp-vsu-theme.css --pdf --allow-local-files -o modules/module-2-first-ai-assistant/slides/slides.pdf

Build the PDF while online so the theme fonts load. Present from the PDF if the venue Wi-Fi is weak.
All examples use sample data only.
-->

<!-- _class: title -->
<!-- _header: Day 1 · Module 2 -->
<!-- _paginate: skip -->

# First AI agent hands-on

## Capacity Building in Using AI Agents and Workflows in the University

Jomari Joseph A. Barrera · Kyle Anthony F. Nierras · Graeme Xyber N. Pastoril · DCST

<!--
2:00. Show while participants return from lunch and the optional clinic. Quick check: who still cannot sign in to Antigravity? Send them to [M2 floating coach].
-->

---

<!-- _class: divider -->
<!-- _header: M2.1 · 2:00–2:25 -->

# Meet your AI agent

You ask in plain words. It explains, drafts, revises, and edits your files.

---

<!-- _header: M2.1 · Goals -->

# This afternoon, you will

- Open your Lab 1.2 repository in Antigravity
- Ask your agent three kinds of questions
- Save one result with a clear commit
- Sort cards: safe or unsafe to paste

> Everything is hands-on. We explain a little, then you try.

<!--
2:00–2:04. Do first, explain after: keep this slide short. Mention the schedule: tour 2:00–2:25, lab 2:25–3:15 (sign in and set the approval mode first), break 3:15.
-->

---

<!-- _header: M2.1 · The idea -->

![bg right:40% contain You and an AI agent at the same office desk. You ask: please draft a memo on office hours for our office. The agent works on its laptop and replies: done, I drafted office-hours-memo.md, please review it before we share. Below, three steps: you ask, it does the work, you review](../../../assets/images/module-2/agent-teammate.svg)

# AI agent: your office aide

- **Office aide** who drafts *and* files documents
- **Ask in plain words** to explain, summarize, or revise
- **You stay in charge:** review every change

> Fast, not always right. You are the author.

<!--
2:04–2:09. Analogy first, then the term "agent". Ask: "What would you hand to a new office aide on day one?" Take two answers.
Walk the figure: you ask your teammate in plain words, it does the work on its laptop and saves the file, then it hands the memo back for you to review. The agent is a teammate, not the boss: you decide what is shared.
Early AI chat tools only replied in a chat window; you copied the answer and saved it yourself. An agent also works on your files. From here on we say "agent" for the tool we use. Module 3 compares the two tomorrow morning.
-->

---

<!-- _header: M2.1 · The tool landscape -->

# Different tools, the same skills

| Tool | Free tier? | Strength |
|---|:-:|---|
| **Google Antigravity** | ✅ Limited | Agent-first editor; today's tool |
| **GitHub Copilot** | ✅ Limited | Deep GitHub integration |
| **Claude Code** | ❌ Paid plan | Strong drafting and editing |
| **OpenAI Codex** | Check plan | Edits files; cloud tasks |

> Today we use **Antigravity** (free Google account). Already have Claude, Copilot, or Codex? Same steps.

<!--
2:09–2:15. Source: modules/module-3-ai-agents-tokens/model-comparison-table.md, last verified 2026-11-04. Re-verify within 1 week of delivery. Whether Claude Code and Codex are included in the free Claude and ChatGPT plans is not fully confirmed; check claude.com/pricing and the Codex pricing page before delivery.
Make the path clear: nobody is blocked by GitHub Education approval; everyone uses Antigravity's free tier today, and participants who already use Claude, Copilot or Codex may use it instead with the same steps and review rules. The free tiers of Claude and Gemini in the browser also work for the prompts, but they cannot edit repository files; pair up if so.
Ask: "Which of these do you already have access to?" Show of hands. Keep it brief; Module 3 compares models in depth.
-->

---

<!-- _header: M2.1 · GitHub Education (optional) -->

# GitHub Education, in one minute

- Think of a free teacher's account upgrade
- For **teaching faculty** only; staff are not eligible
- Free GitHub Pro and Copilot Pro while verified
- Re-checked monthly; approval is not guaranteed
- Apply after the workshop; it is not needed today

<!--
2:15–2:20. Short facilitator demo only; do not spend lab time on it. Source: training-design.md §6 Module 2 and §5 Copilot note. Copilot availability changed in 2026: GitHub paused new sign-ups for paid individual plans on April 20, 2026 and began reopening them in mid-June 2026. Check the current teacher-eligibility and sign-up status at least 2 weeks before the workshop and update this slide.
Staff who are not teaching lose nothing: the free Antigravity tier covers everything in this workshop.
-->

---

<!-- _header: M2.1 · Antigravity -->

![bg right:40% contain Top card: AI on a website in a browser tab, separated by a dashed barrier from your laptop folder so you must copy, paste, and save. Bottom card: Antigravity installed on your laptop, connected directly by two-way arrows to your laptop folder to read and edit README.md for your review](../../../assets/images/module-2/web-vs-installed.svg)

# Today's tool: Antigravity

- Feels like **ChatGPT**, installed on your laptop
- Web AI stays in a tab; this edits **your files**
- Free limit works like **prepaid phone load**

<!--
2:20–2:25. Contrast with browser AI tools participants already know (like ChatGPT or Gemini on a website): in a browser, you chat and copy-paste the result yourself. Antigravity is an app installed on your laptop, so it can read and edit files in your project folder directly. Remind everyone that the free tier has usage limits like prepaid load, so we send each request once.
Fallback if sign-in fails (covered in Lab 2.2 setup next): a personal Gmail account, or work in pairs on a seat buddy's or facilitator's laptop.
-->

---

<!-- _class: divider -->
<!-- _header: M2.2 · Lab 2.2 · 2:25–3:15 -->

# Lab 2.2: your first chat

Your handout has every step. These slides are the map.

<!--
2:25. Hand out the printed Lab 2.2 handout (4 pages) and one card-sort sheet per pair. Pairs sit together. First, everyone signs in and sets the approval mode (next two slides, 15 minutes); then 35 minutes from 2:40: Part A 8, Part B 10, Part C 7, Part D 10.
-->

---

<!-- _header: Lab 2.2 · Before you start -->

# Open Antigravity and sign in

- Open **Antigravity** on your laptop
- Sign in with the Google account from the kit
- If it asks *What best describes your work?*, pick **Software Engineering**
- Find the agent panel and the message box
- Raise your hand if you are stuck

<!--
2:25–2:35. Live demo, then participants follow along. Do not create a project yet: the repository is not on the laptop until Lab 2.2, Part A (the agent clones it with GitHub CLI there), and Create New Project is shown there. Here we only confirm sign-in and the layout, and point out the agent panel and the message box. Layout: the question "What best describes your work?" (five answers, not layouts) appears on some accounts, usually on their first use of Antigravity; many accounts never see it. If it appears, participants pick Software Engineering. Everyone else, and anyone who picked another answer, checks Settings (bottom left) → General → Interface Layout and switches to Software Engineering if needed (shortcut Ctrl+,). The switch applies at once; no restart. The Knowledge Work layout hides Review, Commit and Push, so Lab 2.2, Part C would fail. Walk the room: [M2 floating coach], our floating coach, goes to raised hands.
-->

---

<!-- _header: Lab 2.2 · Before you start -->

![bg right:42% contain The Local Permissions menu under the message box, with Request Review selected alongside Auto and Turbo](../../../assets/images/module-2/local-permissions-picker.png)

# Keep permissions on Request Review

- **Request Review:** asks before sensitive steps
- **Auto:** decides on its own for commands
- **Turbo:** runs any command without asking
- Click the permissions icon by the message box
- Choose **Request Review** now

<!--
2:35–2:40. Updated for Antigravity v2.39.0+, where the former Default and Request Review presets were combined into Request Review (the default). The screenshot shows Request Review ticked, which is the state participants should see. Auto may not appear on Google Workspace accounts; only Request Review matters today. Check that everyone has Request Review selected before they type their first request. Read the pop-up if the agent asks to allow a step: allow one step only. (Note: Lab 2.2 handout still refers to this preset as Default until the repo-wide sync.)
-->

---

<!-- _header: Lab 2.2 · Map -->

# Four parts, 35 minutes

| Part | What you do | Time |
|---|---|:-:|
| **A** | Put your repository on your laptop | 8 min |
| **B** | Ask three kinds of questions | 10 min |
| **C** | Save your result with a commit | 7 min |
| **D** | Safe or unsafe to paste? | 10 min |

Raise your hand if you have a question or get stuck.

<!--
Catch-up shortcut: if someone is behind at 3:00, they skip question 2, do the sorting cards at the break, and go straight to Part C.
-->

---

<!-- _header: Lab 2.2 · Part A -->

# Part A: copy it to your laptop

- A copy that stays linked to the online one is a **clone**
- In **Documents**, make an empty folder named after your repository
- In Antigravity, **Create New Project** → pick that folder
- Ask the agent: *Clone my GitHub repository* `username/repository` *into this folder with GitHub CLI*
- Check the command, then allow it: `gh repo clone username/repository .`

<!--
2:40–2:48. Do it once on the projector, then let them work. This is the first time the agent runs a command: point out that it shows the command and waits for approval, and that the dot at the end means “into this folder”. Common problems: GitHub CLI not logged in (PowerShell: gh auth login, Kit Step 4); misspelled username or repository name (copy it from github.com); folder not empty (clone again without the dot, then Create New Project on the inner folder); files landed in a subfolder (Create New Project on the inner folder); master not shown above the message box (restart Antigravity); project name exists (add initials). If the agent cannot run commands, the participant opens PowerShell in the folder (File Explorer address bar: type powershell, Enter) and runs the same line.
-->

---

<!-- _header: Lab 2.2 · Part B -->

# Part B: three kinds of questions

- **Explain** a file: what is `MEMORY.md` for?
- **Summarize** a sample office rule
- **Revise** the first paragraph of `README.md`
- Send each request **once** to save your free limit
- Check every answer for guessed facts

> The agent fills gaps with confident guesses. Check them.

<!--
2:48–2:58. Exact prompts are in the handout; do not retype them on screen. Remind everyone: "Answer in the chat only; do not create or change files" for the first two. In Request Review mode the agent may edit a file without asking; if it asks to allow a step, read it and allow that one step only.
Pair talk, 2 minutes: which answer was most useful? Did either of you find a sentence the agent guessed?
-->

---

<!-- _header: Lab 2.2 · Check the answer -->

# Review every answer: five points

- ✅ **Facts:** names, dates, figures
- ✅ **Sources:** anything you cannot verify
- ✅ **Tone:** fits our office and audience
- ✅ **Privacy:** nothing sensitive in or out
- ✅ **Ownership:** you read it and made it yours

<!--
Use the 5-point checklist (templates/ai-review-checklist.md). Keep it up on screen during Part B. This is the habit the whole workshop builds.
-->

---

<!-- _header: Lab 2.2 · Part C -->

# Part C: save and share your result

- Click **Review** and read the change
- Something wrong? **Ask the agent** to fix it
- Click **Commit** with a clear message
- Click **Push** to send it to GitHub
- Open **Commits** on github.com to check

<!--
2:58–3:05. The file view in Review is read-only in this Antigravity build (no typing, no Ctrl+S), so fixes go through the agent, e.g. "In README.md, undo every change except the new first paragraph." Then click Review again to check. A commit is a saved version with a name, like saving a Word file and writing why. The first push may ask to sign in: choose Sign in with your browser, approve, then click Push again. If there is no Commit button, Git was installed while Antigravity was open: close Antigravity completely and open it again; if still missing, a coach helps (raised hand).
-->

---

<!-- _class: divider -->
<!-- _header: Responsible use · Part D -->

# Safe or unsafe to paste?

A chat box is the counter of an office outside VSU.

<!--
3:05. Analogy first: whatever you hand over the counter leaves your desk, and you cannot take it back. Do first, explain after: pairs sort the cards now (3 minutes), then we reveal the 8 cards (about 20 seconds each) and wrap up with the one-question rule, summary table, and anonymizing steps. Part D has 10 minutes (3:05–3:15). If it is past 3:12, skip to the checkpoint and run the remaining debrief at the start of the 3:30 recap.
-->

---

<!-- _header: Lab 2.2 · Part D -->

# Part D: sort the 8 cards

- Work with your partner
- Cut out the 8 cards from the sheet
- Make two piles: safe and do not paste
- Ask: could it point to a real person?
- Then check your piles with the next slides

<!--
3:05–3:08. Give pairs 3 minutes to sort. Print one card sheet per pair. If time is short, participants finish the sort at the break.
-->

---

<!-- _header: Part D · Card 1 of 8 -->

# Card 1: safe or unsafe to paste?

> A class list with full names, home addresses, and mobile numbers

* ❌ **Do not paste.** Each line points to a real student. Use "Student A, Student B" instead.

<!--
Show of hands: thumbs up for safe, thumbs down for do not paste. Then press the right arrow to show the answer (in the PDF the answer is already visible).
-->

---

<!-- _header: Part D · Card 2 of 8 -->

# Card 2: safe or unsafe to paste?

> A list that says "Student A, Student B, …" with no contact details

* ✅ **Safe.** Labels like these point to no one, as long as no rare detail gives a student away.

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Part D · Card 3 of 8 -->

# Card 3: safe or unsafe to paste?

> A grade sheet showing each student's name and final grade

* ❌ **Do not paste.** Names with grades are personal information. Use five made-up rows.

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Part D · Card 4 of 8 -->

# Card 4: safe or unsafe to paste?

> A letter template with [Name], [Date], and [Office] placeholders

* ✅ **Safe.** Placeholders hold no one's details. Fill in the real ones yourself afterwards.

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Part D · Card 5 of 8 -->

# Card 5: safe or unsafe to paste?

> A medical certificate attached to an excuse letter

* ❌ **Do not paste.** Health details are sensitive personal information. Write "a documented medical reason".

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Part D · Card 6 of 8 -->

# Card 6: safe or unsafe to paste?

> A published VSU announcement

* ✅ **Safe.** It is already public.

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Part D · Card 7 of 8 -->

# Card 7: safe or unsafe to paste?

> A full draft research manuscript that is not yet published

* ❌ **Do not paste.** It is not public yet. Ask your research office first; paste your published abstract instead.

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Part D · Card 8 of 8 -->

# Card 8: safe or unsafe to paste?

> Your own course outline

* ✅ **Safe.** It is your own teaching document, meant to be shared.

<!--
Thumbs up or down, then reveal.
-->

---

<!-- _header: Responsible use · One question -->

# Ask one question before you paste

> **Could this text, alone or together with other details, point to a real person?**

- If **yes**, do not paste it
- Change it first, or use a placeholder
- Small details add up, like puzzle pieces
- The Data Privacy Act (RA 10173) covers both cases

<!--
3:11. Do first, explain after: now that pairs have sorted and checked all 8 cards, name the rule behind them. Source: templates/data-privacy-one-pager.md (RA 10173 Secs. 3(g), 3(l)). Personal information is like a puzzle piece: one piece, such as a section code, shows nothing; next to a birthday and a hometown, it shows a face. This card is a workshop aid, not legal advice.
-->

---

<!-- _header: Responsible use · Check your piles -->

# Safe vs. unsafe to paste

| Office task | ❌ Do not paste | ✅ Paste instead |
|---|---|---|
| **Student records** | Names, addresses, numbers | "Student A, Student B" |
| **Grades** | Names with final grades | Five made-up rows |
| **Health matters** | A medical certificate | "A documented medical reason" |
| **Letters** | Names a student and parent | `[Name]`, `[Date]`, `[Office]` |
| **Research** | An unpublished manuscript | Your published abstract |
| **Public documents** | — | VSU announcements, your course outline |

<!--
Matches the Data Privacy Card (templates/data-privacy-one-pager.md) and covers all 8 cards in card-sort-cards.md. All examples are made up. Ask two or three pairs which card they disagreed on. Unpublished research: ask your research office first; raw survey answers may hold respondents' personal data. The card also lists ID numbers (student and employee IDs, TIN, GSIS, SSS, PhilHealth): never paste them; use a placeholder such as [ID number].
-->

---

<!-- _header: Responsible use · What to do instead -->

# Anonymize before you paste

- To **anonymize** is to black out names on a photocopy
- Replace names with labels
- Delete ID numbers, birthdates, and addresses
- Blur rare details, like "only transferee"
- Ask the AI for sample data instead

> When unsure, do not paste. Ask your supervisor.

<!--
3:14. Source: templates/data-privacy-one-pager.md, "What to do instead". Also remind: share only what the task needs ("adequate and not excessive", RA 10173 Sec. 11(d)), and fill in real details yourself after the AI has drafted the template.
-->

---

<!-- _header: Lab 2.2 · Checkpoint -->

# Checkpoint: show your partner

- ✅ Repository open in Antigravity
- ✅ Three kinds of questions asked
- ✅ Your README commit is on github.com
- ✅ All 8 cards sorted and checked

> Not done yet? Raise your hand. Coaches come to you.

<!--
3:15. Walk the room and confirm. The module checkpoint: each participant has asked at least three different kinds of questions and saved one result in their repo. Anyone not finished completes it at the break or gets help in tomorrow's open clinic.
-->

---

<!-- _class: closing -->
<!-- _header: Break · 15 minutes -->
<!-- _paginate: skip -->

# Thank you

## 15-minute break · Day 1 recap and exit ticket next

Push your work before you leave your seat.

<!--
3:15–3:30 break. Remind participants to push their work and bring their laptop back. 3:30–4:00 is the Day 1 recap, exit ticket, and preview of Day 2.
-->
