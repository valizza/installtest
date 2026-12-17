# Install and manage products: design prototype

A clickable design prototype used for an unmoderated usability test. Nothing is installed, and all data is simulated. Product names and versions are placeholders.

## Links

Replace `<site>` with the GitHub Pages address of this repo.

| Use | Link |
| --- | --- |
| Start of the test (tasks 1 to 5, 7, 8) | `<site>/` |
| Task 6, notice and handle a problem | `<site>/?trigger=bell` |

## Task links and success URLs (usertesting.com)

Each task has a start link. When the participant completes the task, `&success=task-N` is added to the address bar. Set that as the task's success URL in usertesting.com (match on "contains" `success=task-N`).

| Task | Start link | Success URL (appears when done) |
| --- | --- | --- |
| Task 1 | `<site>/?task=1` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=1&success=task-1` |
| Task 2 | `<site>/?task=2` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=2&success=task-2` |
| Task 3 | `<site>/?task=3` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=3&success=task-3` |
| Task 4 | `<site>/?task=4` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=4&success=task-4` |
| Task 5 | `<site>/?task=5` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=5&success=task-5` |
| Task 6 | `<site>/?task=6` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=6&success=task-6` |
| Task 7 | `<site>/?task=7` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=7&success=task-7` |
| Task 8 | `<site>/?task=8` | `<site>/?project=install&auth=in&persona=self&scenario=test-start&task=8&success=task-8` |

Success triggers (only for these products): 1 launch Mechanix, 2 open Mechanix details, 3 start the Buildry 2025 update (a 2025.3 update is seeded in this build), 4 open Browse or open Draftly in Browse, 5 start the Draftly install with release year 2025 and language German, 6 retry the failed item (Modelia 2026); opening the notification panel or History alone does not count, 7 widen the History date filter to Year to date or Last 12 months, 8 Mechanix uninstall completes. Task 7's link pre-fills History with Draftly 2025 installed about 8 months ago, a Draftly 2025 update yesterday and Modelia 2026 failed, and opens History on This month. Task 6's link also sets `trigger=bell`. Task 1 starts on the Access home view (Browse), so first click to Installed products can be observed. All other tasks start on Installed products.

Task 6 link: about 5 seconds after the page loads, a failed install and a restart item appear in the notification bell, and a toast announces the failed install, with a Retry link that retries it.

Open the task 6 link in a fresh tab for each participant. Reloading it starts the 5 second timer again.

## Rebuilding

`index.html` is generated from the design prototype by `scripts/build-test-page.mjs` in the design prototype folder (`node scripts/build-test-page.mjs <outDir>`). It removes the design notes and changelogs, hides the review controls, swaps in placeholder product names, and adds the test start, the bell trigger, the per-task start links and the success layer (`scripts/test-task-layer.js`). Do not edit `index.html` by hand.
