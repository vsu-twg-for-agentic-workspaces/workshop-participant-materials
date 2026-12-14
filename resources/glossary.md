# 📖 Glossary

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University
**Institution:** Visayas State University (VSU)

> Terms are listed alphabetically.

---

| Term | Meaning |
|---|---|
| **Agent** | An AI that plans and takes actions, not just answers questions. Unlike a simple chat assistant, an agent can read files, execute steps, check its own work, and make decisions across multiple actions. |
| **Agent context** | The combination of files, instructions, and conversation history that an AI agent uses when completing a task. The larger the context, the more tokens are consumed. |
| **Branch** | A parallel copy of a repository where you can make changes safely without affecting the main version. When your work is ready, you merge it back. Analogy: a photocopy of a document that you mark up before deciding to update the original. |
| **Clone** | Making a copy of an online repository on your own laptop, linked to the original. Analogy: downloading a shared folder that stays connected to the online copy, so your changes can go back to it. |
| **Commit** | A saved snapshot of changes to files in a repository, with a short message describing what changed. Analogy: a "Save + label" that is permanently stored and can be retrieved anytime. |
| **Context window** | The maximum amount of text (measured in tokens) that an AI model can consider at once. If a conversation or document exceeds the context window, earlier content is "forgotten." Analogy: the size of an AI's working desk — only what fits on the desk is visible. |
| **Git** | The "Track Changes" engine for a whole folder: a version control system, meaning software that tracks changes to files over time, locally on your computer. GitHub is a website that hosts Git repositories and adds collaboration features. Install Git before the workshop (**Git for Windows** on Windows; the macOS installer from git-scm.com on a Mac); Antigravity needs it for its **Commit** and **Push** buttons. |
| **GitHub** | An online platform for hosting Git repositories, collaborating on files, managing tasks (Issues, Pull Requests), and running automated workflows. |
| **GitHub CLI** (`gh`) | A free helper that lets you, or an AI agent, work with GitHub by typed **commands** instead of clicks. Analogy: a phone line between your laptop and GitHub that the agent can use for you. In the workshop, Antigravity uses it to **clone** your repository onto your laptop; you only type `gh auth login` once, in the Pre-Workshop Kit. |
| **GitHub Education** | A free program that gives verified teachers and students access to professional GitHub tools (GitHub Pro, Copilot Pro, etc.). |
| **Hallucination** | A confident but incorrect or fabricated answer from an AI model. Names, dates, citations, and statistics are especially prone to hallucination. Always verify AI output. |
| **Issue** | A task, idea, bug report, or discussion item in a GitHub repository. Issues can be assigned, labeled, and linked to branches and Pull Requests. Analogy: a to-do card with a conversation thread attached. |
| **Large language model (LLM)** | The underlying technology behind AI chat tools. An LLM predicts helpful text based on patterns learned from large amounts of text. It can produce fluent and plausible output — but it can also be wrong. |
| **Markdown** | A simple text formatting language that uses symbols (`#` for headings, `**` for bold, `-` for lists) to create structured documents. GitHub renders Markdown files automatically. |
| **Memory file** | A Markdown file (e.g., `AGENTS.md` or `MEMORY.md`) placed in a repository that AI agents read automatically to apply the team's writing, naming, and workflow standards. It is the team's shared instruction layer for AI tools. |
| **Merge** | The act of combining changes from a branch into the main branch of a repository, usually after a Pull Request has been reviewed and approved. |
| **Prompt** | The instruction or question you give an AI agent. A well-structured prompt (using frameworks like C-R-I-S-P) produces significantly better output than a vague request. |
| **Pull Request (PR)** | A formal request to review and merge changes from a branch into the main branch. Analogy: "Please check my edits before they go live." |
| **README.md** | The front-page document of a GitHub repository. It describes what the project is, why it exists, how to use it, and who maintains it. |
| **Repository (repo)** | A project folder tracked by Git. It stores files, their complete change history, and collaboration metadata (Issues, PRs, etc.). Analogy: a shared folder that remembers every version of every file. |
| **Standards file** | A document that sets shared rules for how AI agents should behave and produce output within a project. `AGENTS.md` is a common name for one. |
| **Token** | The unit of text used to measure AI usage. Roughly ¾ of an English word. AI tools count tokens for both what you send (your prompt) and what the AI sends back (its response). |
| **Version control** | A system for tracking and managing changes to files over time, so that any version can be retrieved, compared, or restored. Git is the most widely used version control system. |
