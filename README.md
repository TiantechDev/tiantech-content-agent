# TIANTECH Content Agent

Weekly original TIANTECH mini-guide publishing bridge.

## Purpose
Every Thursday the agent creates one original practical self-assessment topic and a complete publication package built around:

**Kendi durumunu kontrol et, puanla ve şu üç adımı uygula.**

This workflow is not a news/RSS workflow.

## Flow
GitHub Copilot content agent -> `queue/current.json` -> GitHub Actions -> Make webhook -> LinkedIn Personal + TIANTECH Company -> publication verification/archive.

Blogger content remains in the payload for future use; Blogger publishing is currently disabled.

## Required GitHub Actions secret
Repository secret: `MAKE_WEBHOOK_URL`

Path: Settings -> Secrets and variables -> Actions -> New repository secret.

## Queue contract
The publication agent updates `queue/current.json` only when the package is complete and publishable.

Required publication state: `"status": "READY_FOR_MAKE"`.

The publishing workflow validates:
- `topic_id` and `topic`
- `personal_linkedin_text` and `company_linkedin_text`
- `image_github_path`, matching `image_filename`, and `image_alt_text`
- local PNG signature and 1200×627 dimensions
- byte-for-byte equality with the public raw GitHub asset
- at least one publish flag set to true

If validation fails, the webhook is not called.

## Publishing safety
- The publishing workflow sends one HTTP request and has no automatic retry. A timeout is ambiguous; inspect Make before retrying.
- The request includes `Idempotency-Key: <topic_id>`. Make must enforce this using a durable Data Store or equivalent atomic deduplication before LinkedIn actions. A header alone does not prevent duplicates.
- GitHub Actions concurrency prevents overlapping runs, not repeated publication over time.
- Manual workflow dispatch requires explicit `confirm_publish=true`.
- A successful webhook response does not prove that LinkedIn published. Verify downstream results separately.
- Do not publish Blogger automatically.

## Publishing rules
- Personal LinkedIn: Turkish expert/practitioner post.
- TIANTECH Company LinkedIn: English B2B post.
- Personal post: exactly 4 topic hashtags, no TIANTECH hashtags.
- Company post: exactly 4 hashtags; always #TIANTECH and #TIANTECHINOVASYON plus 2 topic hashtags.
- Checklist: 5–7 YES/NO controls.
- YES = 1 point.
- Exactly 3 score levels: Low / Medium / High.
- Exactly 3 improvement actions.
- The content is a practical self-assessment, not an audit, certification or compliance determination.
- Do not fabricate statistics, CVEs, laws, framework clauses, ROI or breach data.

## Visual rules
The payload image must be a downloadable HTTPS PNG that Make can retrieve without interactive authentication. The publication visual used by LinkedIn must be byte-identical to the reviewed PNG.

Preferred composition: 1200×627 / 1.91:1.

Use the TIANTECH palette:
- #0047AB
- #FF8C42
- #F5F6FA
- #FFFFFF
- #0B1220

Avoid logos, text overlays, fake UI, hacker hoodies, Matrix code, giant locks/shields, sci-fi robots and generic glowing AI brains.

## Generate an image with Copilot
Select the **TIANTECH Image Generator** agent and provide the approved mini-guide or its topic. It creates a topic-specific SVG under `images/source/`; the image-preparation workflow renders it to a 1200×627 PNG after the source reaches `main`. Review the actual PNG before using it in a publication package. This image agent creates assets only; it does not update the queue or publish content.
