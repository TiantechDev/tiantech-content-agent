# Weekly Mini Guide — Operational Runbook

## Preflight
- Read `AGENTS.md`, the master specification and this runbook.
- Confirm repository `tiantechorg/tiantech-content-agent`, branch `main`.
- Read `queue/current.json`, recent commits, published history and recent drafts.
- Check the existing Actions workflows; do not change their triggers casually.
- Confirm no duplicate topic ID or already-published payload exists.

## Build
1. Choose a new topic with a concrete B2B operational problem.
2. Write 5–7 evidence-based YES/NO checks.
3. Define three exhaustive, non-overlapping Low/Medium/High ranges.
4. Write exactly three practical improvement actions and an expert assessment.
5. Produce the 700–1100-word Turkish Blogger draft.
6. Produce Turkish personal LinkedIn copy (900–1400 target, 1700 max, four topic hashtags).
7. Produce English company LinkedIn copy (850–1200 target, 1400 max, exactly the two brand hashtags and two topic hashtags).
8. Programmatically validate all counts, tags and scoring.

## Image
- Define 2–4 topic motifs and one-sentence art direction.
- Produce an original 1200×627 image in the approved palette.
- Avoid generic or simplistic visuals.
- Add source under `images/source/` or binary at `images/`.
- If source conversion is used, wait for `prepare-image-assets.yml` to finish.
- Inspect the actual PNG; verify dimensions, decode, relevance, detail, branding and mobile crop.
- Verify the public raw URL returns byte-for-byte identical PNG content.
- If any check fails, fix or stop at REVIEW_REQUIRED.

## Publish
- Fetch the latest queue blob SHA immediately before update.
- Ensure all required fields are present and forbidden Dropbox fields absent.
- Set status to READY_FOR_MAKE only after every gate passes.
- Commit exactly `Publish weekly guide: <topic_id>`.
- Do not call Make directly.
- The publishing workflow sends one HTTP request only; automatic retries are intentionally disabled.
- The request includes `Idempotency-Key: <topic_id>`. This header is a deduplication key only if the Make scenario explicitly enforces it.
- Before enabling publication, configure Make to atomically check/store the key in a Data Store (or equivalent durable store) before creating LinkedIn posts. If the key already exists, stop the scenario without posting. Store the key before downstream actions to prevent concurrent duplicate runs.
- Do not treat GitHub concurrency as durable deduplication; it only prevents overlapping runs.
- Manual workflow dispatch requires `confirm_publish=true`. Leave it false for inspection or tests.
- Inspect the resulting publish workflow run and each step.
- A successful webhook response confirms the runner sent the payload; it does not prove LinkedIn posted successfully.
- Check downstream publication when accessible. If unavailable, report “GitHub triggered, downstream unverified.”
- Never retry after timeout or ambiguous webhook response until Make's Data Store and LinkedIn history have been checked.

## Recovery
- **Image workflow failed:** inspect job logs, fix the source or renderer, and rerun only the image preparation path. Do not update the queue until the PNG passes.
- **Queue validation failed:** correct schema/count/path issues and re-fetch the queue SHA before updating.
- **Webhook failed or timed out:** assume Make may have received the request. Check its Data Store and execution history before any retry.
- **LinkedIn status unknown:** do not resend. Mark downstream unverified and investigate.
- **Duplicate risk:** stop; never use a blind retry.
- **One weekly failure:** keep the schedule enabled.

## Evidence to retain in the report
Topic ID, content counts, image path/dimensions/raw URL byte comparison, commit SHA, Actions run URL and step results, Make idempotency record, webhook outcome, downstream publication evidence, and explicit unverified items.
