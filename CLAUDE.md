# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

AWS SAM application — a Node.js 24 Lambda that runs daily, reads 30 days of CloudFront `.gz` logs from S3, and writes `visitors.json` + `pages.json` to a static website S3 bucket. EventBridge triggers it at 06:00 UTC.

## Commands

```bash
# Tests
npm test

# Build
sam build

# Deploy (first time — prompts for LogsBucket, LogsPrefix, WebsiteBucket, DistributionId)
sam deploy --guided

# Deploy (subsequent)
sam deploy

# Run locally (requires AWS credentials)
sam local invoke AnalyticsFunction

# Trigger deployed function manually
aws lambda invoke \
  --region eu-west-3 \
  --cli-read-timeout 0 \
  --function-name $(sam list stack-outputs --stack-name daily-statistics --region eu-west-3 --output json | jq -r '.[] | select(.OutputKey=="FunctionName") | .OutputValue') \
  /tmp/lambda-out.json && cat /tmp/lambda-out.json
```

## Architecture

- `src/handler.mjs` — single Lambda entry point (`handler(event, context)`); pure functions (`isBot`, `isPageRequest`, `parseTsvLines`) are exported for testing
- `tests/handler.test.mjs` — Vitest unit tests
- `package.json` — dev dependencies only (Vitest + AWS SDK for local testing); not included in Lambda package (`CodeUri: src/`)
- `template.yaml` — SAM template; defines the function, IAM policies, schedule, and parameters
- `chart-snippet.html` — client-side Chart.js snippet to embed in the Jekyll `about.md` page

## Runtime

- Node.js 24, 512 MB, 600s timeout
- AWS SDK v3 provided by Lambda runtime (no production dependencies)

### Data flow

1. Lambda lists all objects under `LOGS_PREFIX` in `LOGS_BUCKET`, filters by date extracted from filename (`_YYYY-MM-DD-HH_` pattern)
2. Each `.gz` log file is decompressed and parsed as TSV (CloudFront standard log format); the `#Fields:` header line drives column mapping
3. Bots, probes, assets, and non-GET/non-2xx/3xx requests are filtered out
4. Aggregates unique IP+User-Agent pairs per day (`daily_visitors`) and page view counts (`page_views`)
5. Writes `about/data/visitors.json` and `about/data/pages.json` to `WEBSITE_BUCKET`
6. Invalidates those two CloudFront paths

### Output JSON shape

```json
{ "generated": "...", "labels": ["2026-03-22", ...], "values": [42, ...] }
```

## Git workflow

- Commit and push directly on the `main` branch, unless told otherwise.
- Do not create feature branches or open pull requests unless explicitly asked.

## GitHub Actions

- Pin every action in `.github/workflows/*.yml` to a full 40-character commit SHA, with the version as a trailing comment, e.g. `uses: actions/checkout@<sha> # v7.0.1` (Sonar rule githubactions:S7637).
- Never use a tag or branch ref (`@v7`, `@main`) for a new or edited `uses:` line.
- Do not bump action versions on your own. Only update when asked; when updating, resolve the new tag to its commit SHA (`git ls-remote <repo-url> refs/tags/<tag>`, and for annotated tags use the peeled `^{}` SHA), re-pin to that SHA, and update the version comment.