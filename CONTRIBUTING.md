# Contributing

Welcome. r-FreeBSD is an independent community project, not affiliated with or an official part of the FreeBSD Project. Beginners and experienced contributors are encouraged to share ideas, learn together, mentor, and help one another. You can contribute an idea, a question, documentation, a small fix, or a complete application. Experience is not a prerequisite. The [getting started guide](GETTING_STARTED.md) explains the basics in plain language. Be clear about what you know, what you tried, and where you would like help.

## Before starting

- Read the project's README and any repository-specific AGENTS.md or contribution guide.
- For a substantial change, open an issue or discussion first so the scope and intended behavior can be agreed before you invest time.
- Say which FreeBSD release, architecture, desktop, and installation method you are targeting. If you have not checked these yet, say so.
- Check the project's license and dependency guidance before copying code or adding dependencies. Do not submit code or assets whose origin or license is unclear.

## Before proposing a new application

- Search the [community project catalog](PROJECTS.md), organization repositories and issues, and the FreeBSD package collection for related tools.
- Suggest useful existing apps from any repository for the catalog, even if you are not their owner. Include a link and a short description in the related-projects field of the application idea form; you can do this without proposing a new app.
- If a project could meet the need, ask to join or collaborate there first. Otherwise, open an [application idea](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml) describing the user problem, workflow, related projects, and the important difference. It is fine to be unsure; maintainers can help research and connect people.
- Create a repository after discussing whether existing work can be extended or should be split. New repositories should start from the [FreeBSD app template](https://github.com/r-FreeBSD/freebsd-app-template), which includes the project guidance and MIT license.
- Tell maintainers when an application starts, joins another project, pauses, or is no longer maintained so the catalog remains useful.

## Bringing an existing app into the organization

An app can collaborate with r-FreeBSD without being transferred. Check the [project catalog](PROJECTS.md) and repositories for related work, then open an [application idea](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml) with the repository URL, purpose, current license, ownership or transfer authority, and the collaboration or hosting help you want. Discuss whether the best fit is collaboration, catalog listing, or an organization transfer.

Do not transfer a repository until its current owners and organization maintainers agree on ownership, access, maintainers, and timing. Preserve Git history, license and attribution notices, and contributor rights. Before a transfer, plan the effects on repository URLs, releases, packages, CI, secrets, integrations, and any active contributor work. If ownership or license permission is unclear, pause the transfer and ask for review.

## Licenses and reuse

The starter defaults to **MIT**. The community's limited choices are MIT, Apache-2.0, BSD-2-Clause, and BSD-3-Clause; read the license text and update the repository's LICENSE before choosing a different one or accepting contributions under changed terms. See the [FreeBSD app guidance](AGENTS.md#licenses-and-code-provenance) for the important distinction between the operating system's overall license and the licenses on individual FreeBSD files. Preserve all upstream copyright and license notices, and document the origin and license of dependencies and assets. Ask for review when provenance or compatibility is unclear; do not guess.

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
