# form-builder
The project creates different forms needed for things i need fill out on regular basis


## Usage

Open Claude Code in this folder and run:

```
/writeup project-plan my-project
/writeup retrospective my-project
/writeup retrospective C:/path/to/my-project
```

Claude asks the template's questions, drafts the write-up from your answers, and
saves it in `writeups/`. Given a path, it also uses the project's git history.

Write-ups are ignored by git and stay on this computer. Only the templates and the
skill are committed. After each write-up, Claude suggests template improvements
based on what did and didn't work.

## Adding a template

Copy `templates/retrospective.md` to a new name and change the headings and
questions. The filename is the name you use with `/writeup`.
