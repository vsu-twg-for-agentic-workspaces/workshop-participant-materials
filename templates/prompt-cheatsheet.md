# 📋 Prompt cheat sheet: the C-R-I-S-P framework

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 3 — AI Agents & Token Management

A **prompt** is the request you type to an AI assistant. Think of it as the work request slip you hand to a new staff member on their first day: the clearer the slip, the better the work you get back.

**C-R-I-S-P** is a five-part checklist for writing that slip. Each letter stands for one thing the assistant needs to know. Use it every time you give an AI assistant or agent a task.

---

## The C-R-I-S-P framework

| Letter | Element | What to include | Example |
|:-:|---|---|---|
| **C** | **Context** | Who you are and what situation you are in | "I am an administrative officer preparing a travel memo." |
| **R** | **Role** | The role you want the AI to play | "Act as a university records assistant." |
| **I** | **Instruction** | The specific task | "Draft a one-page memo." |
| **S** | **Specifics** | Details, constraints, or required content | "Include date, venue, and a 3-bullet agenda." |
| **P** | **Parameters** | Format, length, tone, and style | "Formal tone; under 200 words; Markdown format." |

---

## Example: weak vs. strong prompt

### ❌ Weak prompt

```text
Write a memo about the training.
```

The assistant has to guess who is writing, to whom, about what, and how long it should be.

### ✅ Strong C-R-I-S-P prompt (sample data)

```text
Context: I am an administrative officer at VSU Tolosa preparing an
official travel memorandum.
Role: Act as a university records assistant experienced in formal
Philippine government correspondence.
Instruction: Draft a one-page travel memo addressed to the
Office of the President.
Specifics:
- Travel dates: November 10–12, 2026
- Destination: VSU Main Campus, Baybay City, Leyte
- Purpose: Participation in the Capacity Building in Using AI Agents
  and Workflows in the University workshop
- Include a 3-bullet summary of expected benefits to the office
Parameters: Formal tone; under 200 words; use Markdown with
appropriate headings; include a signature block placeholder.
```

---

## 10 ready-to-adapt office prompts for VSU faculty and staff

Replace each `[bracketed placeholder]` with your own details, then run the prompt.

> [!CAUTION]
> **Use sample or public information only.** Never paste student names, ID numbers, grades, home addresses, health information, or other personal data into an AI prompt. This is a requirement under the Data Privacy Act of 2012 (RA 10173). During the workshop, use the sample details your facilitator provides.

### 1. Travel memorandum

```text
Context: I am [job title] at [office or college].
Role: Act as a university records assistant.
Instruction: Draft a travel memorandum addressed to [office, e.g.,
Office of the President].
Specifics: Travel dates: [dates]. Destination: [place].
Purpose: [purpose]. Include 3 expected benefits.
Parameters: Formal tone; under 250 words; Markdown format.
```

### 2. Event announcement

```text
Context: I am organizing [event name] at VSU on [date].
Role: Act as a university communications officer.
Instruction: Write an event announcement for internal distribution.
Specifics: Audience: VSU faculty and staff. Venue: [venue].
Registration: [link or instructions]. Deadline: [date].
Parameters: Friendly but formal; under 150 words; plain text; no jargon.
```

### 3. Meeting minutes summary

```text
Context: I attended a [type] meeting on [date] about [topic].
Role: Act as an administrative assistant summarizing discussion points.
Instruction: Turn the rough notes below into clean meeting minutes.
Specifics: Include sections for Attendees, Agenda Items, Key Decisions,
and Action Items with owners and deadlines. List people by position
(e.g., "Records Officer"). Notes: [paste sample notes].
Parameters: Formal tone; use a table for action items; under 300 words.
```

### 4. Policy explainer for a non-specialist audience

