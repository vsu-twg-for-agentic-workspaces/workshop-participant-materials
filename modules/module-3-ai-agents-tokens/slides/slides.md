---
marp: true
theme: vsu-workshop
paginate: true
footer: Visayas State University · Capacity Building in AI Agents & Workflows
title: Module 3 — AI agents, prompting and tokens
---

<!--
MODULE 3 SLIDE DECK · Day 2, 8:30–11:30

Covers the Day 2 recap quiz (8:30–8:50), M3.1 agents, LLMs and tokens (8:50–9:45), M3.2 C-R-I-S-P and
Lab 3.2 (10:00–10:45), M3.3 models, usage limits and the token-budget exercise (10:45–11:20), and the
open Q&A (11:20–11:30) of training-design.md §7–8. Speaker notes sit in comments like this one; they do
not appear on the slides.

Sources:
- Lab slides summarize modules/module-3-ai-agents-tokens/lab-handout.md (Lab 3.2, issue #14).
- C-R-I-S-P wording is from templates/prompt-cheatsheet.md (M10).
- Token-budget figures are from templates/token-budget-worksheet.md (M11), in the effort-level version of issue #71
  (Low / Medium / High on one model; the quota counts tokens used). Merge this deck with or after that worksheet update. The answer key
  (templates/token-budget-answer-key.md) stays with facilitators; it is not on any slide.
- Tool names, free/paid labels, pros and cons are from modules/module-3-ai-agents-tokens/model-comparison-table.md
  (last verified 2026-11-04).

FACILITATORS, within 1 week of delivery:
- Re-verify every tool, plan name, free tier and usage limit on the M3.3 slides against the official pages.
- Capture dated screenshots of each tool's official plan or usage-limit page (Antigravity, GitHub Copilot,
  Claude, ChatGPT/Codex, Gemini) and show them after the "How each tool counts usage" slide. State the
  capture date on screen. Do not type prices or quotas onto the slides.

Build from the repository root (Node.js 18 or newer; the PDF step uses Chrome or Edge):

  npx @marp-team/marp-cli@4.5.1 modules/module-3-ai-agents-tokens/slides/slides.md --theme-set templates/marp-vsu-theme.css -o modules/module-3-ai-agents-tokens/slides/slides.html
  npx @marp-team/marp-cli@4.5.1 modules/module-3-ai-agents-tokens/slides/slides.md --theme-set templates/marp-vsu-theme.css --pdf --allow-local-files -o modules/module-3-ai-agents-tokens/slides/slides.pdf

Build the PDF while online so the theme fonts load. Present from the PDF if the venue Wi-Fi is weak.
All examples use sample data only.
-->

<!-- _class: title -->
<!-- _header: Day 2 · Module 3 -->
<!-- _paginate: skip -->

# AI agents, prompting and tokens

## Capacity Building in Using AI Agents and Workflows in the University

Jomari Joseph A. Barrera · Kyle Anthony F. Nierras · Graeme Xyber N. Pastoril · DCST

<!--
8:30. Show while participants settle in. Day 2 theme: work smarter with agents.
-->

---

<!-- _class: divider -->
<!-- _header: Recap quiz · 8:30–8:50 -->

# Five questions about yesterday

Not graded. Answer with your partner.

<!--
8:30–8:50. Retrieval practice: recalling yesterday helps it stick. Read each question aloud, give pairs 30 seconds, then take answers from the room before showing the answer slide. Keep the last 5 minutes for questions from Day 1.
-->

---

<!-- _header: Recap quiz · Questions -->

# Recap quiz

1. A repository is like a ___ that remembers every change.
2. What does a **commit** save?
3. What does **Push** do?
4. Which approval mode do we keep: **Request Review** or **Turbo**?
5. Safe to paste: real names with grades, or "Student A, Student B"?

<!--
8:30–8:42. One question at a time. Pairs write their answers on scratch paper; nothing is collected.
-->

---

<!-- _header: Recap quiz · Answers -->

