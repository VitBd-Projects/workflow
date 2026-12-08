# How our projects move between machines

This public page describes a workflow, not a project. The projects themselves live in private repositories of the
GitHub organization **VitBd-Projects** and are never described here.

**If you are Claude Code on a machine where this has not been set up yet:** read this page to the end, then follow
"Set up a new machine" and "Open a project". The person you work with is a designer, not a programmer: run every
command yourself, and ask him only to authorize the GitHub sign-in in his browser.

## The idea

One project is worked on from several computers: a Windows PC, a personal Mac and a work Mac. The work is done by
Claude Code inside a local folder, which stays fast because nothing syncs while files are being written. GitHub is
the meeting point between the machines:

- **Session start:** the local folder pulls what was done on the other machines.
- **During work:** everything stays local; finished pieces are committed as usual.
- **After every turn and at session end:** committed work is pushed to GitHub.

This is done by hooks in each project's `.claude/settings.json`, so nobody has to remember it. Cloud folders
(iCloud, Google Drive) are not used for projects: they are slow with many small files and can damage a git
repository.

## Where things are

- GitHub account: **VitBd**. Organization: **VitBd-Projects**, one **private** repository per project.
- Local folder: anywhere. Suggested: `~/Projects/_BD_Projects/<repo>` on a Mac; on the PC projects stay where they
  are. The path does not matter to git.
- Each project explains itself in its own `AGENTS.md` / `CLAUDE.md`, inside the repository. That file is the
  project's memory: Claude's own memory is per machine and does not travel, so anything a session must know goes
  into those files.

## Set up a new machine (once per machine)

1. **git.** On a Mac it comes with the Xcode command line tools (`xcode-select --install`; macOS offers it on the
   first `git` call). On Windows: Git for Windows.
2. **GitHub CLI (`gh`).** Install it without admin rights where the machine is managed (work Mac): download the
   official release archive from https://github.com/cli/cli/releases into a folder in the home directory (for
   example `~/DevKit/gh-<version>/`) and call it by its full path, or add it to the shell profile. Homebrew is fine
   on a personal Mac.
3. **Sign in:**
   ```
   gh auth login --hostname github.com --git-protocol https --web
   gh auth setup-git
   ```
   `gh` shows a one-time code and opens github.com/login/device. The person enters the code, signs in as **VitBd**
   and clicks **Authorize**. Never type his password yourself. The token is stored in the system keychain.
4. Check: `gh repo list VitBd-Projects` lists the projects.

## Open a project

1. `gh repo clone VitBd-Projects/<repo> ~/Projects/_BD_Projects/<repo>` (the folder is created by the clone).
2. **Start a new Claude Code session inside that folder.** Only a session opened in the project folder reads the
   project's instructions and runs its sync hooks.
3. Read the project's `AGENTS.md` / `CLAUDE.md` before working.

## Daily rules

- **Commit after each finished piece of work.** Only committed work travels; uncommitted files stay on that
  machine. Before the person switches to another computer, everything must be committed (the hooks then push it).
- **A `SYNC:` line at session start** means the pull failed (the machines diverged) or local commits are not on
  GitHub yet. Sort it out before any work:
  - not pushed yet: `git push`;
  - diverged: `git pull --rebase`, resolve conflicts, run the project, push. Explain the conflict to the person if
    the choice is not obvious.
- **Never force-push** and never rewrite history that is already on GitHub without asking.
- **Large files:** GitHub refuses files over 100 MB; keep repositories well under a few GB. Engine projects, models
  and video use Git LFS or stay out of git (`.gitignore`).
- Line endings: new projects get a `.gitattributes` with `* text=auto`, so Windows and Mac do not fight over them.

## Start a new project

From the new project folder:

```
git init
# write .gitignore (builds, caches, engines, large generated files) and .gitattributes (* text=auto)
git add -A && git commit -m "Start project"
gh repo create VitBd-Projects/<repo> --private --source . --remote origin --push
```

Then add the sync hooks below to `.claude/settings.json`, commit, push, and note in the project's `AGENTS.md`
which repository it is.

## The sync hooks

`.claude/settings.json` in the project (merge into an existing file, never replace it):

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "cd \"$CLAUDE_PROJECT_DIR\" && { git pull --ff-only --quiet 2>&1 || echo \"SYNC: git pull failed, resolve it before working\"; }; n=$(git rev-list --count '@{u}..HEAD' 2>/dev/null); [ -n \"$n\" ] && [ \"$n\" != 0 ] && echo \"SYNC: $n local commit(s) not on GitHub yet\"; true",
            "timeout": 60,
            "statusMessage": "Pulling changes from GitHub"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "cd \"$CLAUDE_PROJECT_DIR\" && git push --quiet 2>/dev/null; true",
            "timeout": 60,
            "async": true
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "cd \"$CLAUDE_PROJECT_DIR\" && git push --quiet 2>/dev/null; true",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

The commands are POSIX shell: they run in bash or zsh on a Mac and in Git Bash on Windows. A pull that succeeds is
silent; only problems print a `SYNC:` line, which reaches Claude at session start. Hooks load when a session
starts, so a newly added hook works from the next session.

## Keep this page clean

It is public. No project names or contents, no paths that reveal private work, no emails, tokens or keys.
