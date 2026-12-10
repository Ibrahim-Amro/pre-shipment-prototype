![Pre-Shipment banner](assets/readme/banner.png)

# Pre-Shipment

![Language: JavaScript](https://img.shields.io/badge/Language-JavaScript-1B49C4?style=flat-square) ![Platform: Web browser](https://img.shields.io/badge/Platform-Web_browser-1B49C4?style=flat-square) ![Context: Hackathon](https://img.shields.io/badge/Context-Hackathon-1B49C4?style=flat-square) ![Status: Prototype](https://img.shields.io/badge/Status-Prototype-1B49C4?style=flat-square)

A prototype workspace for user acceptance testing (UAT). It brings managers, testers, developers and customers into one process, from a finished build to the customer's final approval.

[Watch the demonstration](https://youtu.be/Rs3gyY1yZow) · [Presentation](presentations/PreShipment_Centered_Animated_Overview_v2.pptx) · [User guide](docs/REFERENCE.md) · [Data model](ERD.md)

## Overview

Acceptance testing often depends on spreadsheets, email and separate bug trackers. Information is lost between them, and it can be difficult to determine whether a release is ready. Pre-Shipment places the entire process in one workspace and prevents a release from advancing until the required work is complete.

The prototype was built for the Pfizer Hackathon. It is fully interactive and stores its data in the browser.

> [!NOTE]
> AI analysis, sign-in credentials and email delivery are simulated for demonstration purposes. This is a concept project, not an official Pfizer product.

## Features

- **Four connected roles,** each with a dedicated workspace:

| Role | Responsibility |
| --- | --- |
| Manager | Prepares scenarios, assigns the team, approves fixes and invites the customer |
| Tester | Performs test cases, records evidence and retests fixes |
| Developer | Investigates findings and submits new builds |
| Customer | Tries the beta application and sends feedback |

- **Scenario preparation** from a requirements document, with simulated AI assistance.
- **Structured bug reports** with steps, expected results and attachments of up to 25 MB.
- **Release gates** that block customer access while tests or findings remain open.
- **Interactive beta application** in which customers can complete realistic tasks.
- **Shared view** that displays three staff roles side by side and updates them together.
- **Demonstration data** with ten sample projects at different stages.

## Screenshots

[![Video thumbnail for the Pre-Shipment demonstration](docs/images/pre-shipment-youtube-thumbnail.png)](https://youtu.be/Rs3gyY1yZow)

The manager's project overview:

![Manager workspace with projects ordered by priority](assets/readme/manager-workspace.png)

The shared view, with manager, developer and tester working on the same project:

![Three staff workspaces displayed side by side](assets/readme/shared-workspace.png)

*All people, projects and reports shown are fictional.*

## How it works

```mermaid
flowchart TD
    A[Manager registers a finished build] --> B[Scenarios are prepared and approved]
    B --> C[Tester performs each case]
    C --> D{Result}
    D -->|Blocked| C
    D -->|Fail| E[Finding is sent to a developer]
    E --> F[Developer submits a new build]
    F --> G[Original tester retests]
    G -->|Fail| E
    G -->|Pass| H[Manager reviews the fix]
    H -->|Changes requested| E
    H -->|Approved| I{All cases passed and<br/>findings resolved?}
    D -->|Pass| I
    I -->|No| C
    I -->|Yes| J[Customer receives a beta invitation]
    J --> K[Customer sends feedback]
    K --> L{Manager decision}
    L -->|New defect| E
    L -->|Accepted| M[Release accepted]
```

A manager may also share an early beta before testing is complete. This requires an explicit acknowledgement, and the invitation is marked as unfinished.

## Code walkthrough

The application uses plain JavaScript without a framework or build step. Each file manages one area of the workspace.

```mermaid
flowchart LR
    A[app.js<br/>navigation and shared state] --> W[uat-workflow.js<br/>rules and gates]
    M[uat-manager.js] --> W
    T[uat-tester.js] --> W
    D[workspaces.js] --> W
    B[beta.js<br/>customer application] --> A
    A <--> L[(localStorage<br/>projects and findings)]
    W <--> I[(IndexedDB<br/>evidence files)]
    F[four-view.js<br/>shared view] --> A
```

| File | Responsibility |
| --- | --- |
| `dist/app.js` | Navigation, sign-in, saved state and synchronisation |
| `dist/uat-workflow.js` | Test results, findings, retests and release gates |
| `dist/uat-manager.js` | Requirements, scenarios, assignments and project stages |
| `dist/uat-tester.js` | Test checklist and reporting |
| `dist/workspaces.js` | Role workspaces, including the developer's |
| `dist/beta.js` | Customer access and the beta application |
| `dist/four-view.js` | Shared view of several roles |
| `dist/project-priority.js` | Priority calculation and ordering |
| `dist/demo-workspace.js` | Ten sample projects |
| `serve.mjs` | Local web server |

**One function controls the release gate.** A project can advance only when it is in the testing stage, every case has passed, every linked bug is resolved and no other finding is open:

```javascript
return Boolean(cases?.length && cases.every(test => test.status === 'pass' &&
  (!test.bugId || workspace().issues.find(issue => issue.id === test.bugId)?.status === 'Resolved')) &&
  !workspace().issues.some(issue => issue.projectId === project.id && issue.status !== 'Resolved'));
```

**Rules are checked when an action is performed, not only when it is displayed.** For example, `submitFix` confirms that the user is the assigned developer, the finding is open, notes have been written and the build number has changed.

**Several windows remain synchronised.** When one window saves a change, the browser sends a `storage` event to the others. Each window then loads the latest data and merges it with its own.

**Evidence is stored separately.** Screenshots and videos are too large for `localStorage`, so they are kept in IndexedDB and linked to the relevant finding.

The [data model](ERD.md) documents the relationships between projects, cases, findings and people.

## Getting started

### Requirements

- A modern web browser
- Node.js 20 or later, for the shared view and tests

### Run the prototype

```bash
git clone https://github.com/Ibrahim-Amro/pre-shipment-prototype.git
cd pre-shipment-prototype
npm start
```

Open [127.0.0.1:4173](http://127.0.0.1:4173). On Windows, `Start Prototype.cmd` performs the same step. A single workspace can also be explored by opening `dist/index.html` directly.

### Suggested demonstration

1. Select **Sign In** and enter `admin` for both the user name and password.
2. Select **Demo data** to load ten sample projects.
3. Open a project to review its progress and findings.
4. Select **Open staff workspace** to view three roles together.
5. Select **Customer beta** to experience the customer's view.

The [user guide](docs/REFERENCE.md) describes every stage in detail.

## Testing

```bash
npm ci --ignore-scripts
npx playwright install chromium
npm run test:gui
```

The 24 browser suites perform the workflow as a user would, through buttons, forms and dialogs. They cover all four roles, release gates, saved sessions and layouts for phones and desktop computers. The [QA report](QA-REPORT.md) records the scenarios and the defects corrected during development.

## Limitations

- **Data remains in one browser.** There is no server database, so different computers cannot share a workspace.
- **AI and email functions are simulated.** No model is contacted and no message is sent.
- **Sign-in is for demonstration only** and does not provide security.
- **Two browser suites require an update.** `test-qa-full` and `qa-beta-stale` were written before fixes opened automatically for retesting, and they stop at the new window.

## Credits and licence

Created by Ibrahim Amro for the Pfizer Hackathon. Portraits from [Random User Generator](https://randomuser.me/) are paired with fictional names. Fonts are [DM Sans](dist/fonts/DM-Sans-OFL.txt) and [Manrope](dist/fonts/Manrope-OFL.txt), under the SIL Open Font License. The Pfizer name and logo are trademarks of Pfizer Inc. and appear only in the context of the hackathon. This repository does not currently include an open-source licence.

## More projects

| Project | Summary | Technology |
| --- | --- | --- |
| [ArduLab 3D](https://ia582.brighton.domains/ardulab/) (live site) | Virtual Arduino laboratory that runs in the browser | JavaScript, three.js |
| [Observatory](https://github.com/Ibrahim-Amro/Observatory-Browser-Privacy-Lab) | Interactive lesson on what websites can observe | JavaScript, PHP |
| [Pre-Shipment](https://github.com/Ibrahim-Amro/pre-shipment-prototype) | Workspace for user acceptance testing | JavaScript, Node.js |
| [Auto Reject Cookies](https://github.com/Ibrahim-Amro/Additional-Cookies-Auto-Reject) | Browser extension that declines optional cookies | JavaScript |
| [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project) | Desktop ATM with NFC card sign-in | Java, JavaFX, MySQL |
| [NFC Card Reader](https://github.com/Ibrahim-Amro/APK_NFC_Reader) | Android companion app for the ATM | Java, Android |
| [AI Gmail](https://github.com/Ibrahim-Amro/AI-Integrated-in-Gmail-Pfizer-Hackathon-2026) | Inbox triage and follow-up dashboard | Python, Streamlit |
| [Driving Test Slot Checker](https://github.com/Ibrahim-Amro/UK-Driving-Test-Finder) | Archived study in browser automation | JavaScript |
| [Employee Time Tracker](https://github.com/Ibrahim-Amro/Hours-counting-Sample) | Clock-in application with printed receipts | Python, Tkinter |
| [Store Inventory](https://github.com/Ibrahim-Amro/Store-Inventory) | Stock management application | Java, JavaFX, MySQL |

---

**Ibrahim Amro** · BSc (Hons) Computer Science with Artificial Intelligence, University of Brighton · [GitHub](https://github.com/Ibrahim-Amro) · [LinkedIn](https://www.linkedin.com/in/ibrahimamro/)
