# 0020. Stop the Supabase keepalive

- Status: Accepted
- Date: 2026-12-12

## Context

On 12 December 2026 Supabase still sent an inactivity warning for the free project, even though the twice-weekly keepalive in 0019 had been running. Those public API calls did not stop the warning.

## Decision

This supersedes 0019. Stop every keepalive, including the GitHub Actions job and the management-API ping. When the free project pauses, resume it by hand in the Supabase dashboard.

## Consequences

The scheduled workflow is removed. Nothing in the tracker or the database changes. The site still uses the same project when it is running.
