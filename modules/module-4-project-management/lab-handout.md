# Lab 4.2: Create Issues, link a branch, and open a Pull Request

**Workshop:** Capacity Building in Using AI Agents and Workflows in the University  
**Module:** Module 4 — Project management · **Time:** Day 2, 2:50–3:10 (20 minutes) · **You need:** your laptop, your Lab 1.2 repository on github.com, and your partner

Office work often needs a second pair of eyes. GitHub has tools for this, and each one has an office counterpart:

| GitHub tool | Office counterpart |
|---|---|
| **Issue** | A to-do card with the discussion attached |
| **Branch** | A safe copy of the folder where you try your change |
| **Pull Request (PR)** | "Please review my changes before they go live" |
| **Merge** | Putting the approved change into the official folder |

This lab uses only github.com in your browser. You do not need Antigravity until the mini-capstone.

## Objective

By the end of this lab you will have created **3 Issues** with a label and an assignee, made a **branch from an Issue**, opened a **Pull Request linked to that Issue**, **reviewed your partner's Pull Request**, and merged it so the Issue closes by itself.

## Before you start

- [ ] You finished Lab 1.2: you have your own **private** repository on github.com.
- [ ] You know your partner for today. In this lab you are **Partner A** in your own repository and **Partner B** in your partner's repository, one after the other. Your coach tells you who starts.
- [ ] Your partner is already a **collaborator** on your repository. A repository is private, so only people you invite can open it. Your coach gives you time for this at the start of Module 4 (2:00), or you can do it earlier: open your repository, click **Settings** → **Collaborators** → **Add people**, type your partner's GitHub username, and click **Add**. GitHub sends your partner an invitation.

> [!NOTE]
> **GitHub may show a Confirm access screen** when you open **Collaborators** or click **Add people**. It is a safety check, like showing your ID before changing who may enter the office. Approve it with the method on the screen (a passkey, your password, or a code). If you sign in to GitHub with **Google**, you may not have a GitHub password; the screen can then ask for another method and the steps may not work smoothly. Raise the 🟡 **yellow card**, and the coach will add your partner for you.

> [!CAUTION]
> **Use sample information only.** Never type student names, ID numbers, grades, home addresses, or other personal data into an Issue, a branch, or a Pull Request. This is a requirement under the Data Privacy Act of 2012 (RA 10173).

## Part A: Accept the invitation (2 minutes)

An invitation is like a key to a shared folder: you have no access until you accept.

1. Open the email from GitHub with the subject **invited you to collaborate**, then click **View invitation**. You can also paste `https://github.com/OWNER/REPOSITORY/invitations` into your browser, replacing `OWNER/REPOSITORY` with your partner's username and repository name.
2. Click **Accept invitation**. You can now open your partner's private repository.

## Part B: Create three Issues (4 minutes)

An **Issue** is a to-do card for one piece of work. In **your own repository**:

1. Click the **Issues** tab, then **New issue**.
2. Type a clear **title** and a short **description**. Create the first Issue with the title `Add office hours to the README` and the description `Add one line to README.md that says when the office is open (sample: Monday to Friday, 8:00 AM to 5:00 PM).`
3. On the right side, click **Labels** and tick **documentation**. Click **assign yourself** under **Assignees**. Click **Create**.
4. Create two more Issues the same way. Use these titles, or write your own:
   - `Add a contact line to the README`
   - `Create a sample event announcement template`

Check the **Issues** tab: you see 3 open Issues, each with a label and your name as the assignee.

![An Issue page showing the documentation label, the assignee, and the branch under Development](../../assets/images/lab-4-2/01-issue-label-assignee-branch.png)

## Part C: Make a branch and change a file (5 minutes)

A **branch** is a safe copy of your repository where you try a change. The official copy, called **master**, stays untouched until you decide to merge.

