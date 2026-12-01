# Contributing

Welcome. r-FreeBSD is an independent community project, not affiliated with or an official part of the FreeBSD Project. Beginners and experienced contributors are encouraged to share ideas, learn together, mentor, and help one another. You can contribute an idea, a question, documentation, a small fix, or a complete application. Experience is not a prerequisite. The [getting started guide](GETTING_STARTED.md) explains the basics in plain language.

## Before starting

- Read the project's README and any repository-specific AGENTS.md or contribution guide.
- For a substantial change, open an issue or discussion first so the scope and intended behavior can be agreed before you invest time.
- Before proposing a new application, check the [project catalog](PROJECTS.md), organization repositories and issues, and FreeBSD packages. If related work exists, ask whether you can join or improve it. Otherwise, use the [application idea form](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml) and explain what is different about the user problem or workflow. It is fine to ask for help with this research.
- New repositories should use the [FreeBSD app repository template](https://github.com/r-FreeBSD/freebsd-app-template). It includes AGENTS.md, starter folders, a feature request issue form, and an MIT license by default.
- Say which FreeBSD release, architecture, desktop, and installation method you are targeting. If you have not checked these yet, say so.
- Check the project's license and dependency guidance before copying code or adding dependencies. FreeBSD source files have individual licensing; inspect the exact file and preserve its notices. Do not submit code or assets whose origin or license is unclear.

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

Maintainers decide whether a change fits the project and has enough evidence for its risk. Security-sensitive changes, privileged operations, data migrations, and release claims need careful review. If a check cannot be performed, document the gap and do not claim it passed. Small documentation or exploratory contributions should not be burdened with unrelated release gates.# Contributing

Welcome. You can contribute an idea, a question, documentation, a small fix, or a complete application. Experience is not a prerequisite. The [getting started guide](GETTING_STARTED.md) explains the basics in plain language.

## Before starting

- Read the project's README and any repository-specific AGENTS.md or contribution guide.
- For a substantial change, open an issue or discussion first so the scope and intended behavior can be agreed before you invest time.
- Before proposing a new application, check the [project catalog](PROJECTS.md), organization repositories and issues, and FreeBSD packages. If related work exists, ask whether you can join or improve it. Otherwise, use the [application idea form](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml) and explain what is different about the user problem or workflow. It is fine to ask for help with this research.
- New repositories should use the [FreeBSD app repository template](https://github.com/r-FreeBSD/freebsd-app-template). It includes AGENTS.md, starter folders, a feature request issue form, and an MIT license by default.
- Say which FreeBSD release, architecture, desktop, and installation method you are targeting. If you have not checked these yet, say so.
- Check the project's license and dependency guidance before copying code or adding dependencies. FreeBSD source files have individual licensing; inspect the exact file and preserve its notices. Do not submit code or assets whose origin or license is unclear.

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


## Bringing an existing app into the organization

An app can collaborate with r-FreeBSD without being transferred. Check the [project catalog](PROJECTS.md) and repositories for related work, then open an [application idea](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml) with the repository URL, purpose, current license, ownership or transfer authority, and the collaboration or hosting help you want. Discuss whether the best fit is collaboration, catalog listing, or an organization transfer.

Do not transfer a repository until its current owners and organization maintainers agree on ownership, access, maintainers, and timing. Preserve Git history, license and attribution notices, and contributor rights. Before a transfer, plan the effects on repository URLs, releases, packages, CI, secrets, integrations, and any active contributor work. If ownership or license permission is unclear, pause the transfer and ask for review.
