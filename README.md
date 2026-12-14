# Install and manage products: design prototype

A clickable design prototype used for an unmoderated usability test. Nothing is installed, and all data is simulated. Product names and versions are placeholders.

## Links

Replace `<site>` with the GitHub Pages address of this repo.

| Use | Link |
| --- | --- |
| Start of the test (tasks 1 to 5, 7, 8) | `<site>/` |
| Task 6, notice and handle a problem | `<site>/?trigger=bell` |

Task 6 link: about 20 seconds after the page loads, a failed install and a restart item appear in the notification bell. There is no pop-up, so participants have to notice the badge.

Open the task 6 link in a fresh tab for each participant. Reloading it starts the 20 second timer again.

## Rebuilding

`index.html` is generated from the design prototype by a build script that removes the design notes and changelogs, hides the review controls and adds the test start and bell trigger. Do not edit it by hand.