1. Open the Issue **Add office hours to the README**.
2. On the right side, under **Development**, click **Create a branch**. Keep the suggested name, the source **master**, and the other choices as they are, then click **Create branch**. A small message says **Branch created**.
3. Click the **Code** tab, open the branch menu (it says **master**) and choose your new branch. Open the file `README.md` and click the pencil icon (**Edit this file**). Check that the branch name beside the file path is your new branch and not **master**.
4. Add one line at the end of the file: `Office hours: Monday to Friday, 8:00 AM to 5:00 PM.`
5. Click **Commit changes…**, keep the suggested message or write `Add office hours to the README`, choose **Commit directly to the … branch**, and click **Commit changes**.

> [!TIP]
> In the **Commit changes** window, leave **Commit Email** as it is. The list shows every email address on your account, and the default is the right one.

## Part D: Open a Pull Request (3 minutes)

A **Pull Request** says: "I changed this on my branch. Please review it before it goes into master."

1. Open the **Pull requests** tab. GitHub shows a yellow bar for your branch. Click **Compare & pull request**. If you do not see the bar, click **New pull request**, choose your branch next to **compare**, and click **Create pull request**.
2. Keep the title. In the description, type `Closes #1` (use the number of your Issue). The words **Closes** and the Issue number link the Pull Request to the Issue.
3. On the right side, click **Reviewers** and choose your partner. Click **Create pull request**.

GitHub now shows the Issue under **Development** on the Pull Request page.

## Part E: Review your partner's Pull Request and merge (6 minutes)

Now you are **Partner B**. In **your partner's repository**, open the **Pull requests** tab and click your partner's Pull Request. Your partner does the same in yours.

1. Click **Files changed**. Green lines are added; red lines are removed. Read the change. Is the sentence correct? Does it contain any personal data?
2. Click **Review changes**, choose **Approve**, add one useful comment (for example, "The hours match our schedule"), and click **Submit review**. GitHub does not let you approve your own Pull Request, so your partner must do it.
3. Go back to the **Conversation** tab, click **Merge pull request**, then **Confirm merge**.
4. Open the **Issues** tab. The Issue closed by itself. The words `Closes #…` did that.

![A merged Pull Request with the approval, the merge, and the linked Issue marked Closed](../../assets/images/lab-4-2/02-merged-pull-request.png)

## Checkpoint ✅

Show your partner or the coach when every box is ticked:

- [ ] Your repository has **3 Issues**, each with a label and an assignee
- [ ] You made a **branch from an Issue** and committed a change on it
- [ ] Your **Pull Request** says `Closes #…` and has your partner as reviewer
- [ ] You **approved and merged** your partner's Pull Request with a short comment
- [ ] The Issue **closed automatically** after the merge

## If you get stuck

- **Help cards:** put the 🟢 **green card** on your laptop when you finish a part, the 🟡 **yellow card** when you have a question, and the 🔴 **red card** when you are stuck.
- **Partner first:** ask your partner, then the floating coach: Graeme Xyber N. Pastoril walks the room and goes to red cards first.
- **Catch-up shortcut:** if you are behind at 2:55, skip the third Issue and go straight to Part C.

| What you see | What to do |
|---|---|
| You cannot find the invitation email | Open `https://github.com/OWNER/REPOSITORY/invitations` while signed in, or ask the coach to send it again. Invitations are sent to the email on your GitHub account, so check that inbox and your Spam folder. |
| **Confirm access** asks for a password, passkey or code you do not have | Raise the 🟡 **yellow card**. The coach adds your partner for you. |
| There is no **Create a branch** link under **Development** | Check that you opened the Issue itself, not the list. If it is still missing, create the branch from the branch menu on the **Code** tab: type the new name and choose **Create branch**. |
| The editor shows **master** instead of your branch | Do not commit. Click the branch menu on the **Code** tab, choose your branch, open `README.md` again and edit it there. |
| **Compare & pull request** does not appear | Click **New pull request**, choose your branch next to **compare**, and click **Create pull request**. |
| **Approve** is greyed out | You are reviewing your own Pull Request. Ask your partner to approve it. |
| The Issue did not close after the merge | Check that the description says `Closes #` followed by the Issue number. If it does not, close the Issue yourself and raise the 🟡 **yellow card**. |
