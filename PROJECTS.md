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
| [bmd](https://github.com/yuichiro-naito/bmd) | Daemon that starts and controls bhyve processes from VM configuration files; leaves bridge and disk-image policy to the administrator. | Narrower lifecycle daemon; coordinate around startup and configuration needs rather than assuming it is a full VM manager. | FreeBSD-targeted; supported releases need confirmation. |
| [BVCP / bhyve-webadmin](https://github.com/DaVieS007/bhyve-webadmin) | Web control panel with CLI and API for managing bhyve VMs. | README describes a “Community Free-Of-Charge Edition” and restricts modification and redistribution; review its terms before reuse or contribution. | README states FreeBSD 13.4 or newer and amd64. |

## Other workflows where projects can fit together

These are starting points for collaboration, not claims that the projects are interchangeable or should be merged. A useful outcome may be shared formats, interoperability, upstream contributions, a migration path, or a clearer end-to-end user workflow.

### Jails and application deployment

- [Bastille](https://github.com/BastilleBSD/bastille) automates deployment and management of FreeBSD jails and containerized applications.
- [AppJail](https://github.com/DtxdF/AppJail) provides portable jails, application deployment, networking, and related jail workflows.
- [CBSD](https://github.com/cbsd/cbsd) manages jails and multiple virtualization engines through a broader orchestration framework.

People need to go from creating an isolated environment to deploying, networking, updating, backing up, and recovering an application. Maintainers could compare the overlapping parts, document how to move or contribute workloads across tools, and identify shared templates or compatibility tests where each project agrees.

### ZFS and NAS administration

- [WebZFS](https://github.com/webzfs/webzfs) describes pool, dataset, snapshot, replication, performance, and disk-health management.
- [dumpstore](https://github.com/langerma/dumpstore) describes NAS workflows spanning ZFS, disk health, datasets, and NFS/SMB/iSCSI sharing.
- [zfdash](https://github.com/ad4mts/zfdash) offers desktop and web interfaces for common ZFS pool, dataset, volume, snapshot, and encryption tasks.

A complete storage workflow can span disk health, pool and dataset management, snapshots and replication, shares, permissions, monitoring, and recovery. The projects could compare which pieces are mature, where integrations or shared safety practices would help, and how users can move between them without rebuilding the same management screens independently.

### Building, publishing, and installing packages

- [Poudriere](https://github.com/freebsd/poudriere) builds and tests FreeBSD packages in isolated jails and creates repositories.
- [pkg](https://github.com/freebsd/pkg) installs and manages packages from local or remote repositories.
- [OctoPkg](https://github.com/aarnt/octopkg) provides a Qt graphical front end for searching, installing, removing, and updating packages with pkg.

These tools already cover different steps of one path: build and test software, publish a repository, then help users discover and install packages. Possible community work includes beginner-friendly setup guidance, clearer handoffs from build results to repository configuration, and better shared testing of that complete path. Preserve each tool's purpose and upstream ownership.

## Suggest an existing project

Anyone can suggest an existing FreeBSD app from any repository, even if they do not own it. Use the [application idea form](https://github.com/r-FreeBSD/.github/issues/new?template=application_idea.yml), choose the related-projects field, and include its repository link, what it does, and any known status or way people could help. You do not need to propose a new app or have permission to suggest a public listing. Maintainers can add or update entries through a pull request; project owners can correct or request removal of an entry.

When a project is proposed, created, merged into another effort, paused, or no longer maintained, update this table through a pull request. Include a repository link, a plain-language problem statement, current status or specific collaboration needs, and only the FreeBSD releases, architectures, desktops, and install methods the project has actually checked. Keep entries concise and remove stale claims rather than guessing.

## Bring related projects together

When several projects address similar work, list them as related efforts and compare the user problem, working features, FreeBSD support, maintainers, and license or contribution terms. Invite their maintainers and users to discuss a shared direction and concrete ways to contribute upstream. The goal is to make it easier to join and improve a useful project, not to create another competing repository by default. Do not assume code can be combined or copied; preserve each project's ownership, license, and notices, and let maintainers choose whether to merge, cooperate, or remain separate.