# Check your answers

1. A **shared folder** that remembers every change
2. A saved version of your files, with a message
3. Sends your commits to GitHub
4. **Request Review:** the agent asks before sensitive steps
5. **"Student A, Student B":** never paste real records

> Missed one? That is what review is for. Ask now.

<!--
8:42–8:50. Ask for a show of hands per question: "Who got this one?" Re-explain any question that fewer than half got right. Then open the floor for Day 1 questions; park long ones on the parking-lot board for the 11:20 Q&A.
-->

---

<!-- _class: divider -->
<!-- _header: M3.1 · 8:50–9:45 -->

# How AI agents work

What happens after you press Enter.

---

<!-- _header: M3.1 · Goals -->

# This morning, you will

- Tell a chat assistant from an agent
- Explain how an AI writes, in plain words
- Spot why long chats go wrong
- Write strong prompts with **C-R-I-S-P**
- Plan a month of AI use on a budget

<!--
8:50–8:52. Do first, explain after: yesterday you already used an agent. This morning explains what was happening, then you use it better.
-->

---

<!-- _header: M3.1 · Assistant vs. agent -->

# A chat assistant answers; an agent acts

![w:1000 Both get the same request, draft a memo on office hours. Left, the chat assistant replies with a memo in the chat, and you copy, paste, and save it yourself. Right, the agent plans by reading README.md and MEMORY.md, writes docs/office-hours-memo.md, re-reads it for mistakes, and the file is saved for you to review](../../../assets/images/module-3/answer-vs-act.svg)

One **tells you** how to write the memo. The other **writes and files** it.

<!--
8:52–8:58. Analogy first: two new staff members get the same request. One tells you what to write; the other writes it and puts it in the folder. Walk the left panel, then the right: plan, act, check.
Examples: a chat assistant is Claude or Gemini in the browser; an agent is Antigravity in your repository. Connect to Lab 2.2: the weak-prompt runs used "Answer in the chat only" to make the agent behave like a chat assistant.
Ask: "Which tasks in your office would you hand to the one who acts?"
-->

---

<!-- _header: M3.1 · Tools and permissions -->

![bg right:42% contain The Antigravity Local Permissions menu under the message box, with Request Review selected alongside Auto and Turbo](../../../assets/images/module-3/local-permissions-picker.png)

# An agent works with your permission

- Like a new staff member with an office key
- It can read files, edit files, and run commands
- **Request Review** mode asks before sensitive steps
- Allow one step at a time

> You stay the author. The agent is your assistant.

<!--
8:58–9:01. Point at the picker: this is the Request Review mode participants chose in Lab 2.2. Keep Request Review, not Turbo. Permissions decide which tools the agent may use; give it the least it needs for the task. If a pop-up asks to allow a step, read it and allow that one step only.
-->

---

<!-- _header: M3.1 · How an LLM works -->

# A very well-read autocomplete

![w:1000 Left, a phone keyboard suggests file, document, and report after "Please find attached the". Right, an LLM does the same one piece at a time: it adds "signed", then "memo", then a full stop, predicting again each round. It predicts likely text; it does not look things up](../../../assets/images/module-3/autocomplete.svg)

This is a **large language model (LLM)**. It learned from a huge library of text.

<!--
9:01–9:06. No math. Cover the right half first and play the game: "Please find attached the ___." The room will say "file" or "document": that is prediction. Then reveal the right half: the LLM does the same, very well, over and over, one piece at a time.
Plain-language definition from training-design.md §8 Module 3: a very well-read assistant that predicts helpful text. It can sound confident and still be wrong, which is the next slide.
-->

---

<!-- _header: M3.1 · Hallucination -->

# Confident is not the same as correct

![w:1000 A question about a records management seminar that your files do not answer. The AI replies confidently anyway, with a date, a room, a 500-peso fee, and a VSU memorandum number, all underlined as invented: not in your files, made up, cannot be found. All details are made up for this example](../../../assets/images/module-3/hallucination.svg)

