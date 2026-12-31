---
name: 0-new-project
description: "Starts a new project from an idea: agrees the goal, tests the riskiest part, plans stages, then sets up a private repo. Use for a new project or /0-new-project, not for an existing codebase."
---

# Start a New Project

## Purpose
Take a project from an idea to a safe repository with a tested plan. This skill covers what happens before there is a codebase. The other `0-` skills take over afterwards:

- `0-create-token-saving-mds` creates the project documents (Step 6).
- `0-start-new-conversation`, `0-update-all-mds` and `0-resume-session` run the daily work.

If the folder already has working code, stop and suggest `0-create-token-saving-mds` instead.

## Rules
- **Look before asking.** Read the notes, plans, samples and code that already exist. Ask only what they do not answer, at most three questions at a time, each with a recommended answer.
- **Join at the right step.** If earlier steps are already done, say which ones and start at the first unfinished step. Do not redo them.
- **Wait for a yes** before creating a remote repository, changing a server, spending money, or sending private data to an outside service. Name the exact action when asking.
- **Private by default.** Create a public repository only when the user asks for public in words.
- **Never overwrite an existing file.** Read it, then edit only the lines that change.

## Step 1: Agree the brief
Write down, in plain language:

1. **Goal:** the problem, and who has it.
2. **Done when:** one result the user can check for themselves.
3. **Not included:** what this version leaves out.
4. **Limits:** budget, services that must or must not be used, devices, deadline.
5. **Data:** what goes in, where it lives now, and how private it is.

Show the brief and correct it with the user before going on.

## Step 2: Check each piece
List every outside piece the idea depends on, such as an API, a bot, a free server or an LLM. For each one, check its current official documentation, not memory, and record:

| Piece | Does it work for this? | Limit or cost | Source | If it fails |
|---|---|---|---|---|

Free plans and limits change often, so date the table. Look on the user's machine or server for anything already running that the project could disturb.

## Step 3: Prove the riskiest part
Name the one assumption that would sink the project if it were wrong. Test it with the smallest throwaway script and real samples, before building anything around it.

- Set the pass mark before running the test.
- Check results against something independent, such as a printed total.
- Test on samples that were not used to write the rules.
- Report failures and untested cases as plainly as passes.

If it fails, change the approach or stop. Do not continue to Step 4 on a failed test.

## Step 4: Plan the stages
Break the work into three to six stages. Each must be useful by itself and end with a "Done when" that can be checked. Put the riskiest work first and optional extras, such as a dashboard, last.

Keep two short lists with the plan:
- **Decisions:** what was chosen, why, and the date.
- **Open questions:** what is needed, from whom, and which stage it blocks.

Get the user's yes on the plan.

## Step 5: Create the repository safely
1. Propose the name, location and **private** visibility, and wait for a yes.
2. Before the first commit, create `.gitignore`. Cover `.env` and other key files, databases, backups, logs, and the folders that hold real data or samples.
3. Create `.env.example` with the setting names and no values.
4. Keep names, account numbers, chat ids and server addresses out of the code. Read them from `.env` or an ignored settings file.
5. Use made-up data for test files that are committed.
6. Review `git status` and `git diff --cached` for secrets and personal data, then commit. If a secret was ever committed, tell the user to replace it. Deleting the file is not enough.
7. After pushing, confirm on the host that the repository is private.

Suggested layout, leaving out what the project does not need:

```text
project/
  README.md
  .gitignore
  .env.example
  src/
  tests/
  data/        (ignored)
```

Move proven test code from Step 3 into `src/` only after removing personal details from it.

## Step 6: Set up the project documents
If `0-create-token-saving-mds` is available, run it and give it the results so far instead of scanning from nothing:

| From this skill | Goes into |
|---|---|
| Brief | `README.md` |
| Stages, open questions | `implementation_plan.md` |
| Pieces table, test results, decisions | `walkthrough.md` |
| Server, setting names, backup and restore | `deployment_checklist.md` |

If it is not available, create `README.md`, `implementation_plan.md` and `walkthrough.md` directly with that content. Write only setting names in these files, never secret values. If a plan already exists elsewhere, link to it and say which copy is the current one.

## Step 7: Hand over
Finish with a short summary:

1. What was agreed and what the test showed.
2. Where the repository is, and that it is private.
3. What the user still needs to provide.
4. The first task of the next stage.

Ask whether to start that task. Do not start it as part of this skill.
