# r-FreeBSD project catalog

This community-maintained index helps people find related work and collaborators before creating another application. Projects may live in r-FreeBSD or in any other repository; a listing does not mean r-FreeBSD owns, maintains, or endorses that project. This is not a complete list of FreeBSD software. Also search the [organization repositories](https://github.com/orgs/r-FreeBSD/repositories) and [FreeBSD packages](https://www.freshports.org/).

## Bhyve virtualization tools

The projects below were found in an initial GitHub scan on 2026-11-30. This is a starting point for comparison, not a complete survey, security review, or endorsement. Descriptions summarize their repository pages; check current maintenance, supported releases, license terms, and actual behavior with project maintainers before relying on them.

These tools overlap in places but work at different layers. The goal is to find shared user needs and help people contribute to suitable existing projects. This list does not mean all projects should merge into one codebase.

| Project | What it does (as described by its repository) | Status / collaboration notes | FreeBSD targets stated by project |
| --- | --- | --- | --- |
| [vm-bhyve](https://github.com/freebsd/vm-bhyve) | Shell-based, low-dependency bhyve VM manager with VM, switch, and storage workflows. | Main upstream repository; check its current release and contribution guidance. | README says support follows FreeBSD's supported-release lifecycle; check the current release notes. |
| [CBSD](https://github.com/cbsd/cbsd) | Broader cross-platform VM and container framework; supports bhyve as well as jails and other engines. | Wider orchestration scope than a single-host VM manager; compare desired workflow before proposing overlapping features. | README lists FreeBSD with bhyve and jail support, among other platforms. |
| [Sylve](https://github.com/AlchemillaHQ/Sylve) | FreeBSD infrastructure management interface covering bhyve, jails, ZFS, networking, and related operations. | Broad administration scope; review its requirements and security model before comparing individual features. | README states FreeBSD 15.0 or newer for its current version. |
| [bhyvemgr](https://github.com/alonsobsd/bhyvemgr) | FreePascal/Lazarus GUI and client/server application for creating and managing bhyve VMs. | Desktop-oriented workflow; repository README says the client/server design began with v2.0.0. | README states amd64 and aarch64. |
| [bmd](https://github.com/yuichiro-naito/bmd) | Daemon that starts and controls bhyve processes from VM configuration files; leaves bridge and disk-image policy to the administrator. | Narrower lifecycle daemon; coordinate around startup and configuration needs rather than assuming it is a full VM manager. | FreeBSD project; confirm supported releases from current README and ports. |
| [BVCP / bhyve-webadmin](https://github.com/DaVieS007/bhyve-webadmin) | Web control panel with CLI and API for managing bhyve VMs. | README describes a “Community Free-Of-Charge Edition” and restricts modification and redistribution; review its terms before reuse or contribution. | README states FreeBSD 13.4 or newer and amd64. |

## Suggest an existing project

Anyone can suggest an existing FreeBSD app from any repository, even if they do not own it. Use the [application idea form](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml), choose the related-projects field, and include its repository link, what it does, and any known status or way people could help. You do not need to propose a new app or have permission to suggest a public listing. Maintainers can add or update entries through a pull request; project owners can correct or request removal of an entry.

When a project is proposed, created, merged into another effort, paused, or no longer maintained, update this table through a pull request. Include a repository link, a plain-language problem statement, current status or specific collaboration needs, and only the FreeBSD releases, architectures, desktops, and install methods the project has actually checked. Keep entries concise and remove stale claims rather than guessing.

## Bring related projects together

When several projects address similar work, list them as related efforts and compare the user problem, working features, FreeBSD support, maintainers, and license or contribution terms. Invite their maintainers and users to discuss a shared direction and concrete ways to contribute upstream. The goal is to make it easier to join and improve a useful project, not to create another competing repository by default. Do not assume code can be combined or copied; preserve each project's ownership, license, and notices, and let maintainers choose whether to merge, cooperate, or remain separate.
