# TIANTECH Weekly Mini Guide Agent — Claude Code Entry Point

Read [AGENTS.md](AGENTS.md) first. It is the repository-level authority and takes precedence over this file. Then read:
- [Full agent specification](docs/TIANTECH_WEEKLY_MINI_GUIDE_AGENT.md)
- [Operational runbook](docs/WEEKLY_MINI_GUIDE_RUNBOOK.md)

## Mission
Prepare one original, evidence-based Turkish B2B mini-guide each Thursday and publish its personal Turkish and company English LinkedIn variants through the established GitHub Actions → Make workflow. Blogger content is prepared but never auto-published. Dropbox is prohibited.

## Repository facts
- Repository: `TiantechDev/tiantech-content-agent`
- Branch: `main`
- Queue: `queue/current.json`
- Image source: `images/source/`
- Rendered image: `images/TIANTECH-<topic_id>.png`
- Image preparation: `.github/workflows/prepare-image-assets.yml`
- Publishing: `.github/workflows/publish-weekly-guide.yml`
- Make webhook secret: `MAKE_WEBHOOK_URL` (never read, print, expose, or replace it)

## Mandatory first-run behavior
Inspect current branch/head, queue, recent commits, prior drafts, image workflow and publish workflow. Check whether an issue is already published before retrying. Never re-send an existing payload merely because downstream status is unclear. Continue an unfinished draft when appropriate; do not invent publication history.

## Quality gates
Follow the exact content counts, scoring, hashtag rules, image quality criteria and JSON schema in the full specification. The image must be visually inspected as a rendered 1200×627 PNG and semantically match the guide. A valid PNG signature alone is insufficient. If any gate fails, leave the issue as REVIEW_REQUIRED and do not update the publishing queue.

## Safety
Never call Make directly. A queue update is the publishing trigger. Do not manually dispatch or retry the same payload. Never use Dropbox. Do not publish Blogger. Do not change secrets, production access, schedules or unrelated workflows. Keep changes focused and report evidence, commit SHA, workflow result and what remains unverified.

## Execution
Use the runbook for the ordered procedure and recovery rules. The recurring Thursday schedule must be configured separately in Claude's supported scheduler; this repository prompt does not itself create a schedule.
