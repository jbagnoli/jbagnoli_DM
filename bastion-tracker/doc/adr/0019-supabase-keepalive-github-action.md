# 0019. A scheduled job pings the public API

- Status: Accepted
- Date: 2026-11-29

## Context

The free Supabase project warned that it was inactive. SQL checks through the management API succeeded, and those checks may not count as project activity.

## Decision

For about two weeks, a free GitHub Actions job calls the public API twice a week, on Monday and Thursday. It uses the publishable browser key already in the site, reads one row from two tables, and checks Auth health. A refused read is still a success, because the request reached the project. The job fails only when the project cannot be reached or is paused. The existing management-API ping continues alongside it. The job does not deploy the site and does not use a secret key.

## Consequences

Revisit the trial after about two weeks. GitHub turns a schedule off after 60 days without other repository activity. No database migration is required.
