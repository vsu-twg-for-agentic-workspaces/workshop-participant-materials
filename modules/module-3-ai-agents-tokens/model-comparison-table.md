# Model & IDE Agent Comparison

> [!IMPORTANT]
> This table is intentionally free of hard pricing numbers, which change frequently. **Facilitators must verify current plans, quotas, and free-tier limits from official sources within 1 week of delivery.**

> [!NOTE]
> Model families are named here (for example, "Claude Sonnet" or "Gemini Flash") rather than exact version numbers. Version numbers change every few months; the family names stay stable much longer.

---

## Table 1: AI Agent Models — General (Chat/Agent)

| Model | Provider | Free Tier? | Paid Tier? | Strength (1-line) | Good For |
|---|---|:-:|:-:|---|---|
| Claude (Haiku / Sonnet / Opus) | Anthropic | ✅ Limited (Claude Free) | ✅ Pro / Max / Team | Strong reasoning, long context, careful and nuanced responses | Drafting, analysis, long documents |
| GPT (ChatGPT) — standard, mini, and "Thinking" (reasoning) modes | OpenAI | ✅ Limited (ChatGPT Free) | ✅ Go / Plus / Pro / Business | Broad capability, strong multimodal, wide tool ecosystem | General tasks, image+text, coding |
| Gemini (Flash / Pro) | Google | ✅ Limited | ✅ Google AI Plus / Pro / Ultra | Tight Google Workspace integration; fast Flash model for simple tasks | Docs, Sheets, Drive workflows |
| Microsoft Copilot (Copilot app and Microsoft 365) | Microsoft | ✅ Limited (Copilot app) | ✅ Microsoft 365 subscription | Integrated into Windows and Office; familiar interface | Office documents, emails |
| Llama / Mistral / others | Meta / Mistral / etc. | ✅ Open source | ⭕ Self-hosted | Free and private; needs technical setup | Privacy-sensitive tasks (advanced users) |

---

## Table 2: AI Agents in IDEs

| Tool | IDE | Free Tier? | Paid Tier? | Strength (1-line) |
|---|---|:-:|:-:|---|
| GitHub Copilot | VS Code, JetBrains, Vim, and others | ✅ Limited (Copilot Free) | ✅ Pro / Pro+ (free Pro for verified teachers) / Business | Deep GitHub integration; inline code and chat suggestions |
| Google Antigravity | Standalone agentic IDE (built on VS Code) | ✅ Limited (free Google account) | ✅ Higher limits with Google AI Pro / Ultra | Agent-first workspace: agents plan, edit files, and check their own work |
| Claude Code | VS Code and Cursor (extension), terminal, desktop app | ❌ Needs a paid plan | ✅ Claude Pro / Max / Team | Strong code and document drafting; reads `CLAUDE.md` / `AGENTS.md`-style memory files |
| OpenAI Codex | VS Code and Cursor (extension), terminal, ChatGPT | ⚠️ Check current plan | ✅ ChatGPT Plus / Pro / Business | OpenAI-powered agent that edits files and can run tasks in the cloud |

> [!NOTE]
> For the workshop, participants use whichever tool they have active access to. The skills taught (prompting, reviewing output, committing to a repo) apply to all of the above.