An AI that guesses like this is **hallucinating**.

<!--
9:06–9:11. Analogy first: ask a guest speaker for a date they do not know, and some will guess with a smile. Then the picture: every underlined detail sounds official and is invented. All details on the slide are made up.
Hallucination = a confident but incorrect AI answer (glossary). Ask: "Lab 2.2: did your assistant guess anything?" Take one or two examples from yesterday's Part B. A strong prompt reduces guessing because the facts are in the prompt (Specifics), but never removes it.
-->

---

<!-- _header: M3.1 · The review habit -->

# Review every answer: five points

- ✅ **Facts:** names, dates, figures
- ✅ **Sources:** anything you cannot verify
- ✅ **Tone:** fits our office and audience
- ✅ **Privacy:** nothing sensitive in or out
- ✅ **Ownership:** you read it and made it yours

<!--
9:11–9:13. Same checklist as Day 1 (templates/ai-review-checklist.md). The seminar answer on the last slide fails Facts and Sources. It comes back in Lab 3.2, Part B.
-->

---

<!-- _header: M3.1 · Tokens -->

# Tokens: how AI counts text

![w:1000 Text cut into coloured chips. "Please draft a memo for the Records Section." is 8 words and about 9 tokens. The long word accreditation is about 3 tokens. The Waray greeting "Maupay nga aga" is 3 words and about 6 tokens. Illustrative splits](../../../assets/images/module-3/token-chips.svg)

1 token ≈ ¾ of an English word · your prompt **and** the reply both count

<!--
9:13–9:20. Analogy first: tokens are like coins that pay for every message, both the words you send and the words it writes back. Usage limits are often based on tokens.
Walk the three rows. The splits are illustrative only: each tool cuts text a little differently. The point is the rule of thumb (1 token ≈ 3/4 of a word, so 100 words ≈ 130 tokens) and that Tagalog, Cebuano and Waray often take more tokens than English words of the same length.
Source: training-design.md §8 and the Token-Budget Worksheet ("about 3/4 of an English word").
-->

---

<!-- _header: M3.1 · Context window -->

# The context window: a working desk

![w:1000 A desk holds what the AI can see at once: README.md, replies, and messages. A new message arrives from the right; the desk is full, so the oldest paper, your first instructions, falls off the left edge. Long chat, full desk, early details are forgotten](../../../assets/images/module-3/context-desk.svg)

That is why each new task starts a **new conversation**.

<!--
9:20–9:28. Training-design.md §8: the assistant's "working desk": how much it can see at once. Your chat, files and replies all sit on it. Ask: "Have you seen a long chat forget something you said at the start?" Point at the paper falling off the left.
The habits that keep the desk clear (new conversation per task, attach only what the task needs, key facts in the prompt) come back in M3.3 as the habits that stretch your usage limit. This is why Lab 3.2 starts a new conversation for each task.
-->

---

<!-- _header: M3.1 · Memory files -->

# Memory files: standing instructions

- Like the orientation notes for new office staff
- A Markdown file you point the agent to
- Your repository has one: `MEMORY.md`
- Some agents read `AGENTS.md` on their own
- Write your office rules once, not in every prompt

<!--
9:28–9:32. Lab 1.2 described MEMORY.md as a briefing sheet for AI assistants. No agent loads MEMORY.md by itself: the try-it on the next slide names it in the prompt. Some agents read a file with a set name automatically (for example AGENTS.md, or CLAUDE.md for Claude Code). This repository's own AGENTS.md is a real example: open it on screen briefly. It sets tone, naming and privacy rules for every agent that works here.
-->

---

<!-- _header: M3.1 · Try it now -->

# Watch an agent plan

- Open your repository in Antigravity (or your own agent)
- Start a **new conversation**
- Send the prompt below, **once**
- Watch the steps it lists before it answers

```text
List the files in my repository and say what each one is for.
Use MEMORY.md to explain my rules. Answer in the chat only.
Do not create or change any files.
```

