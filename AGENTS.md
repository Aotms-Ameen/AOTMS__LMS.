# Learning management system

Applies to `Aotms-Ameen/AOTMS__LMS.`.

## Working agreements

- Read existing project instructions and inspect the relevant code before editing. Follow the local lockfile and current package scripts.
- Work on a separate branch. Preserve unrelated work. Keep live sends, deployments and production data changes outside routine testing.
- Use synthetic data. Keep keys, credentials, private exports and personal records out of commits and logs.
- Report what changed in plain English, which checks passed and what remains unverified.

## Project guidance

Preserve the separation between course enrolment, student access and staff administration. Use a fictitious student and a sample course. Check that progress survives logout and that absent enrolment is handled clearly. Keep student files and course recordings out of the repository.

## Verification

The Vite app is in `Frontend/`. Run its lint, test (Vitest) and build scripts for relevant changes. The API lives in `Backend/`. Its test script is a placeholder that exits with an error. Use a focused local check for changed routes and report missing coverage.
