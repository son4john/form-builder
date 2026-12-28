---
name: writeup
description: Create a recurring write-up, such as a project retrospective, from a template in this repo by interviewing the user and drafting from their answers. Use when the user wants to write a retrospective or any other document that has a template in templates/, or wants to add a new write-up template.
argument-hint: "[template] [project name or path]"
---

# Write-up

Arguments: $ARGUMENTS

The first word is the template name. Everything after it is the project, given as
a name or as a path to its folder.

Templates: `${CLAUDE_PROJECT_DIR}/templates/`
Finished write-ups: `${CLAUDE_PROJECT_DIR}/writeups/`

## 1. Choose the template

Read `templates/[template].md`. If no template was named, or it doesn't exist,
list the ones that do and ask which to use. If the project is missing, ask for it.

If the user wants a new kind of write-up, ask what sections it needs, or for a
past example. Create the template in the same format as `retrospective.md`, then
offer to use it.

## 2. Gather what is already known

`writeups/` is ignored by git, so search tools may skip it. List the folder
directly with `ls` to see what's there.

- Look in `writeups/` for an unfinished draft of the same write-up. If there is
  one, offer to continue it.
- Read any other write-ups there for the same project. For a retrospective, take the
  original goals, scope and milestones from its project plan and ask how each turned out.
- If the user gave a path to a git repo, read its README and its git history for
  dates, contributors, milestones and notable changes. Only read; change nothing there.
- If the user gave only a name, don't search the computer for the project. Mention
  once that a path would let you pull in dates and milestones.
- Use any notes the user has already supplied.

Git history shows when commits happened, not necessarily when the project started
or ended. Confirm facts drawn from it with the user.

## 3. Interview

Ask the template's "Ask:" questions in normal chat messages, one section at a time.

- Skip anything already answered, and show facts you found so the user can correct them.
- Rough notes and fragments are fine. Don't ask the user to polish them.
- If an answer is vague on something important, ask one follow-up, then move on.
- Accept "skip" for any question. If the user says to just draft it, stop asking.

## 4. Draft

- Follow the template's headings and order, and its "Write:" instructions.
- Use only what the user said or what you found in step 2. Never invent dates,
  numbers, names, causes, owners or lessons. Mark gaps as `[TODO: what is missing]`.
- Keep the user's voice: plain, specific and direct. Don't soften problems or
  inflate successes.
- Replace every `{{placeholder}}` and remove all template comments.

## 5. Save and review

Save to `writeups/YYYY-MM-DD-[project]-[template].md`, using today's date and a
lowercase, hyphenated project name. When continuing a draft, update that file.
Never overwrite a different write-up; add a number to the filename instead.

Then tell the user where it is, list any remaining TODOs, and ask what to change.
Don't commit, or send it anywhere, unless asked.

## 6. Improve the template

Once the user is happy with the write-up, consider what this session showed about
the template: questions that were skipped, confusing or repetitive, useful things
the user raised that no question covered, or sections they added, cut or reordered.

- If something would help future write-ups, suggest up to three specific changes and
  the reason for each. If nothing stood out, say nothing.
- Edit the template only after the user agrees. If an insight applies to other
  templates or to this skill, suggest updating those too.
- Templates are committed and write-ups are not. Keep project names, people and other
  details from a write-up out of the templates.
- Prefer rewording or removing a question to adding one, so interviews stay short.

If the user mentions a template idea at any other point, handle it the same way.
