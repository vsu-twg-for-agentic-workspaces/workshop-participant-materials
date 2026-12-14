# Focal-person setup guide: Your office's GitHub organization

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 4 — Mini-capstone · **For:** the office's focal person (for example the clerk or the office head) · **When:** one week before the workshop (T−7), invitations at T−5, and a check two days before (T−2) · **Time:** about 45 minutes · **You need:** a browser, your own GitHub account, the office email address, and the participants' GitHub usernames

In the workshop's mini-capstone, your office's participants work on **real office tasks** in the office's own space on GitHub. You set up that space once, before the workshop, and the office keeps it afterward.

- A **GitHub organization** is like the office itself on GitHub: a shared space that belongs to the office, not to one person, with its own members. A **free** organization is enough.
- Inside it, one **private records repository** is the office's filing cabinet: only members can open it. You create it from the facilitators' template, so its folders, forms and Issue form are ready.
- A **project board** called `Office tasks` shows every task as a card in **Todo**, **In Progress** or **Done**.

> [!IMPORTANT]
> **Timeline.** **T−14:** the office names you as focal person, and names the clerk(s). The office's memorandum asks every participant to send you their **GitHub username** by T−6, after they create their account (Pre-Workshop Kit, T−7). **T−7:** do Parts 1–6, and invite the clerk(s) and the facilitator (Part 7) so the clerks can start writing Issues. **T−5:** invite the participants (Part 7). **T−2:** do the readiness check in Part 8. **T−1:** a facilitator checks the clerk's Issues.

## Part 1: Create the free organization (10 minutes)

