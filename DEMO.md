# Polling and reassessment demo

This demo shows a repository commit changing the indexed evidence and producing a new assessment for the same job posting.

## Before the demo

1. Configure `backend/.env` with the required Supabase, GitHub, and Groq settings from `backend/.env.example`.
2. Start the API from `backend/` with `npm run dev`.
3. In the UI at `http://localhost:3000/app/`, submit a job posting, ingest your test repository, and run an assessment. Save the posting ID and repository owner/name; polling reassesses only posting/repository pairs that already have an assessment.

## Show the update loop

1. Make and push a small commit to the test repository's tracked branch. A useful demo edit is adding a small implementation or test that provides evidence for one of the posting's requirements.
2. From `backend/`, run `npm run poll -- <owner> <repo> [branch]`.
3. The poll result reports the old and new commit SHAs, incremental file/chunk counts, and each reassessment's status and assessment ID. The new assessment is stored against the new commit SHA; the earlier assessment remains available as the before snapshot.
4. In the UI, run the assessment with the same posting ID and repository. It loads the assessment saved by polling for the current commit, so you can compare the new evidence with the original result.

The API server polls immediately on startup and every five minutes by default. Keep it running during the demo; set `POLL_INTERVAL_SECONDS` to change the interval or `ENABLE_POLLING=false` to disable automatic polling. Manual polling also works through `POST /api/polling/run` when `POLLING_SECRET` is configured.
