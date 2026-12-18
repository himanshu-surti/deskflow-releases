
# DeskFlow Releases

Official release repository for **DeskFlow**, a desktop application designed to simplify project management, task tracking, employee workload monitoring, and team collaboration.

This repository hosts downloadable Windows installers and release metadata used by DeskFlow's built-in automatic update system.

## Latest Release

**Version:** v0.1.2

**Release Date:** December 18, 2026

**Download:** [DeskFlow Setup 0.1.2.exe](https://github.com/himanshu-surti/deskflow-releases/releases/download/v0.1.2/DeskFlow-Setup-0.1.2.exe)

## Download & Installation

1. Open the [Latest Releases](https://github.com/himanshu-surti/deskflow-releases/releases/latest) page.
2. Download `DeskFlow-Setup-0.1.2.exe`.
3. Run the installer.
4. Follow the installation instructions.
5. Launch DeskFlow.

## What's New in v0.1.2

This release includes the following improvements:

- **Project Membership:** Add employees to projects and manage their roles.
- **Task Assignment:** Assign tasks to project members.
- **My Tasks:** Dedicated view for tasks assigned to the logged-in employee.
- **Employee Workload:** Monitor employee task allocation and workload.
- **Activity Tracking:** Track activities and changes across the application.
- **Dashboard Synchronization:** Display dynamic project and task information.
- **UI Improvements:** Improved navigation, scrolling, and overall usability.
- **Performance & Stability:** Backend and frontend improvements.

## Automatic Updates

DeskFlow includes a built-in automatic update mechanism.

The application checks the GitHub Releases repository for newer versions and provides an update notification when an update is available.

The following release assets support automatic updates:

| File | Purpose |
|---|---|
| `DeskFlow-Setup-0.1.2.exe` | Windows installer |
| `DeskFlow-Setup-0.1.2.exe.blockmap` | Differential update support |
| `latest.yml` | Version and update metadata |

**Important:** All three files must be uploaded together for the automatic update mechanism to work correctly.

## Release History

| Version | Release | Status |
|---|---|---|
| v0.1.2 | Project & Task Management enhancements | Latest |
| v0.1.1 | Previous application release | Available |
| v0.1.0 | Initial application release | Available |

See the [complete release history](https://github.com/himanshu-surti/deskflow-releases/releases).

## Repository Structure

```text
deskflow-releases/
│
├── README.md
│
└── GitHub Releases
    ├── v0.1.0
    ├── v0.1.1
    └── v0.1.2
        ├── DeskFlow-Setup-0.1.2.exe
        ├── DeskFlow-Setup-0.1.2.exe.blockmap
        └── latest.yml
```

## Application Information

- **Application:** DeskFlow
- **Platform:** Windows Desktop
- **Technology:** Electron, React, TypeScript, Node.js
- **Release Hosting:** GitHub Releases
- **Repository:** [deskflow-releases](https://github.com/himanshu-surti/deskflow-releases)

## Support

For application issues, bug reports, or feature requests, please use the project's issue tracker:

[DeskFlow Desktop Issues](https://github.com/himanshu-surti/deskflow-desktop/issues)

---

© 2026 DeskFlow. All rights reserved.