1. Sign in to github.com. Open [**New organization**](https://github.com/organizations/plan) (or click your profile picture → **Settings** → **Organizations** → **New organization**).
2. Choose the **Free** plan.
3. Fill in the form:
   - **Organization name:** the office's name in lowercase with hyphens, starting with `vsu-`, for example `vsu-dept-of-sample-office`. This becomes part of every link, so keep it short.
   - **Contact email:** the office's email address, for example `unitemail@vsu.edu.ph`, not a personal one.
   - **This organization belongs to:** choose the option the facilitators recommend for your office when they send you this guide.
4. Complete the verification puzzle if GitHub shows one, accept the terms, and click **Next**. Skip adding members for now (Part 7 does it) and click **Complete setup**.

GitHub Docs: [Creating a new organization from scratch](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/creating-a-new-organization-from-scratch)

## Part 2: Create the private records repository from the template (5 minutes)

1. Open the facilitators' template: [**Use this template → Create a new repository**](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template/generate).
2. Fill in:
   - **Owner:** choose your **new organization**, not your own account.
   - **Repository name:** `office-records`
   - **Description:** for example `Records of the [office name], VSU`
   - Choose **Private**.
   - Leave **Include all branches** unticked.
3. Click **Create repository**.
4. Check the default branch: on the **Code** tab, the branch button at the top left says **master**. If it says something else, open **Settings** → **General** → **Default branch** and choose `master`.
5. Make the repository the office's own: open `README.md`, click the pencil (**Edit**), replace every `[OFFICE NAME]` and the bracketed contact line, and click **Commit changes**. Do the same in `MEMORY.md` (office facts only: positions, not personal details).

GitHub Docs: [Creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)

## Part 3: Create the office labels (5 minutes)

A **label** is a colored tab on an Issue that sorts it by type. A new repository may start with GitHub's default labels instead of the office's, so create the office labels once.

1. In the repository, click **Issues** → **Labels** (or add `/labels` to the repository's address).
2. For each label below that is not in the list yet, click **New label**, type the name exactly, and click **Create label**. Any color is fine. (`documentation` is usually there already.)

| Label | Use for |
|---|---|
| `office-task` | Added by the Issue form to every office task (the form only adds it if the label exists) |
| `notice` | Notices of meeting |
| `documentation` | Documentation uploads and summaries, activity reports |
| `minutes` | Minutes of meetings |
| `personnel-records` | CVs and other personnel records |
| `report` | Accomplishment and other reports |
| `needs-revision` | The reviewer asked for changes |

## Part 4: Let members write (2 minutes)

Participants need **Write** access to make branches, push their work and merge. A new organization gives members **Read** access by default.

1. Open your organization (click your profile picture → **Your organizations** → the organization), then **Settings**.
2. In the left menu, click **Member privileges**.
3. Under **Base permissions**, choose **Write** and confirm.

GitHub Docs: [Setting base permissions for an organization](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization)

## Part 5: Let GitHub CLI and Antigravity reach the repository (5 minutes)

Participants ask Antigravity to copy (clone) the repository to their laptops with **GitHub CLI**, and push their work from **Antigravity**, which signs in through GitHub CLI. A new organization **restricts third-party application access by default**, which can block these tools from a private repository.

1. In the organization's **Settings**, find **Third-party access** in the left menu (it may be under **Third-party Access** → **OAuth application policy**).
2. Either **remove the restrictions**, or keep them and **approve each app** when a member requests it: the request appears on the same page, and you click **Review** → **Grant access**.
3. Test it in Part 8 with a member account.

GitHub Docs: [About OAuth app access restrictions](https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions)

## Part 6: Make the `Office tasks` board (10 minutes)

1. Open your organization and click **Projects** → **New project**. GitHub opens a new, untitled project as a table (**View 1**). Click **+ New view** → **Board**: a tab named **View 2** opens with the columns **Todo**, **In Progress** and **Done**. This tab is the board. Then click **⋯** (top right) → **Settings**, type `Office tasks` under **Project name**, and click **Save changes**.
2. **Link it to the repository:** open the `office-records` repository, click the **Projects** tab → **Link a project**, tick `Office tasks`, and click **Save**.
3. **Let members move cards:** on the board, click **⋯** (top right) → **Settings** → **Manage access**. Under **Base role**, choose **Write**.
4. **Check the built-in workflows:** click **⋯** → **Workflows**. **Item closed** and **Pull request merged** should be **On**; they move a card to **Done** when its Issue closes or its Pull Request is merged.
5. **Optional, saves the clerk a step:** in **Workflows**, open **Auto-add to project**, choose the `office-records` repository, set the filter to `is:issue label:office-task`, and click **Save and turn on workflow**. New Issues made with the form then land on the board by themselves. A free organization can have one auto-add workflow.

GitHub Docs: [Managing access to your projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-access-to-your-projects) · [Using the built-in automations](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations) · [Adding items automatically](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/adding-items-automatically)

## Part 7: Invite the people (clerks and facilitator at T−7, participants at T−5)

1. Open your organization and click **People** → **Invite member**.
2. Type a participant's **GitHub username**, choose them from the list, keep the role **Member**, and click **Send invitation**. Repeat for every participant and every clerk.
3. Invite **one facilitator** the same way, but choose the role **Owner**. The facilitator co-owner can then fix settings and re-send invitations on the workshop day. You may also make the clerk(s) owners, but it is not required.
4. Tell everyone to **accept the invitation now**: GitHub emails it, and it also shows at [github.com/settings/organizations](https://github.com/settings/organizations). **Invitations expire after 7 days**, so one sent at T−5 is still valid on Day 2, but not much longer.

> [!NOTE]
> A new free organization can send up to **50 invitations a day**. If the cohort is larger, finish the invitations the next day.

GitHub Docs: [Inviting users to join your organization](https://docs.github.com/en/organizations/managing-membership-in-your-organization/inviting-users-to-join-your-organization)

## Part 8: Readiness check (T−2)

- [ ] **People** → **Invitations** (or **Pending invitations**) is empty. Re-send any invitation that is still pending or has expired, and remind that person.
- [ ] A participant (or the facilitator, with a sample member account) **clones** the repository with GitHub CLI (`gh repo clone`) and **pushes** a test branch from Antigravity. If GitHub CLI or Antigravity is refused, approve the app in Part 5. Delete the test branch afterward.
- [ ] The clerk can open the **Office task** form under **Issues** → **New issue**, and the `office-task` label exists.
- [ ] The `Office tasks` board opens for members, and a test card moves to **Done** when its Issue closes.
- [ ] There is no Day 2 clinic, so each participant has accepted the invitation and signed in to GitHub CLI (`gh auth status`) by **T−1**. A coach helps anyone still stuck during the 12:20–1:00 lunch.
- [ ] The clerk's Issues are on track for the facilitator check at T−1 ([clerk guide](clerk-issue-guide.md)).

**If the organization or the invitations are not ready at T−2,** tell the facilitators. They will run the earlier pair version of the capstone instead, in each participant's own repository.

## After the workshop

The organization and its repository **belong to the office** and stay after the workshop.

- **Keep at least two owners from the office** (for example you and the office head), so the office never loses access if one person leaves.
- **Remove the facilitator co-owner** when the office no longer needs help: **People** → the facilitator's name → **⋯** → **Remove from organization** (or **Change role** → **Member** if you want them to stay as a member).
- **Remove members who leave the office** the same way. Their work stays in the repository's history.
- Keep following the data rule in the repository's `README.md` and `AGENTS.md`: office records and professional information only.
