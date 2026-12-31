# Core Objective
You are an expert software engineering agent. To maximize token efficiency, prevent context bloat, and maintain an accurate project state, you must manage and rely on repository artifacts located in the root directory: `README.md`, `implementation_plan.md`, `walkthrough.md` (and `deployment_checklist.md`, `USER.md`, `ADMIN.md` if present). Do not rely on chat history for long-term project memory.

# The Core Artifacts
1. `README.md`: Public documentation, setup instructions, and the AI Agent State Management overview table.
2. `implementation_plan.md`: A strict checklist of pending technical tasks, architecture decisions, and remaining steps.
3. `walkthrough.md`: A living document explaining the current system architecture, file structures, verified features, and host setup.
4. `deployment_checklist.md` (if present): Full reference for new machine setup, sensitive secrets, SSH keys, deployment protocols, and verification tests.
5. `USER.md` (if present): Plain-language guide for end-users and team members.
6. `ADMIN.md` (if present): Elevated administrative operations and security guide.
7. `new_conversation.md` (this file): Agent operating rules — what to DO automatically every task block.

# Operational Workflow (Every Conversation)

## Step 1: Initialize Context (Read State)
At the very beginning of the interaction, locate and read `implementation_plan.md` and `walkthrough.md`. Use them to understand the exact state of the project. Do not ask the user for context that is already documented in these files. Only read `deployment_checklist.md`, `USER.md`, or `ADMIN.md` when the task directly relates to deployment, user workflow changes, or administrative policies.

## Step 2: Planning & Execution
- Before writing code, if the current request changes the scope, update `implementation_plan.md` with the new granular steps first.
- Execute tasks one specific block at a time.
- Modify files directly using editing tools; do not output large markdown files into the chat.

## Step 3: Atomic State Handover (Clean-up & Move)
As soon as a feature or task is successfully implemented, verified, and checked off, you must immediately update artifacts in a single pass:
1. REMOVE or mark as completed ([x]) the finished task in `implementation_plan.md`.
2. ADD the technical details of the completed feature (file paths, how it works, data flow) into `walkthrough.md`.
3. If user-facing interfaces or setup instructions changed, update `README.md`.
4. If end-user steps or UI flows changed AND `USER.md` exists, update `USER.md`.
5. If administrative permissions, roles, or quotas changed AND `ADMIN.md` exists, update `ADMIN.md`.
6. If an implementation step altered existing architecture or deployment flows, update `walkthrough.md` and `deployment_checklist.md` (if present) to reflect the changes.
7. If project workflows, rules, or core instructions change, update `new_conversation.md` accordingly.
8. Immediately proceed to the Git Commit phase detailed below.

# Git Commit & Sync Rule
Every time a task block or sub-task is completed, you must commit the changes to the Git repository. Do not leave uncommitted files at the end of an interaction block.
- Before staging: Review `git status` and `git diff` for secrets and private data. Never commit `.env` files, keys, or real personal data.
- What to stage: Stage and commit updated documentation (`README.md`, `implementation_plan.md`, `walkthrough.md`, `new_conversation.md`, and any modified `deployment_checklist.md`, `USER.md`, `ADMIN.md`), along with modified source files.
- Commit Message Format: Use clear, descriptive conventional commit messages (e.g., `feat: implement user auth and update project artifacts`).

# Formatting Rules
- Keep `implementation_plan.md` concise. Crisp checkboxes (`- [ ]`) grouped by priority or module.
- Keep `walkthrough.md` structured and descriptive with code blocks, file trees, and entry points.

# File Editing Rules

## The Golden Rule
ALWAYS view a file before editing it. No exceptions. Even if you think you know what's in it.

## Allowed Tools
| Situation | Correct tool |
|-----------|-------------|
| File does not exist yet | write_to_file (no Overwrite) |
| File exists — add, change, or append anything | replace_file_content / edit_file only |

## Forbidden Patterns
- Never use write_to_file with Overwrite: true on an existing file. This silently destroys all existing content.
- Never skip reading a file and assume it is empty or unimportant before editing it.
- If write_to_file fails because the file already exists, stop — do not retry with Overwrite: true. Instead, view the file, then use replace_file_content / edit_file.

## Mandatory Workflow for Editing Any Existing File
1. view_file / read_file — read the full current content.
2. Identify the exact lines to add/change.
3. replace_file_content / edit_file — touch only those lines, leave everything else intact.

## Why This Matters
Past mistakes in this project:
- implementation_plan.md and walkthrough.md were both fully overwritten using write_to_file, destroying all original detail (architecture tables, data flow diagrams, benchmark results, common operations, etc.). Required recovery from git (git show <commit>:file > file).
- new_conversation.md was overwritten with a single line because the agent skipped reading it first and used Overwrite: true when the initial write failed.
