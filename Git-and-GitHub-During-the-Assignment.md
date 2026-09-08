# Git and GitHub During the Assignment

Git records versions of your assignment files. GitHub stores your personal repository online so you can back up your work and review automated repository feedback.

GitHub is **not** the assignment submission system. Submit graded work in D2L Brightspace according to the current Guidelines and Rubric.

> Use the top-level README for the exact commands. This page explains the repository model and workflow.

Repository README:

https://github.com/GC-STEM/it140-m3-assignment

## The Three Related Copies

Module Three normally involves three related copies:

1. **Public course repository:** `GC-STEM/it140-m3-assignment`
2. **Your personal private GitHub repository:** `it140-m3-assignment` in your account
3. **Your local clone:** normally `~/Repos/it140-m3-assignment`

You edit the **local clone of your personal repository**.

The public course repository provides the starting files and current instructions. Do not edit it directly.

## Do Not Fork or Use This Template

Do not select GitHub's **Fork** or **Use this template** buttons for this assignment.

The root README provides the supported workflow for creating your personal private repository. Using another GitHub path can interfere with later commands, troubleshooting, or automated checks.

## Create the Personal Repository Only Once

Create your personal `it140-m3-assignment` repository one time.

When you return later:

- Open the existing local clone if it is already on your device.
- If the personal GitHub repository exists but the device has no local clone, clone your **existing personal repository**.
- Do not create another repository from the public course template.

## Save, Commit, and Push

A useful model is:

> **Edit → Save → Commit → Push**

- **Save** writes your current edits to the device.
- **Commit** records selected changes in local Git history.
- **Push** sends those commits to your personal GitHub repository.

The root README identifies the student-editable files and provides the current tested command sequence.

## Keep Your Personal Repository Private

The supported setup workflow creates your assignment repository as **private**.

Keep graded assignment work private unless the course explicitly directs you to share it.

Do not post completed flowchart or pseudocode solutions in public Issues or Discussions.

## Working on More Than One Device

Using one device for an assignment is the simplest and safest approach.

If you must switch devices:

1. Save, commit, and push current work before leaving the first device.
2. Use the same personal repository on the second device.
3. Synchronize from GitHub before editing.
4. If Git reports a conflict, diverged history, or inability to fast-forward, stop and get help before changing more files.

Do not try random merge, reset, rebase, or force-push commands.

The exact synchronization commands remain in the root README.

## GitHub Actions After a Push

Each push can run:

> **IT 140 Checks → Assignment artifact check**

The check reviews basic repository/file conditions and provides formative feedback.

A green check is **not a grade** and **does not submit the assignment**.

See [[Testing and Debugging]].

## GitHub Is Not the Submission System

A successful push backs up your work and can start automated checks.

The assignment is submitted separately through D2L Brightspace.

Before submitting:

1. Save the graded files.
2. Follow the root README's commit and push workflow.
3. Review the latest Assignment artifact check.
4. Upload the two graded files identified by the current Guidelines and Rubric.

## Recovery and Existing Repository Problems

If a personal repository or local folder already exists, or if the local copy is damaged, use the recovery section in the current root README.

Preserve existing work whenever possible. If you are unsure which copy contains the newest work, stop before deleting or renaming anything and ask for help.

See [[Assignment Problems and Support]].
