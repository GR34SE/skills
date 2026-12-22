---
name: pr-description
description: Writes a GitHub pull request body a reviewer can judge in a minute. It gives the reason, the change, real before and after evidence, what was checked, and a risk table. Use whenever you write or update a pull request body, also when you open the pull request as part of other work.
metadata:
  credits:
    author: Kun Chen
    organisation: Infinitary
    url: https://github.com/infinitary-labs/infinitary-apps
    note: Adapted from the pull request story format of the Infinitary app. The risk table and the diagram section are new here.
---

# PR description

Write for a reviewer who knows the repository but has not seen your session. They decide from this text whether to merge, so every line is something you observed, or it is marked as not observed.

## Rules

- Never claim a check you did not run. A check that did not run, or failed, stays in the body and is marked.
- Before and after evidence is real: numbers you measured, output you saw, screenshots you took. Reconstruct nothing.
- Write nothing private: no secrets, tokens, personal data, local paths, machine names or quotes from private chats.
- Leave out commit hashes and the file list. GitHub shows them.
- Aim for 250 visible words at most. Commands and unfinished work go into `<details>`.
- An update rewrites the sections that changed. Never append a change history.

## Sections

Keep this order. Leave out a section that has nothing to say, heading included.

| Section | Content | Leave out when |
|---|---|---|
| Why | One or two sentences: the problem, and for whom. Then `Closes #123` if there is an issue. | Never |
| What changed | 1 to 5 bullets, one clause each, in terms of what a user or caller gains. | Never |
| How it works | Optional: one Mermaid diagram, see below. | Most pull requests |
| Before and after | One sentence each, with measured numbers. Then pictures or output. | Nothing observable changed, such as a refactor |
| Checked | Scenario table and checklist, commands folded. | Never |
| Risk | The risk table, always open. | Never |
| Not done | Known gaps and follow-ups, folded. | Nothing is left |

A small pull request, such as a typo, a dependency bump or a one-line fix, has Why, What changed, Checked without the scenario table, and Risk. Add Not done only when something is left.

## How it works

Add a diagram when the change adds or alters how three or more parts interact, the order of steps, or the states something moves through, and prose would need a paragraph to say it. Leave it out when the change stays inside one component, when the flow is a straight line, or when the diagram would repeat the bullets.

- Use `sequenceDiagram` for interaction, `flowchart` for control or data flow, `stateDiagram-v2` for states.
- Draw only what the change touches, not the whole system. At most 10 nodes, with short labels. Put a label that has brackets or punctuation in double quotes.
- No colours or styling. GitHub renders the diagram in light and dark mode.

Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as Queue
    participant W as Worker
    C->>A: POST /exports
    A->>Q: enqueue job
    A-->>C: 202 with job id
    Q->>W: deliver job
    W-->>C: webhook when done
```

## Before and after

- A visual change gets one `###` caption per view and a two-column table, as in the template. Both pictures show the same view, in the same state and size.
- Other changes show the evidence that fits: command output, a response body, a timing, a rendered docs page. Put short output in a fenced block under **Before** and **After**.
- A new view has no Before. Caption it `### New: <view>` and show only the After. Every image has alt text that says what it shows.

### Uploading pictures

`gh` uploads images only in versions that have the `--attach` flag. Check with `gh pr create --help`.

- With `--attach`: reference each file in the body by relative path, such as `![alt](./before.png)`, and pass `--attach ./before.png` for each one. `gh` uploads the file and rewrites the reference. Then read the body back with `gh pr view --json body --jq .body` and confirm that no local path is left.
- Without `--attach`, or when the upload fails: describe both states in words, and add the line `Screenshots were taken but could not be uploaded.` In your reply to the user, name the image files so that they can drag them into the pull request.
- Never commit evidence files to the branch, and never write an image URL that you did not get back from GitHub.

## Checked

- The scenario table lists what you drove in the running product, CLI or API. It has one row per scenario. Leave the table out when you ran only automated checks.
- Results come from a fixed set: `✅ Passed`, `❌ Failed`, `⏸ Not run`. The Evidence cell says what you saw, or why it did not run.
- The checklist has one line per check, as `check: result`, with counts. Tick `[x]` only for a check that ran and passed on the final version of the branch. A check that failed or did not run stays `[ ]` and gives the reason.
- The folded block lists the exact commands, one per line.