```text
Context: Our office needs to explain [policy name] to non-specialist staff.
Role: Act as a plain-language writer for a Philippine government office.
Instruction: Rewrite this policy excerpt in plain language.
Specifics: Original text: [paste a public policy excerpt].
Audience: administrative staff with no legal background.
Parameters: Short sentences; bullet points for key rules; under 200
words; explain any legal term you keep.
```

### 5. Faculty profile or bio

```text
Context: I am a faculty member at VSU's [college or department].
Role: Act as a professional biography writer for an academic institution.
Instruction: Write a 100-word professional bio for a conference program.
Specifics: Name: [name]. Rank: [academic rank]. Research interests:
[areas]. Courses taught: [subjects]. Recent achievement: [achievement].
Use only details that are already public.
Parameters: Third person; formal; exactly 100 words.
```

### 6. Office report introduction

```text
Context: I am writing the [monthly/quarterly/annual] report for
[office name].
Role: Act as an experienced government report writer.
Instruction: Write a one-paragraph executive summary of the
reporting period.
Specifics: Key accomplishments: [list]. Challenges: [list].
Reporting period: [dates].
Parameters: Formal; active voice; under 150 words; no bullet points
in this section.
```

### 7. Invitation letter

```text
Context: I am inviting [speaker or guest] to [event] at VSU on [date].
Role: Act as an executive assistant drafting a formal invitation.
Instruction: Write an official invitation letter.
Specifics: Recipient: [name, title, institution].
Event: [name, date, venue, theme]. Logistics covered:
[accommodation, honorarium if any].
Parameters: Formal Philippine government letter format; a complimentary
close suited to academic correspondence; under 300 words.
```

### 8. Frequently asked questions (FAQ)

```text
Context: Our office receives many questions about [topic].
Role: Act as a helpful university information officer.
Instruction: Create a 5-question FAQ about [topic].
Specifics: Audience: [incoming students / faculty applicants / staff
new to the system]. Common questions: [list 3–5 questions you often
receive].
Parameters: Friendly tone; short answers (2–3 sentences each);
use a Q: / A: format.
```

### 9. Training evaluation summary

```text
Context: I collected [number] anonymous responses from a workshop
evaluation form.
Role: Act as a training coordinator summarizing participant feedback.
Instruction: Summarize the evaluation results into a short narrative
report.
Specifics: Ratings summary: [paste the summary table or key numbers,
with no names]. Top positive comments: [list]. Top concerns: [list].
Recommendations from participants: [list].
Parameters: Formal; use headings for Strengths, Areas for Improvement,
and Recommendations; under 400 words.
```

### 10. README for an office repository

A **README** is the "read me first" sheet at the front of a repository, the shared folder that remembers every change.

```text
Context: Our office, [office name], is creating a GitHub repository to
organize [documents/templates/policies].
Role: Act as a technical writer helping non-technical government staff.
Instruction: Write a README.md for this repository.
Specifics: Repository purpose: [one sentence].
Folders: docs/ (official documents), templates/ (reusable forms),
assets/ (images and logos). Main contact: [office email address].
Parameters: GitHub Flavored Markdown; friendly but professional tone;
under 150 words; include a "How to use" section with 3 steps.
```

---

## Your turn: write a C-R-I-S-P prompt

Pick a real task from your office. Write one line for each part, then type the whole prompt into your AI assistant. Use sample details only.

| Part | Your prompt |
|---|---|
| **C** — Context | |
| **R** — Role | |
| **I** — Instruction | |
| **S** — Specifics | |
| **P** — Parameters | |

---

## Make the first answer better

The first answer is a draft. Reply in the same chat to improve it:

- **Too long?** "Shorten this to under 100 words. Keep the three benefits."
- **Wrong tone?** "Make this more formal, as for the Office of the President."
- **Missing something?** "Add a line asking recipients to confirm by [date]."

---

> [!IMPORTANT]
> **Review every AI output before you use it.** Check it with the [5-point AI review checklist](ai-review-checklist.md):
> ✅ Facts · ✅ Sources · ✅ Tone · ✅ Privacy · ✅ Ownership
