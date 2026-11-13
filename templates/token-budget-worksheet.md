# 💰 Token-Budget Worksheet

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** 3 — AI Agents & Token Management  
**Printable version:** [token-budget-worksheet.pdf](token-budget-worksheet.pdf) (A4)

> [!NOTE]
> This worksheet helps you think about how to use your AI tool's monthly quota wisely. There are no right or wrong answers — the goal is to practise choosing how hard the AI should work on each task.

---

## Background: what is a token?

Think of a token like a load on a prepaid phone: every message you send and every reply you get uses up a little of it. In AI tools, a **token** is roughly ¾ of an English word. AI tools measure usage in tokens — both what you send (your prompt) and what the AI sends back (its response).

**Rule of thumb:**
- A short prompt + short response ≈ 500–1,000 tokens
- A long document summary ≈ 2,000–5,000 tokens
- A multi-step agentic task ≈ 5,000–20,000 tokens

---

## Scenario

You have a **monthly quota** of **100,000 tokens** in your free-tier AI account. The quota counts every token the AI uses, including the tokens it spends thinking. You have 6 tasks to complete this month. Your goal: finish all 6 tasks without running out of quota.

For each task, you choose an **effort level**: how long the AI thinks before it answers. Antigravity shows the effort level in the model picker; other assistants may call it "thinking".

| Effort level | Multiplier | Best for |
|---|---|---|
| **Low** | × 0.5 | Simple formatting, proofreading, table cleanup |
| **Medium** | × 1 | Drafting documents, summarizing, explaining concepts |
| **High** | × 3 | Complex reasoning, curriculum design, multi-step analysis |

### How the multiplier works

Think of walking, jogging and sprinting: all three cover the same route, but sprinting burns far more energy. In the same way, one model can work at a low, medium or high effort level. Higher effort means more thinking, so the same task uses **more tokens**.

> **Tokens used = Est. tokens at Medium × multiplier**

| Example | Est. tokens at Medium | Multiplier | Tokens used |
|---|---|---|---|
| A task on **Low** effort | 2,000 | × 0.5 | **1,000** |
| The same task on **Medium** effort | 2,000 | × 1 | **2,000** |
| The same task on **High** effort | 2,000 | × 3 | **6,000** |

> [!IMPORTANT]
> Choosing a lower effort level does not change the price of each token. It makes the AI think less, so the task **uses fewer tokens**. The multipliers are round teaching numbers; real use at High can be higher. Your quota counts **tokens used**, so always budget with that column.

> [!TIP]
> **Good to know: model tiers.** Different models also differ in cost: a stronger (advanced) model costs more per token than a lighter one. In the workshop you use one model in Antigravity (Gemini Flash), so this exercise uses effort levels only. See the [model comparison table](../modules/module-3-ai-agents-tokens/model-comparison-table.md).

---

## Your 6 tasks this month

| # | Task | Effort level | Est. tokens at Medium | Multiplier | Tokens used (est. × multiplier) | Reasoning |
|:-:|---|---|---|---|---|---|
| 1 | Fix spelling and grammar in a 500-word memo | | | | | |
| 2 | Draft a 3-page event programme from bullet-point notes | | | | | |
| 3 | Summarize a 10-page policy document into 5 key points | | | | | |
| 4 | Design a 2-hour training curriculum for new office staff | | | | | |
| 5 | Reformat a table of data from Word into Markdown | | | | | |
| 6 | Write a detailed risk assessment for a university project | | | | | |
| | **Total** | | | | | |

---

## Fill in the table above, then answer

1. Which tasks would you run on **Low** effort? Why?

   > _Your answer:_

2. Which tasks need **Medium** or **High** effort? Why?

   > _Your answer:_

3. After adding up your **tokens used**, do you stay within the 100,000-token quota? If not, what would you change?

   > _Your answer:_

4. What is one habit you can adopt to use fewer tokens per session?

   > _Your answer:_

---

## Token-saving habits

| Habit | Why it helps |
|---|---|
| Start a new chat session for each new task | Avoids carrying irrelevant context, which adds to the input token count |
| Attach only the files you need | Every attached file costs tokens — attach only what is necessary |
| Ask for concise output | "Under 200 words" in your prompt cuts response tokens significantly |
| Use low effort for simple tasks | Less thinking means fewer tokens, so the same simple task uses less of your quota |
| Break big tasks into smaller ones | Smaller focused prompts are easier for the model and cheaper |
