# Working in Your Course IDE

Module Three uses VS Code to work with the assignment's Markdown, Draw.io, pseudocode, and optional Python files.

> This page explains the tools. Use the top-level repository README for the current step-by-step workflow and commands.

Repository README:

https://github.com/GC-STEM/it140-m3-assignment

## Work in the Local Clone of Your Personal Repository

The public `GC-STEM/it140-m3-assignment` repository is the course template.

The root README tells you how to create a **personal private GitHub repository** and local clone. Open the local clone of your personal repository in VS Code, normally:

`~/Repos/it140-m3-assignment`

Do not edit the public course template. Do not use GitHub's **Fork** or **Use this template** buttons.

See [[Git and GitHub During the Assignment]].

## Open the Whole Repository Folder

Open the complete `it140-m3-assignment` folder in VS Code so the Explorer shows the repository structure and VS Code can apply the repository's workspace settings and extension recommendations.

Important files include:

* `paycheck_calculator_sdw.md` — optional working notes
* `analysis/` — requirements and Analyze guidance
* `design/paycheck_calculator.drawio` — graded flowchart
* `design/paycheck_calculator.pseudo` — graded pseudocode
* `src/paycheck_calculator.py` — optional Python practice
* `tests/` — optional testing practice

## Workspace Trust and Restricted Mode

If you completed Module One setup, your course `Repos` folder should normally already be trusted.

If VS Code opens the repository in **Restricted Mode**:

1. Follow the Workspace Trust directions in the current root README.
2. Trust the course `Repos` folder rather than only this one assignment folder.
3. Confirm that Restricted Mode is no longer active before relying on course extensions or workspace settings.

Do not disable security controls or trust unrelated folders simply to remove a warning.

## Windows: Use Git Bash for README Bash Blocks

The root README uses command blocks labeled `bash` so the same command style works on the CVD, Linux, macOS, and Windows.

On Windows, run those `bash` blocks in **Git Bash**, not PowerShell or Command Prompt.

The exact commands remain in the root README so they can be tested and maintained in one place.

## Draw.io

The graded flowchart is:

`design/paycheck_calculator.drawio`

The course Draw.io extension lets you create and edit the diagram inside VS Code.

Keep the file in its original location and format. GitHub's assignment artifact check can confirm basic file state such as whether the Draw.io file remains readable XML, but it cannot grade the quality of your flowchart.

## Pseudocode

The graded pseudocode is:

`design/paycheck_calculator.pseudo`

The course pseudocode extension provides syntax highlighting so the file is easier to read and edit.

Pseudocode is a design representation, not executable Python. Follow the Design README and current rubric rather than trying to make the file run in Python.

## Markdown

The repository uses Markdown for README files, technical documents, and the SDW.

Use Markdown Preview when you want the formatted view. Side-by-side source and preview can help when you are editing your own SDW notes.

## Optional Python Practice

After both graded design files are complete, you may continue into the optional Construct and Test phases.

The optional Python file is:

`src/paycheck_calculator.py`

This file is not one of the two graded Module Three deliverables.

## Recommended Extensions

The repository includes `.vscode/extensions.json` recommendations for course-supported tools such as:

* Draw.io
* Pseudocode support
* Markdown tools
* Pylance and Python support
* Ruff
* Python Debugger and Python Environments
* Code Spell Checker

If expected extensions appear unavailable, first verify Workspace Trust and your Module One course IDE setup.

## Integrated Terminal and Source Control

VS Code includes an integrated terminal and Source Control view.

The root README provides the supported Git workflow for saving progress and synchronizing your personal repository. You do not need to learn every Source Control feature for this assignment.

A useful distinction is:

> **Save** updates the file on your current device.  
> **Commit** records selected changes in local Git history.  
> **Push** sends committed changes to your personal GitHub repository.

## GitHub Actions Is Separate from VS Code

After you push changes, GitHub runs **IT 140 Checks** online.

For Module Three, the student-facing check is:

> **Assignment artifact check**

You review it in the **Actions** tab of your personal GitHub repository. It is separate from VS Code's Problems panel and from optional Python test output.

See [[Testing and Debugging]].

## If the IDE Is Not Working

If Python, Git, GitHub CLI, VS Code, or course extensions are missing or broken across course repositories, return to Module One setup support:

https://github.com/GC-STEM/it140-m1-setup-tasks/wiki/Setup-Problems-and-Support

For a problem specific to this repository, see [[Assignment Problems and Support]].
