# dotagents

Ready-made workflows and skills for coding agents. [Agents](https://github.com/alexec/Agents)
installs them in `~/.agents` the first time it starts, and you can also use them without
Agents.

The layout is the same as `~/.agents`:

- `workflows/<id>.md` is a workflow: front matter that says when it starts (an event or a
  schedule) and how its agent runs, and a prompt that says which skill to follow.
- `skills/<id>/SKILL.md` is a skill: the steps an agent follows. A workflow's skill has the
  workflow's id.

## Workflows

| Workflow | What it does |
|---|---|
| `address-review-comments` | Answers or fixes each open review comment on a pull request or merge request, on its own branch, and pushes. |
| `answer-a-sign-up-code` | Reads a sign-up or sign-in code from a mail from an allowed sender, and gives it to the session that waits for it. |
| [Disk is low](workflows/disk-is-low.md) | Tells leads what to do when disk space is low or critical. |
| `file-a-bug-from-sentry` | Files a bug for a new or regressed Sentry issue, or comments on the issue that tracks it, with no secrets in it. |
| `fix-failed-checks` | Finds why a pull request's checks failed, fixes it on its branch and pushes, or runs the failed jobs again. |
| [Low tokens](workflows/low-tokens.md) | Warns sessions that use a runtime account with a low allowance. |
| [Main is broken](workflows/main-is-broken.md) | Tells leads to stop pushes while CI on `main` fails. |
| [Pause](workflows/pause.md) | Holds new agent starts while leads land open pull requests. |
| `work-a-jira-issue` | Does the work that a Jira issue asks for, and opens a pull request for it. |
| `work-a-linear-issue` | Does the work that a Linear issue asks for, and opens a pull request for it. |
| `work-an-issue` | Does the work that a GitHub or GitLab issue asks for, and opens a pull request or merge request for it. |

### Workflows that send messages to sessions

These templates start off. Turn on **Labelled workflows** in **Settings ▸
This app ▸ Early Features**, then review and approve each workflow before use.
Use **Turn On** for event and schedule triggers. Edit your copy to change the
recipient labels or triggers. Each broadcast applies to its folder.

- **Pause.** Select **Run Now** to start and **End Now** to release queued
  starts early. Starts by a person can continue. The default hold is 11 hours.
  To start at 22:00 each day and end at 09:00 the next day, keep `for: 11h` and
  replace `on: manual` with this schedule. Approve the edit and turn it on.

  ```yaml
  on:
    - schedule:
        at: ":00"
        between: "22:00-22:00"
  ```

- **Disk is low.** A low-space event starts a warning for its volume. A
  critical event for the same volume updates the warning. A
  `machine.disk_ok` event for the same volume ends it.
- **Low tokens.** `cost.allowance_low` warns sessions that use the runtime
  and account in the event. The hold queues agent starts in the folder.
  High-priority sessions can start when the folder and machine have room.
  `cost.allowance_ok` for the same runtime and account ends the broadcast.
  `cost.allowance_out` and `cost.allowance_back` leave it active. The hold
  ends after 24 hours if the recovery event does not arrive.
- **Main is broken.** Use this in a folder with a GitHub repository and a
  `ci.yml` workflow on `main`. A failed or timed-out run starts the warning.
  A successful run of the same workflow on `main` ends it. Keep the
  `fix-main` label on the session that repairs `main`.

Disk and CI warnings have the app's default 24-hour limit. Check disk space
or the CI result before you resume work after a warning ends.

## Skills with no workflow

| Skill | What it does |
|---|---|
| `map-a-docs-server` | Writes the map of a docs MCP server's search and read tools (Confluence, Notion, Google Drive, a wiki), so its first search can prove it. |
| `start-a-new-app` | Takes a new app from the first question to its first approved deploy: the repository from a starter, the deploy gates, and the accounts. |

## Machine scripts

`scripts/root.sh` and `scripts/setup.sh` are examples of the two machine scripts of
[Agents](https://github.com/alexec/Agents): New root.sh and New setup.sh in Settings ▸ Machines
▸ Machine scripts write them into `~/.agents/machine-setup/`, where they are yours to edit.
Nothing runs until you approve them.

| Script | Runs as | What the example does |
|---|---|---|
| `root.sh` | root, once, on a new machine's first boot | Installs the GitHub CLI `gh` with apt, from GitHub's own package source. It does nothing when `gh` is there, and only says so on a machine with no apt. |
| `setup.sh` | your user, after the machine joins | Signs `gh` in with the secret `GH_TOKEN`, which it declares (`# secrets: GH_TOKEN`) and reads with `agents-secret`, on stdin, so the token is in no command line or log. Then `gh auth setup-git`. |

## Use them without Agents

Copy what you want into your own `~/.agents`, or into a project's `.agents`:

```sh
git clone https://github.com/agentloops-dev/dotagents
cp -R dotagents/skills/work-an-issue ~/.agents/skills/
cp dotagents/workflows/work-an-issue.md ~/.agents/workflows/
```

Any agent that reads skills can follow one. The skills name the tools of Agents
(`wait_for_event`, `make_app_repository`): with another runtime, use the tools it has.

## Versions

Each release of Agents pins one tag of this repository, and that tag's commit. A push here
changes nothing that a release installs. A newer version replaces a copy only when you did
not edit it, and it asks for your approval again. Tags are never moved.
