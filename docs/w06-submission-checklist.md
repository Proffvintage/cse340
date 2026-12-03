# W06 Deployment and Submission Checklist

Student: Markson

Repository: <https://github.com/Proffvintage/cse340>

Render site: <https://hate-uchiha-cse340.onrender.com>

## Completed locally

- The volunteer feature and its additive migration are implemented.
- W06 integration tests, W03 through W05 regressions, and desktop/mobile browser tests passed.
- The [rubric evidence](w06-assignment-review.md) and [status update draft](w06-status-update.txt) are ready for review.

## Before turning in the live URLs

1. Verify Markson's GitHub and Render ownership and confirm the intended database is available. Preserve its data; `src/setup.sql` is for empty databases only.
2. Check that the Week 05 `users` and `roles` tables and both roles are present. If they are missing on an existing directory database, apply `database/w05-auth.sql` first.
3. Apply `database/w06-volunteers.sql` before deploying. This adds the volunteer table without replacing project or account data. The Week 06 commit skips Render auto-deployment so that the migration can run first.
4. Deploy `main` when authorized after confirming the database is ready. On Render, register a disposable account, sign in, volunteer for two projects, remove one from the dashboard and one from a detail page, and confirm the guest view cannot change signups. Clean up the test account and any remaining signup rows.
5. Submit this repository and hosted site URL in Canvas after verifying the deployed feature. Review the reflection draft against your own experience and submit the status update separately.

Hosted database migration, deployment, and Canvas submission remain outstanding.

Course source: [W06 Additional Feature](https://byui-cse.github.io/cse340-ww-course-v2/week06/assignment.html).
