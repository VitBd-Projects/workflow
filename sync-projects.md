# Sync projects between machines

This public page describes a workflow, not a project. The projects themselves live in private repositories of the
GitHub organization **VitBd-Projects** and are never described here.

**If you are Claude Code on a machine where this has not been set up yet:** read this page to the end, then follow
"Set up a new machine" and "Open a project". The person you work with is a designer, not a programmer: run every
command yourself, and ask him only to authorize the GitHub sign-in in his browser.

## The idea

One project is worked on from several computers: a Windows PC, a personal Mac and a work Mac, never two at the same
time. The work is done by Claude Code inside a local folder, which stays fast because nothing syncs while files are
being written. GitHub is the meeting point between the machines, and **syncing happens only when Vit asks**, usually
once at the end of work on one machine and once at the start on the next. Many sessions need no sync at all, when
the next session will be on the same machine.

There are no automatic sync hooks: do not add any. Cloud folders (iCloud, Google Drive) are not used for projects:
they are slow with many small files and can damage a git repository.

## The two commands

| Vit says | You do |
|---|---|
| "sync" / «синхронизируй» (end of work) | Commit everything that is done (one clear English message), then `git push`. Report what went up. |
| "check GitHub" / «проверь GitHub» (start of work) | `git fetch`; if GitHub is ahead, `git pull --ff-only`, then tell Vit what came in. If nothing is new, say so in one line. |

If the histories diverged (work was done on two machines without a sync in between): do not force anything. Compare
what each side changed and the dates, show Vit the differences in plain words, and merge the way he decides
(`git pull --rebase` and resolve, or keep one side). Then push.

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
2. **Start a new Claude Code session inside that folder**, so it reads the project's instructions.
3. Read the project's `AGENTS.md` / `CLAUDE.md` before working.

## Rules

- Commit after each finished piece of work as usual; pushing waits for "sync".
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

Then note in the project's `AGENTS.md` which repository it is and link this guide.

## Keep this page clean

It is public. No project names or contents, no paths that reveal private work, no emails, tokens or keys.
