# W06 Assignment Review: Project Volunteering

Student: Markson

Course source: [W06 Additional Feature](https://byui-cse.github.io/cse340-ww-course-v2/week06/assignment.html).

| Requirement | Implementation and evidence |
| --- | --- |
| Database | `project_volunteer` joins `users` and `project` through foreign keys. Its composite primary key permits multiple projects per volunteer and multiple volunteers per project, but only one signup per pair. `src/setup.sql` supports fresh installs and `database/w06-volunteers.sql` upgrades existing databases without reseeding. |
| Model functions | `src/models/volunteers.js` checks membership, retrieves projects for one account, signs up idempotently, and removes only the current account's signup. All IDs are bound parameters. |
| Project details | Guests cannot see volunteer controls. A signed-in visitor sees either a signup button or their current status and a withdrawal button. Protected POST routes validate the project ID and a session token before writing. |
| Dashboard | The dashboard shows the signed-in account's projects with dates, locations, and organizing partners. Each entry links to its details and has a withdrawal button. An empty dashboard links back to the project directory. |
| Code organization | The router applies authentication and form protection, controllers handle feedback and redirects, the model handles SQL, and EJS renders escaped data. Express error handling remains in place. |
| Deployment and professional style | Headless Chrome verified signup and withdrawal at 1280px and 375px without horizontal page overflow. The Week 06 commit skips auto-deployment until the new database table is in place. Hosted verification remains outstanding. |

`npm run verify:w06` passed against disposable PostgreSQL. It covers guest restrictions, session tokens, invalid project IDs, simultaneous duplicate requests, two users on one project, one user on multiple projects, ownership, withdrawals from both pages, a repeatable migration, foreign-key cleanup, and database errors. W03, W04, and W05 regressions passed.

Local browser evidence: [results](evidence/w06/browser-results.json), [project page](evidence/w06/project-volunteering-desktop.png), and [mobile dashboard](evidence/w06/dashboard-volunteers-mobile.png).