<!--
9:32–9:42. One message each. Point out the agent's plan or steps, the files it reads, and whether it used MEMORY.md. Ask two participants to read out one thing the agent got right and one thing it guessed. If someone hits a usage limit, they read a partner's screen.
-->

---

<!-- _header: M3.1 · Wrap-up -->

# Five ideas to keep

- An **agent** acts; a chat assistant answers
- An **LLM** predicts text; it can guess wrong
- **Tokens** measure how much you use
- The **context window** is a desk that fills up
- **Memory files** hold your standing rules

<!--
9:42–9:45. Then the 15-minute break. Ask participants to keep Antigravity open and their Prompt Cheat Sheet on the desk.
-->

---

<!-- _class: closing -->
<!-- _header: Break · 9:45–10:00 -->
<!-- _paginate: skip -->

# Break

## 15 minutes · C-R-I-S-P prompting next

Keep your laptop open and your Prompt Cheat Sheet ready.

---

<!-- _class: divider -->
<!-- _header: M3.2 · 10:00–10:45 -->

# Write prompts that work

A clear request slip gets clear work back.

---

<!-- _header: M3.2 · The idea -->

# A prompt is a work request slip

- Imagine a new staff member on day one
- A vague slip gets vague work back
- They guess who, what, and how long
- Your request to an AI is a **prompt**
- **C-R-I-S-P** is a checklist for the slip

<!--
10:00–10:02. Wording from the Prompt Cheat Sheet (templates/prompt-cheatsheet.md).
-->

---

<!-- _header: M3.2 · Weak prompt -->

# A weak prompt

```text
Write a memo about the training.
```

- Who is writing, and to whom?
- Which training, which dates, which place?
- How long, and how formal?

> The assistant has to guess all of these.

<!--
10:02–10:04. Show only the prompt first and ask the room to shout out what is missing before revealing the bullets. Every answer is something the AI would otherwise guess.
-->

---

<!-- _header: M3.2 · C-R-I-S-P -->

# C-R-I-S-P fills every gap

![w:1060 Left, the weak prompt "Write a memo about the training." leaves three questions to guess. Right, the same request with C-R-I-S-P, one coloured band per letter: Context, an administrative officer at VSU Tolosa preparing a travel memo; Role, a university records assistant; Instruction, draft a one-page travel memo to the Office of the President; Specifics, November 10 to 12, 2026, VSU Main Campus, 3 benefits; Parameters, formal, under 200 words, Markdown, signature placeholder. Sample data](../../../assets/images/module-3/crisp-prompt.svg)

<!--
10:04–10:08. Read one band at a time and match it to a red question on the left: Context and Role answer "who", Specifics answers "which, when, where", Parameters answers "how long, how formal". Instruction is the task itself.
Wording matches M10 (cheat sheet, page 1) and training-design.md §8; the bands are shortened from the cheat sheet's weak vs. strong example (same facts; the full version is on the cheat sheet). This is also Task 1 of the lab, so do not linger: participants write their own version first in Part A.
-->

---

<!-- _class: divider -->
<!-- _header: M3.2 · Lab 3.2 · 10:08–10:45 -->

# Lab 3.2: prompt makeover

Your handout has every step. These slides are the map.

<!--
Hand out the printed Lab 3.2 handout (6 pages). Participants already have the Prompt Cheat Sheet and Token-Budget Worksheet. Pairs sit together.
-->

---

<!-- _header: Lab 3.2 · Map -->

# Lab 3.2 in four parts

| Part | What you do | Time |
|---|---|:-:|
| **A** | Rewrite five weak prompts on paper | 12 min |
| **B** | Pair swap: chat answer vs. agent | 15 min |
| **C** | Fix the agent's file and save your prompts | 10 min |
| **D** | Token budget, in M3.3 | 15 min |

Raise your hand if you have a question or get stuck.