## Risk

The risk table is always open, never inside `<details>`, and has no summary sentence and no overall level. It always has the same six rows in the same order, so a reviewer finds each one in the same place in every pull request.

The levels are a fixed set: `🟢 Low`, `🟡 Medium`, `🔴 High`, and `⚪ Unknown` when you could not find out. Rate each row with the first criterion that applies, reading from High to Low. Between two levels, take the higher one.

| Risk | 🟢 Low | 🟡 Medium | 🔴 High |
|---|---|---|---|
| Reach: what depends on the changed code | One module, command or page, or docs only | Several modules, or code with a few callers | Shared code, a public API, or build, CI or config that everything passes through |
| Behaviour: what existing users or callers get without opting in | Nothing, or a defect fixed | Something new behind an option, a flag, or a new command or endpoint | A default changes, or an API, CLI flag, output format or schema breaks |
| Rollback: what it takes to undo | Revert the merge | Revert plus a step: a down migration, a config or flag change, a cache clear | Cannot be fully undone: data rewritten or deleted, a version published, messages sent |
| Sensitive areas: what it touches | None | Stored data, settings, infrastructure config | Authentication, permissions, secrets, payments, personal data, cryptography, the release pipeline |
| Proof: how it was shown to work | Shown working end to end, as a user meets it, on the final version | Automated tests only, or shown on an earlier version | Not run, or only compiled and linted |
| Dependencies: what it brings in | None changed | A patch or minor upgrade, or a new development-only dependency | A new runtime dependency, a major upgrade, or a new external service |

- Write the level as emoji plus word, never the emoji alone. The colour must not be the only carrier of the meaning. Join them with `&nbsp;`, so a narrow column does not split them.
- A 🟢 row has `—` in the Why column. Every other row has the level in bold and a Why of at most 12 words that names the concrete thing: which default, which table, which package. The eye then lands only on the rows that need it.
- For a docs-only change, reading the rendered page counts as end to end.
- Keep three columns, so the table fits a phone. The Proof row must agree with Checked. If Checked has a `❌` or `⏸` on the main scenario, Proof is not 🟢.

## A repository with its own template

Look for `pull_request_template.md` in `.github/`, the root or `docs/`, or for a `PULL_REQUEST_TEMPLATE/` folder in the same places. If there is one, it sets the structure:

- Keep its headings, order and checkboxes. Tick only what is true. Delete nothing that the template asks to keep.
- Put the content of this skill under the template heading that asks for it, for example Why under "Motivation" and Checked under "Testing".
- Add the sections of this skill that have no match after the template's own sections. The Risk table is always one of them, unless the template has its own risk format.

## Template

````markdown
## Why

<the problem, and for whom> Closes #<issue>

## What changed

- <gain for a user or caller>

## How it works

```mermaid
flowchart LR
    A[<part>] --> B[<part>]
```

## Before and after

**Before:** <one sentence with a measured number>

**After:** <one sentence with a measured number>

### <view or scenario>

<table><tr><th>Before</th><th>After</th></tr><tr><td width="50%">

![<what the picture shows>](./before.png)

</td><td width="50%">

![<what the picture shows>](./after.png)

</td></tr></table>

## Checked

| Scenario | Result | Evidence |
| --- | --- | --- |
| <what you did, as a user would> | ✅ Passed | <what you saw> |

- [x] <check>: <result with counts>
- [ ] <check>: not run, <reason>

<details>
<summary>How it was checked</summary>

```sh
<command>
```

</details>

## Risk

| Risk | Level | Why |
| --- | --- | --- |
| Reach | 🟢&nbsp;Low | — |
| Behaviour | **🔴&nbsp;High** | <which default changes> |
| Rollback | **🟡&nbsp;Medium** | <which step a revert needs> |
| Sensitive areas | 🟢&nbsp;Low | — |
| Proof | 🟢&nbsp;Low | — |
| Dependencies | **⚪&nbsp;Unknown** | <what you could not find out> |

<details>
<summary>Not done</summary>

- <known gap or follow-up>

</details>
````

Write the body to a file outside the repository and pass it with `gh pr create --body-file <file>`, or `gh pr edit --body-file <file>` for an update. Before you send it, read it once as the reviewer: every claim is observed, every gap is visible, nothing is private.
