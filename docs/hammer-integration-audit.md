# Hammer Spec Kit integration audit and adoption plan

Status: review-only proposal; no deployment, paid upgrade, or runtime configuration changed.

## Verified facts (2026-11-10)
- Vercel project `spec-kit` is linked to `n00b-bot-rgb/spec-kit`.
- Failed Vercel Git deployment used branch `feat/research-dashboard-osint-pipeline`, commit `5157dd93c88c29871371a43e293527357eb328c7`.
- Vercel reports `PYTHON_ENTRYPOINT_NOT_FOUND`: it cannot find a Python web entry point.
- This repository's `pyproject.toml` declares the CLI `specify = specify_cli:main`, not a Vercel web app.
- The fork README identifies `real-work/` as an existing Claude integration workspace.

## Recommendation
Do not deploy this CLI repository as a Vercel application. Use Spec Kit locally or in GitHub development workflows to specify and review the Hammer portal and OSINT Navigator adapter. Keep the portal web application in its own verified repository/project. Do not change Vercel settings until its intended role and project ownership are reviewed.

## Pilot workflow
1. Audit `real-work/` and installed Spec Kit extensions before modifying the workspace.
2. Draft portal and Navigator requirements with a privacy-first constitution: no secrets, no private case data in Navigator queries, role-scoped catalog, local encrypted SlippTripp processing.
3. Produce specs, plans, tasks, and synthetic acceptance tests in the actual portal repository once identified.
4. Use existing `n00b-bot-rgb/osint-pipeline` draft PR #100 as the integration boundary document; do not enable Firecrawl or Apify automatically.
5. Verify local Python >=3.11 and `uv` availability before installing `specify-cli`; no unverified local installation claims.
6. Run tests and inspect GitHub Actions checks; merge only after review and successful CI.

## Vercel disposition
- Preserve current project for investigation; no redeploy of the CLI.
- Decide later whether to archive/disconnect the mistaken Vercel deployment after checking references and dependencies.
- Do not change billing, framework, Git integration, or production aliases without review.