<!--
Before you start (handout): Antigravity open, repository open as a project, approval mode on Request Review, Commit button working.
Catch-up shortcut (handout): if someone is behind at 10:30, they rewrite Tasks 1 and 3 only, run Task 1 with a partner, fix the agent's file and save those prompts.
-->

---

<!-- _header: Lab 3.2 · Part A -->

# Part A: rewrite five weak prompts

- Five office tasks, each with sample details
- Write one line for each C-R-I-S-P letter
- Add the **Save as** line to your Instruction
- Work alone; no cheat sheet yet
- Use only the sample details in the handout

<!--
10:08–10:20. Tasks: 1 travel memo, 2 event announcement, 3 meeting minutes, 4 policy explainer, 5 FAQ. Privacy: the handout's sample details only; never real names, IDs or grades (RA 10173).
-->

---

<!-- _header: Lab 3.2 · Part B -->

# Part B: chat answer vs. agent

- Split the runs: one sends weak, one sends rewrite
- **New conversation** for each prompt
- Weak prompt: add "Answer in the chat only"
- Read the agent's file in **Review**
- Fill in one comparison row, then swap roles

> Each of you sends **one** message per task.

<!--
10:20–10:35. Order: Task 1, then Task 3 with roles swapped, then Task 2 if time allows; Tasks 4 and 5 stay on paper. Remind them: Shift+Enter for a new line if Enter sends. Request Review mode only; allow one step at a time.
Last 3 minutes: compare rewrites with the cheat sheet (Tasks 1–5 = cheat-sheet prompts 1, 2, 3, 4 and 8).
-->

---

<!-- _header: Lab 3.2 · Part C -->

![bg right:40% contain The Commit window in Antigravity with a commit message typed in](../../../assets/images/lab-3-2/04-commit-dialog.png)

# Part C: fix it, save it, push it

- Ask the agent to fix placeholders like `[Name]`
- Check the change in **Review**
- Ask the agent to save `docs/my-prompts.md`
- **Commit** with a clear message
- **Push**, then check `docs/` on github.com

<!--
10:35–10:45. The file view in Antigravity is read-only (Preview/Raw, View Diff only), so participants ask the agent for each fix, as in the demo video: "In docs/travel-memo.md, replace [Date] with November 2, 2026 and delete the Travel Summary section I did not ask for." Then Review: red lines removed, green lines added. docs/my-prompts.md holds the two prompts they ran (Tasks 1 and 3; three if they ran Task 2); Tasks 4 and 5 stay on the handout. Commit message from the handout: "Add my agent-made file and C-R-I-S-P prompts". If there is no Commit button, Git was installed while Antigravity was open: close it completely and reopen; if still missing, a coach helps (raised hand). If a usage-limit message appears, stop sending and let the partner run the next prompt.
-->

---

<!-- _class: divider -->
<!-- _header: M3.3 · 10:45–11:20 -->

# Choose your tools wisely

Many tools, different limits, one set of habits.

<!--
10:45. About 20 minutes of talk (10:45–11:05), then 10 minutes of the token-budget exercise (11:05–11:15) and 5 minutes of answers (11:15–11:20).
-->

---

<!-- _header: M3.3 · Tool map -->

# Two questions pick your tool

