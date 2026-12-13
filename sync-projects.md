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

## Sync commands

| Vit says | What to do |
|---|---|
| “Sync” / «Синхронизируй» | Send completed changes with one [project version](#project-versions). Report the version, machine and changes. |
| “Check GitHub” / «Проверь GitHub» | Compare the local and GitHub versions and commits without changing local files or refs. Report what is newer. |
| “Update from GitHub” / «Обнови проект с GitHub» | Bring in the newer version if the working tree is clean and the update is a fast-forward. Report both versions, the source machine and what changed. |

## Project versions

Use these rules for every private project, on every computer. Each project has its own sequence. Apply them to
the project being synced. Leave other repositories alone. Keep existing product, asset and release versions intact.

### Compare before syncing

Check the working tree, the current branch and the URL of `origin`. Use the project's actual shared branch
and upstream throughout. For a read-only check, use `git status`, `git rev-parse HEAD` and authenticated GitHub
API reads of the branch, `VERSION`, README and commit comparison. For a requested sync or update, run
`git fetch origin --tags`, compare the local and upstream versions and run
`git rev-list --left-right --count 'HEAD...@{upstream}'`.

- The first count is local-only commits, the second is remote-only commits. Check uncommitted work separately.
  Git history determines which way changes can travel. A larger number or a later date alone cannot decide this.
- If only GitHub is ahead and Vit requested an update, run `git pull --ff-only` on a clean branch. Verify the
  resulting commit, version and tag, where present. If local changes are pending or the request is only to
  send changes while GitHub is ahead, report the situation before proceeding.
- If both sides have commits, tags conflict or version records disagree, stop and show the differences.
  Let Vit choose how to reconcile them. Never force a push, move a published tag or discard local changes.

### Record one version per outgoing sync

1. Include completed local commits as well as ready changes. With nothing new to send, keep the current version.
   Cloning, checking, pulling and ordinary local commits never increment it.
2. Use exactly two digits separated by a dot (`X.Y`). Start a new project at `1.0`. For an unversioned project,
   start at `1.0` on its next requested sync with changes. Advance one step per outgoing sync, for example
   `1.0` → `1.1` → `1.2`. After `1.9` comes `2.0`. At `9.9`, ask Vit how to continue before issuing another version.
   For older three-part sync versions, keep published tags and history. On the next sync with changes, take
   the first two digits and advance one step, so an initial three-part version starting with `1.0` becomes `1.1`.
   This format supersedes older three-part sync examples in project notes. If either of the first two parts
   has multiple digits, or a file or tag would conflict, ask Vit before writing.
3. **Before pushing**, write the number alone in the root `VERSION` file. Show the same version, date and
   machine near the top of `README.md`. Prepend a row to the README history with a link to the version tag,
   date (`YYYY-MM-DD`), source machine and a short summary. Preserve older rows. Use a recognizable label
   such as Windows PC, personal Mac or work Mac. Ask if uncertain. Omit hostnames and credentials.
4. Review the staged files for secrets and generated output. Commit with the version and a short English
   description. Create an annotated tag `vX.Y` on that commit. Push the branch and that tag together with
   `git push --atomic origin HEAD:refs/heads/<branch> refs/tags/vX.Y`, substituting the branch and version.
   If the push fails, check the remote first. Retry the same prepared commit and tag when safe.
5. Verify that the remote branch and the commit referenced by the tag match the local commit. Check the
   version displayed on GitHub before reporting success.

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

From the new project folder, choose the shared branch and follow [Project versions](#project-versions).
The example uses `main` and the initial version.

```sh
git init -b main
# Ignore secrets, builds, caches, engines and large generated files. Set * text=auto in .gitattributes.
# Add VERSION, the README history and a link to this guide in AGENTS.md.
# Include the private repository URL in the project's instructions.
git add -A
git diff --cached --stat
# Review the staged content before committing.
git commit -m "Start project v1.0"
git tag -a v1.0 -m "Initial project version 1.0"
gh repo create "VitBd-Projects/<repo>" --private --source . --remote origin
# Confirm the destination and private visibility before pushing.
git push --atomic -u origin main refs/tags/v1.0
```

Verify the remote branch, version and tag as above.

## Keep this page clean

It is public. No project names or contents, no paths that reveal private work, no emails, tokens or keys.