> [!WARNING]
> **Not fully confirmed (2026-11-04):** whether Claude Code and Codex are included in the *free* Claude and ChatGPT plans. Official sources disagree or change often. Check [claude.com/pricing](https://claude.com/pricing) and the [Codex pricing page](https://learn.chatgpt.com/docs/pricing) before delivery.

---

## Pros and cons at a glance

Every tool has trade-offs, like choosing between a jeepney, a taxi and a private car. Participants compare them and choose for themselves. The Module 3 slides use this table.

| Tool | Pro | Con | How usage is counted |
|---|---|---|---|
| **Google Antigravity** | Free with a Google account; plans, edits and checks its own work | Free limits run out with heavy use; a `@vsu.edu.ph` account may need admin approval | Free-tier limits that refresh after a waiting period |
| **GitHub Copilot** | Deep GitHub integration; free Copilot Pro for verified teachers | Premium models are capped each month; sign-ups changed in 2026 | A monthly allowance of premium requests |
| **Claude Code** | Strong on long documents; reads `CLAUDE.md` / `AGENTS.md` memory files | No free tier | Plan limits that reset every few hours, plus weekly caps |
| **OpenAI Codex** | Edits files and runs tasks in the cloud | Free access changes often; check the current plan | Message limits per time window, by ChatGPT plan |
| **Claude** (browser) | Careful writing; long documents | Free limits are tight | Plan limits that reset every few hours |
| **ChatGPT** (browser) | Many tools; text and images | Best features need a paid plan | Message limits per time window, by plan |
| **Gemini** (browser) | Works with Docs, Sheets and Drive | Workspace features depend on your account | Daily limits that differ by model |
| **Microsoft Copilot** | Built into Windows and Office | Office features need a Microsoft 365 subscription | Depends on the Microsoft plan |

> [!NOTE]
> **Lab default and facilitator's pick.** Antigravity's free tier stays the default in every lab; participants may use another AI agent they already use. The lead facilitator shares their experience with the paid **Claude Team plan** on one clearly labeled "facilitator's pick" slide, always beside the free options (Antigravity free tier, Copilot Free, and the free Claude and Gemini in the browser).

> [!WARNING]
> The "How usage is counted" column describes each tool in general terms only. Limits change often; re-verify them on each tool's official page within 1 week of delivery and capture dated screenshots for the slides.

---

## Model tiers and effort levels

Two different settings change how much of your quota a task uses. The [Token-Budget Worksheet](../../templates/token-budget-worksheet.md) practises the second one, effort levels, because that is the setting participants see in Antigravity during the workshop.

### Model tiers (background knowledge)

Think of the tiers like jeepney, taxi and private car: all three get you there, but the cost per kilometer is different. A stronger model costs more **per token**. This grouping also guides the facilitators' own model choice; participants do not choose a model tier in the workshop.

| Model tier | Example models | Best for |
|---|---|---|
| **Light** | Gemini Flash, Claude Haiku, a GPT "mini" model | Formatting, proofreading, table cleanup |
| **Balanced** | Claude Sonnet, ChatGPT's default GPT model, Gemini Pro | Drafting, summarizing, explaining |
| **Advanced** | Claude Opus, GPT in "Thinking" mode, Gemini's top model | Complex reasoning, curriculum design |

### Effort levels (used in the token-budget exercise)

Think of walking, jogging and sprinting: the same route, but sprinting burns more energy. An effort level sets how long **one model** thinks before it answers. Higher effort means more thinking, so the same task uses **more tokens**; the price of each token does not change.

| Effort level | Teaching multiplier | Best for |
|---|:-:|---|
| **Low** | × 0.5 | Formatting, proofreading, table cleanup |
| **Medium** | × 1 | Drafting, summarizing, explaining |
| **High** | × 3 | Complex reasoning, curriculum design |

> [!NOTE]
> The multipliers are **round teaching numbers** for the exercise, not real measurements: tokens used = est. tokens at Medium × multiplier. Real use at High can be higher. Real plans count usage in different ways and change often, so this table still gives no hard pricing figures.

| Tool (free tier) | Where the effort setting appears | Status (checked 2026-11-13) |
|---|---|---|
| Google Antigravity | Model picker inside the message box: Gemini Flash with **Low / Medium / High** effort. The free tier still lists three other models, but each carries a notice that it will be limited to paid plans, so only Gemini Flash is usable for this workshop. **High** is preselected by default | ✅ Checked |
| ChatGPT Free | A single **Think** on/off toggle; no effort levels to choose from | ✅ Checked |
| Claude Free (chat only) | Model picker: Claude Sonnet or Claude Haiku, each with **Low / Medium / High / Extra / Max** effort; **Medium** is the default and recommended level. Older Sonnet models appear under **More models** | ✅ Checked |

> [!NOTE]
> Claude Free covers chat only; Claude's Cowork mode needs a paid plan. Re-check all three rows within 1 week of delivery.

---

## Which tool for which situation?

| Situation | Suggested tool |
|---|---|
| You have GitHub Education verified → free Copilot Pro | GitHub Copilot in VS Code |
| You have a Google account → Gemini free tier or a Google AI Pro plan | Gemini (browser or Workspace) |
| You prefer a conversational agent for drafting | Claude (claude.ai free) or ChatGPT free |
| You want an agentic IDE with memory/standards files | Google Antigravity, or Claude Code in VS Code |
| You want privacy / no cloud | Local Llama / Mistral (advanced setup, **not covered in this workshop**) |

---

*Last verified: 2026-11-04 against official product pages (GitHub Docs and Changelog, claude.com, code.claude.com, gemini.google, antigravity.google, learn.chatgpt.com). Facilitators: re-verify within 1 week of delivery.*