![w:1000 A two-by-two map. Columns: free with limits, and paid. Rows: agents that edit your files, and chat in the browser. Free agents: Antigravity, today's default; GitHub Copilot Free; free Copilot Pro for verified teachers. Paid agents: Claude Code; GitHub Copilot paid plans; OpenAI Codex, check the plan. Free chat: Claude, ChatGPT, Gemini, Microsoft Copilot. Paid chat: Pro or Plus for one person every day; Team or Business for an office with a shared bill and admin controls](../../../assets/images/module-3/tool-map.svg)

Does it **answer** or **act**? Can you **pay**, or not yet?

<!--
10:45–10:51. Read the map row by row. The two questions come from this morning: answer vs. act (M3.1) and usage limits (next slides). No budget? The whole left column is free, and it covers every lab today. Browser chats answer; they do not edit your repository: use them for drafting and paste the results yourself.
Ask: "Which of these do you already use at work?" Show of hands. The point is choice: the skills from this morning work in all of them. Antigravity stays the default in the labs; participants who already use another capable agent (Claude, Copilot, Codex) may keep using it.
Pros and cons per tool (for questions): model-comparison-table.md, Tables 1 and 2 and the pros-and-cons section (last verified 2026-11-04). Re-verify within 1 week of delivery. Whether Codex is in the free ChatGPT plan is not fully confirmed, so the map says "check the plan"; settle it at the pre-delivery check using the Codex pricing page and move Codex to the free column if it is.
Plan names differ by tool (for example Copilot Pro, ChatGPT Plus, Claude Team, Google AI Pro); Enterprise plans cover a whole institution with contracts and policies. Business and enterprise plans usually add admin controls and data terms; check them with your office before buying for official work.
-->

---

<!-- _header: M3.3 · Facilitator's pick -->

# Lead facilitator's pick: Claude Team plan

- My own choice, not a workshop requirement
- A paid plan, bought per seat for an organization
- I use it to draft and review materials like these
- Strong on long documents and memory files
- Your free options work for every lab today

> Personal recommendation, not a VSU endorsement. Compare, then choose.

<!--
10:51–10:54. [M3 facilitator]: share two or three outputs made with the Claude Team plan (sample data only; no real names or records). Keep it to 3 minutes. The slide is the lead facilitator's pick, in the first person; if [M3 facilitator] is not the lead facilitator, say "the lead facilitator's pick" aloud and show the lead facilitator's outputs. The disclaimer stays on the slide. Re-verify the plan name and terms within 1 week of delivery.
-->

---

<!-- _header: M3.3 · Usage limits -->

# Every tool has usage limits

- Like load on a prepaid phone: it runs out
- Each tool counts usage its own way
- Higher effort and stronger models use it faster
- When it runs out: wait, go lighter, or upgrade
- Limits and prices change often

<!--
10:54–10:56. "Premium requests" is GitHub Copilot's word for this. We say "usage limits" because every tool has them.
-->

---

<!-- _header: M3.3 · How tools count -->

# How each tool counts usage

| Tool | How usage is counted |
|---|---|
| **Antigravity** (free) | Limits that refresh after a waiting period |
| **GitHub Copilot** | A monthly allowance of premium requests |
| **Claude** plans | Limits that reset every few hours, plus weekly caps |
| **ChatGPT / Codex** | Message limits per time window, by plan |
| **Gemini** (free) | Daily limits that differ by model |

Facilitator screenshots, dated, follow this slide.

<!--
10:56–11:00. FACILITATORS: re-verify these descriptions against each tool's official plan or usage page within 1 week of delivery, then insert one dated screenshot slide per tool after this slide (capture date on screen). Do not type prices or exact quotas onto the slides.
-->

---

<!-- _header: M3.3 · Effort levels -->

# Walk, jog, or sprint?

![w:1000 Three cards for the same task, estimated at 2,000 tokens on Medium. Low effort, a walk: times 0.5, about 1,000 tokens, for formatting and proofreading. Medium, a jog: times 1, about 2,000 tokens, for drafting and summarizing. High, a sprint: times 3, about 6,000 tokens, for complex reasoning and curriculum design. Round teaching numbers](../../../assets/images/module-3/effort-levels.svg)

<!--
11:00–11:03. Analogy first: walking, jogging and sprinting cover the same route, but sprinting burns more energy. In the same way, one model can work at a low, medium or high **effort level**. Higher effort thinks longer, so it uses more tokens. Antigravity shows the effort level in the model picker (Gemini Flash on the free tier); other assistants may call it "thinking". Do not ask participants to change it today.
The multipliers are round teaching numbers; real use at High can be higher. The three bars are the worked example for Part D: a task estimated at 2,000 tokens uses about 1,000 on Low, 2,000 on Medium and 6,000 on High. Good to know: different models (light, balanced, advanced) also differ in price per token; see model-comparison-table.md.
Matches the effort-level worksheet from issue #71.
-->

---

<!-- _header: M3.3 · Cost habits -->

# Habits that stretch your limit

- Start a **new conversation** for each new task: a clear desk
- Attach only the files the task needs
- Put key facts in the prompt, not 20 messages ago
- Ask for concise output: "under 200 words"
- Use **Low effort** for simple tasks
- Break big tasks into smaller ones

<!--
11:03–11:05. The desk habits from M3.1 and the token-saving habits are the same list: a clear desk is also a cheaper desk. Same as the "Token-saving habits" table on the worksheet. Next: practise choosing effort levels on a budget.
-->

---

<!-- _header: Lab 3.2 · Part D -->

# Part D: plan a month on a budget

- Budget: **100,000 tokens** for the month
- Six office tasks on your worksheet
- Pick an effort level for each task
- Tokens used = **est. tokens at Medium × multiplier**
- Alone 10 min, then compare with your partner

> Higher effort means more thinking, so more tokens.

<!--
11:05–11:15. Worksheet figures (M11): 100,000 tokens; est. tokens are at Medium effort; multipliers 0.5 / 1 / 3 (round teaching numbers; real use at High can be higher). Rule of thumb on the worksheet: short prompt and reply ≈ 500–1,000 tokens; long document summary ≈ 2,000–5,000; multi-step agentic task ≈ 5,000–20,000.
Worked example if asked: a task estimated at 2,000 tokens uses about 1,000 on Low, 2,000 on Medium and 6,000 on High.
Real tools count differently (some reset every few hours); the monthly budget is a teaching model.
-->

---

<!-- _header: Lab 3.2 · Part D debrief -->

# Compare with your partner

- Which tasks fit **Low** effort? Why?
- Which need **Medium** or **High**? Why?
- Did you stay within 100,000 tokens?
- One habit you will use to spend fewer tokens

<!--
11:15–11:19. Go over the answers using templates/token-budget-answer-key.md (facilitator copy only; do not project it). There is no single right answer; reward clear reasons. Participants correct their worksheets and keep them.
-->

---

<!-- _header: Module 3 · Checkpoint -->

# Checkpoint: show your partner

- ✅ 5 rewritten prompts on your handout
- ✅ Comparison table, at least two rows
- ✅ Agent's file and `docs/my-prompts.md` on github.com
- ✅ Completed Token-Budget Worksheet

> Not done yet? Raise your hand. Coaches come to you.

<!--
11:19–11:20, the last minute of the debrief, so the 10-minute Q&A starts on time. Matches the Lab 3.2 checkpoint. Anyone not finished completes it at lunch or at home.
-->

---

<!-- _header: Module 3 · Recap -->

# What you did this morning

- Watched an **agent** plan, act, and check
- Saw why AI can sound sure and still be wrong
- Counted **tokens** and kept the **desk** clear
- Rewrote five prompts with **C-R-I-S-P**
- Planned a month of AI use on a **budget**

> Next, Module 4: the whole workflow, from request to filing, in your own office's repository.

<!--
11:20, under a minute, then straight into the Q&A. Each line matches one of the morning's goals on the "This morning, you will" slide.
-->

---

<!-- _header: Open Q&A · 11:20–11:30 -->

# Your questions

- Questions from the parking-lot board
- Anything about agents, prompts or limits
- Which tool will you try after the workshop?

<!--
11:20–11:30. Answer the parked questions first. Anything that needs a longer answer goes to the break, to lunch, or to a coach.
-->

---

<!-- _class: closing -->
<!-- _header: Next · Module 4.1 at 11:30 -->
<!-- _paginate: skip -->

# Thank you

## Next: Module 4.1, project management, at 11:30

Push your work before the next session starts.

<!--
11:30 Module 4.1 starts right away: Issues, Pull Requests and the project board. Lunch is 12:20–1:00, then Lab 4.2 and the mini-capstone.
-->
