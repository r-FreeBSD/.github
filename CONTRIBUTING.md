# Contributing

Welcome. You can contribute an idea, a question, documentation, a small fix, or a complete application. Experience is not a prerequisite. Be clear about what you know, what you tried, and where you would like help.

## Before starting

- Read the project's README and any repository-specific `AGENTS.md` or contribution guide.
- For a substantial change, open an issue or discussion first so the scope and intended behavior can be agreed before you invest time.
- Say which FreeBSD release, architecture, desktop, and installation method you are targeting. If you have not checked these yet, say so.
- Check the project's license and dependency guidance before copying code or adding dependencies. Do not submit code or assets whose origin or license is unclear.

## Make a useful contribution

- Keep changes focused and describe the user problem they solve.
- Explain important behavior, failure cases, permissions, data storage, network use, and recovery where relevant.
- Treat user input, imported files, and network data as untrusted. Never include real credentials or personal data in code, logs, screenshots, or test fixtures.
- Add or update focused tests when behavior changes. If you are new to testing, describe how someone can reproduce the behavior and ask for help writing the test.
- Report checks honestly: distinguish a source review or Linux build from a FreeBSD build, runtime check, desktop workflow, and package install.
- For GUI changes, consider system themes and fonts, keyboard use, screen readers, scaling, and visible focus.
- Preserve existing data and interfaces unless the change includes a safe migration and recovery path.

## Pull requests

Use the pull request template. Include a short summary, how to try the change, checks actually run, and known limitations. A draft pull request is welcome when you want early feedback.

Review is collaborative. Maintainers should explain requested changes, separate blockers from suggestions, and help contributors find a manageable next step. A request for changes is not a judgment of the contributor.

## Ready to merge

Maintainers decide whether a change fits the project and has enough evidence for its risk. Security-sensitive changes, privileged operations, data migrations, and release claims need careful review. If a check cannot be performed, document the gap and do not claim it passed. Small documentation or exploratory contributions should not be burdened with unrelated release gates.
