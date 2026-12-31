---
name: 0-update-all-mds
description: Synchronizes implementation_plan.md, walkthrough.md, README.md, new_conversation.md, deployment_checklist.md, USER.md, and ADMIN.md (if present) with completed work, lessons learned, and next plans, bootstrapping any missing core artifacts if absent, then commits to Git. Trigger when user asks to update all mds, sync artifacts, or runs /0-update-all-mds.
---

# Update All Markdown Artifacts and Commit

## Purpose
Performs an atomic state handover at the conclusion of a work block. Ensures all core living memory documents exist, updates them with what was done, what was learned, and what is planned next, and executes a clean conventional Git commit.

## Strict File Editing Rules
- **View every file before editing.**
- **Never overwrite files wholesale.** Use targeted edits (`edit_file` / `replace_file_content`) to preserve all existing architectural notes, benchmark tables, and history.
- **Conditional Artifacts Policy (`USER.md`, `ADMIN.md`, `deployment_checklist.md`)**:
  - If they already exist in the root directory, inspect and update them if relevant.
  - If they do **NOT** exist, do **NOT** auto-create them during regular updates (they are created intentionally during `/0-create-token-saving-mds` or `/0-make-subrepo`).

## Procedure

### Step 1: Missing Artifact Auto-Bootstrap (Fallback Check)
Before updating, verify that the core living memory files exist in the project root:
1. **`README.md`**:
   - If missing: Create it with the project title, overview, quickstart, and the standard **AI Agent State Management Table**:
     ```markdown
     ## 🧠 AI Agent State Management

     This repository uses an AI-first living memory workflow. Every agent session bootstraps from these documents — no context is stored in chat history.

     | File | Role |
     |---|---|
     | [`new_conversation.md`](./new_conversation.md) | Agent *operating rules* — what to DO automatically every task block |
     | [`walkthrough.md`](./walkthrough.md) | Architecture memory — how the system works, active files, completed features |
     | [`implementation_plan.md`](./implementation_plan.md) | What's next / what's done — strict checklist of pending and completed tasks |
     | [`deployment_checklist.md`](./deployment_checklist.md) | *(If present)* Full reference — new machine setup, secrets, and deployment protocol |
     | [`USER.md`](./USER.md) | *(If present)* User-friendly non-technical guide for end-users / team members |
     | [`ADMIN.md`](./ADMIN.md) | *(If present)* Elevated operations guide for administrators & managers |

     > **For AI Agents:** Read these documents at the start of every session. Do not ask the user for context already documented there.
     ```
   - If present: Inspect content. If the **AI Agent State Management Table** is missing, insert the snippet above cleanly below the introduction header.
2. **`new_conversation.md`**:
   - If missing: Create it from the standard operating rules template.
3. **`implementation_plan.md`**:
   - If missing: Create it with current and pending task checklists.
4. **`walkthrough.md`**:
   - If missing: Create it with the system architecture and completed feature descriptions.
5. **`deployment_checklist.md`**:
   - If missing AND the current task or repository involves hosting/deployment (servers, Docker, PM2, Cloudflare, `.env`), propose or create it.

*(If multiple core artifacts were missing, this auto-bootstraps the project into the living memory workflow as per `0-create-token-saving-mds` without requiring a separate command).*

### Step 2: Inspect Git History and Working Changes
- **Check Recent Commits First:**
  Run `git log -n 5 --oneline` to see what was recently committed (by you, another conversation, or another contributor).
  - If recent commits modified `implementation_plan.md` or `walkthrough.md`, **respect and preserve their changes**. Do not blindly revert or overwrite milestones completed by earlier sessions.
- **Inspect Uncommitted Changes:**
  Run `git status` and `git diff` to review all modified, created, or deleted files in the current work session.
- **Clean Sync (If working in a Git repo with upstream):**
  Check `git status` to see if the branch is behind `origin`. If behind, safely pull or reconcile before editing to prevent merge conflicts.

### Step 3: Update `implementation_plan.md`
- Mark finished items as completed (`- [x]`) or remove them if designated as a pure pending list.
- Add new subtasks or future considerations that emerged during implementation.

### Step 4: Update `walkthrough.md`
- Add new features to the verified features section with descriptions, paths, and usage examples.
- Update directory structure and architecture diagrams if files were added or modified.
- Append new discoveries, troubleshooting steps, and lessons learned under "Things Learned".

### Step 5: Update `deployment_checklist.md` (If Present)
- If `deployment_checklist.md` exists:
  - Update any modified deployment steps, new destination paths, altered environment variables, or new verification curl/log commands.

### Step 6: Update `USER.md` and `ADMIN.md` (If Present)
- **`USER.md`**:
  - If `USER.md` exists: Update it if end-user workflows, self-serve options, non-technical steps, or UI buttons/screens were added or changed.
  - If `USER.md` does NOT exist: Do not create it.
- **`ADMIN.md`**:
  - If `ADMIN.md` exists: Update it if administrator roles, permissions, quota rules, audit actions, or management controls changed.
  - If `ADMIN.md` does NOT exist: Do not create it.

### Step 7: Update `README.md`
- If user-facing interfaces, installation steps, API contracts, or core dependencies changed, update `README.md`.
- Ensure the **AI Agent State Management Table** remains present and accurately links to all existing root markdown files.

### Step 8: Update `new_conversation.md` (If Needed)
- If any operational rule, agent workflow, tool guideline, or project-specific constraint was modified or learned, update `new_conversation.md`.

### Step 9: Git Stage and Commit
1. Check `git status` to ensure all relevant files (code, tests, artifacts) are identified.
2. Before staging, check for secrets and private data:
   - If `.gitignore` is missing, create one that covers `.env`, key files, databases, logs, and folders of real data.
   - Review `git status` and `git diff` for keys, passwords, personal details, and private data. If you find any, stop and tell the user before committing.
   - If a secret was committed earlier, tell the user to replace it. Deleting the file is not enough.
3. Stage the modified files and documentation:
   ```bash
   git add README.md implementation_plan.md walkthrough.md new_conversation.md <modified_source_files>
   # One at a time: a single "git add" stages nothing if any named file is missing
   for f in .gitignore deployment_checklist.md USER.md ADMIN.md; do
     if [ -f "$f" ]; then git add "$f"; fi
   done
   ```
4. Commit using a conventional commit message:
   ```bash
   git commit -m "<type>: <concise description of work completed and artifact sync>"
   ```
5. Confirm commit status to the user.
