# Festival Management Platform — Phase 1

This folder contains the new multi-institution platform preview.

## Safety
- The existing Campus Arts Fest website remains at the repository root.
- This work is on the `festival-platform-phase1` branch, not `main`.
- No existing festival data, Google Sheets data, Apps Script endpoint, or current website files are changed.
- No Supabase keys or secrets are stored in this repository.

## Current status
- Responsive platform shell and initial PWA manifest added.
- This is a visual preview only; authentication, database, tenant isolation, package enforcement and live data are not connected yet.

## Next steps
1. Create the Supabase project.
2. Confirm the permanent platform name (the current title is a working title).
3. Implement the database schema, Row Level Security and authentication.
4. Add college registration, staff invitations and platform-owner controls.
5. Add package entitlements and the manually activated 70-day access period.

For a Cloudflare Pages preview, use this repository, branch `festival-platform-phase1`, and build output directory `platform`. No production deployment should be made until the backend and security policies have been tested.