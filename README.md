# Sprint Board

Single-file HTML app for scrum sessions. Four screens: Sprint overview, Developer board, TMT tracker, Skills and assignments.
Open `index.html` from GitHub Pages (or any static host). There is no build step.

## Token
Create an Azure DevOps personal access token with **Work Items: Read and Write**, paste it into Settings.
The token stays in the browser (session storage, or local storage if you tick "Remember"). **Never commit a token to this repository.**

## What it writes to Azure DevOps
- Dragging a card changes `System.State`. Dragging to Done also sets Remaining Work to 0.
- Picking a size writes Original Estimate (S 2, M 5, L 14, XL 24 hours). If the item is not in a Proposed state, only Original Estimate is written; otherwise Remaining Work is written too.
- Assign on the Skills screen writes `System.AssignedTo`.

## Test rejected rework
Bugs and tasks have a boolean field called **Test Rejected**. When it is true, QA or the client returned the item because of a developer fault. The board finds the field by its display name "Test Rejected" (override it in Settings under Fields; a warning shows if it is not found).
- Kanban: the card has a red border, a "Test rejected" tag and a **Rework 1 h / 3 h / 5 h** picker. Rejected cards sort to the top of each lane.
- Burndown: the blue line is planned work without rejected items. A red line shows the rework hours you picked for open rejected items.
- The item's own shirt size counts in the developer's hours committed like any other item. The 1 / 3 / 5 h rework pick is separate: it only feeds the red burndown line and is never added to committed hours.
- The 1 / 3 / 5 h picks are kept in the browser only (local storage). **Nothing is written to Azure DevOps for them.** Other people and other browsers do not see them.

## Due date on Kanban cards
Each open card shows the Azure DevOps **Due Date** as a coloured stripe on its left edge and a chip next to the age:
- **Red**: overdue ("Overdue 3 d").
- **Amber**: due today or tomorrow.
- **Green**: due later ("Due 28 Nov").
- **Grey, dashed**: no due date set.
Finished cards stay neutral and only show the plain date, so a Done card never looks overdue. Hover the chip for the full date. The stripe sits inside the card, so it does not clash with the red border on Test rejected cards. Card order in each lane is unchanged. Read-only: nothing is written to Azure DevOps for this.

## Sprint planning tab
Plan the coming sprint. It opens on the next sprint; change it with "Sprint to plan".
- **Header and tiles**: hours committed against capacity (developers × target hours), the must-do count, unplanned work since the plan was locked, and items that are not ready (no effort, not assigned, blocked).
- **Must-do**: click the star on any item in the Sprint plan table. This adds or removes the **Must-do** tag on the work item in Azure DevOps, so the whole team sees it. The tag name is set in Settings.
- **Definition of done**: a checklist shown on the page. Edit it in Settings, under Sprint planning. It is kept in this browser.
- **Lock the plan**: when planning is agreed, click Lock the plan. That saves a snapshot of the sprint in this browser. Anything added or taken out afterwards appears under "Came in unplanned" (test rejected rework is not counted as unplanned). Use Export on "Photos and data" to move a locked plan to another browser.
- **To make room**: how many hours should leave (the larger of the net unplanned hours and the hours over capacity) and which items could go. Never suggested: must-do, Critical, P1, test rejected, started or unplanned items. Order: lowest priority, then no or latest due date, then largest. "Move to pool" changes the item's iteration to the pool path and needs a second click to confirm.
- **Unallocated pool**: every item in the pool iteration (default `Solvem - SDLC\Unallocated Pool`, set in Settings), with search, type, priority and an include-completed switch. Read-only. Like the board, it only shows items under your Area path.

## Notes and dependencies on cards
Each Kanban card has an icon: grey = has a note, amber = waiting on another developer, red = overdue (waiting longer than the stuck days, promised date passed, or the linked item is blocked), green = dependency cleared. The developer being waited on sees an "others are waiting" icon on the linked card.
Everything is stored in Azure DevOps so it is visible there too:
- **Comments** on the work item: notes, and dependency events that start with `[Board]` (waiting on, promised date changed, promise missed with reason, completed).
- **Tags**: `Waiting-<developer>` while waiting, `Dep-Cleared` once cleared.
- **Predecessor link** (`System.LinkTypes.Dependency-Reverse`) when a specific card is chosen.
One active dependency per card. The token needs Work Items: Read and Write (comments and links included).

## Notes
- States, work item types and field names are read from Azure DevOps. Client, Severity, Priority and Due Date fields are found by name; override them in Settings if needed.
- Master Tracker children are found through parent links (recursive). Finished Master Trackers (Completed category) are hidden.
- Photos and the skills matrix live in the browser. Use Photos and data to export or import them as text.
- Add `#demo` to the address to try it with invented data.
