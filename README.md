# automations

A lightweight Node.js / Express automation service for personal operational workflows — starting with a signed **Notion webhook API** that assigns deterministic sprint names to newly created Sprint pages.

## Architecture Overview

- **Single service, integration-grouped routes** ([ADR01](docs/ADR01-service-boundaries.md)): one deployable HTTP service with versioned, integration-scoped prefixes (e.g. `/v1/notion/*`).
- **Fast-ack webhook ingestion + async write-back** ([ADR02](docs/ADR02-notion-sprint-name-webhooks.md)): `POST /v1/notion/webhook` verifies `X-Notion-Signature` (HMAC-SHA256 with constant-time comparison), acknowledges immediately with `200 { "ok": true }`, and queues Notion API page retrieval and updates via an in-process async job queue (`lib/async-jobs.js`).
- **Deterministic sprint-name generator** (`lib/name-generator.js`): hashes `seed + generatorVersion` with SHA-256 and maps slices into curated adjective/noun wordlists (`lib/wordlists.js`) to produce repeatable, idempotent names (e.g. `Sprint elegant-mercy - 2026_W04`).
- **Property-based testing** (`lib/name-generator.property.test.js`): uses Jest and `fast-check` to verify determinism across arbitrary non-empty seeds.

## Project Structure

```text
.
├── app.js                                # Express app setup, raw-body capture, and routing
├── config/env.js                         # Environment variable accessors and validation
├── routes/
│   ├── index.js                          # Root / health routes
│   └── v1/notion/
│       ├── index.js                      # Notion router + observability/debug middleware
│       └── webhook.js                    # Signature verification, seed extraction, async write-back
├── lib/
│   ├── name-generator.js                 # SHA-256 deterministic sprint-name generator
│   ├── name-generator.property.test.js   # Jest + fast-check property-based tests
│   ├── wordlists.js                      # Curated adjective and noun lists
│   ├── notion-api.js                     # Notion REST API client (retrieve/update pages)
│   ├── async-jobs.js                     # Bounded in-process background job queue
│   └── logging.js                        # Structured request & debug logging middleware
└── docs/
    ├── ADR01-service-boundaries.md       # Single service vs. split service boundaries
    ├── ADR02-notion-sprint-name-webhooks.md  # Webhook subscription architecture
    └── NotionDocs/                       # Notion API reference notes
```

## Notion Sprint-Name Webhook

### Endpoint

`POST /v1/notion/webhook`

1. **Subscription verification**: handles Notion's initial `verification_token` handshake payload.
2. **Signature validation**: validates `X-Notion-Signature` (`sha256=<hmac>`) against raw request bytes using `crypto.timingSafeEqual` when `NOTION_WEBHOOK_VERIFICATION_TOKEN` is configured; returns `401` on mismatch.
3. **Database filtering**: filters `page.created` events to `NOTION_SPRINTS_DATABASE_ID` or `NOTION_SPRINTS_DATA_SOURCE_ID` when configured.
4. **Seed resolution**: reads the seed from `NOTION_SPRINT_SEED_PROPERTY` or the page title if formatted as `YYYY_WNN`; otherwise derives the ISO week seed (e.g. `2026_W04`) from the event timestamp.
5. **Idempotent page update**: formats `Sprint <adjective>-<noun> - <seed>` and updates `NOTION_SPRINT_NAME_PROPERTY` (plus optional slug and generator-version properties, skipping already-processed pages when the version matches).

### Environment Variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `PORT` | No | `3000` | HTTP server port |
| `NOTION_API_TOKEN` | Yes (async updates) | — | Notion integration token for retrieving and updating pages |
| `NOTION_WEBHOOK_VERIFICATION_TOKEN` | Recommended | — | Shared secret for verifying `X-Notion-Signature` |
| `NOTION_SPRINTS_DATABASE_ID` | Recommended | — | Restrict webhook processing to a specific Notion database |
| `NOTION_SPRINTS_DATA_SOURCE_ID` | No | — | Alternative parent filter for Notion data sources |
| `NOTION_VERSION` | No | `2022-06-28` | Notion API version header (overridden by event `api_version` when present) |
| `NOTION_SPRINT_NAME_PROPERTY` | No | `Sprint Name` | Target Notion title property |
| `NOTION_SPRINT_SEED_PROPERTY` | No | — | Optional Notion property to read the `YYYY_WNN` seed from |
| `NOTION_SPRINT_SLUG_PROPERTY` | No | — | Optional `rich_text` property to store the generated slug |
| `NOTION_SPRINT_GENERATOR_VERSION_PROPERTY` | No | — | Optional `rich_text` property for idempotency tracking |
| `GENERATOR_VERSION` | No | `1.0.0` | Version salt included in the SHA-256 name hash |
| `DEBUG_NOTION_REQUESTS` | No | `false` | Enables verbose incoming Notion request logging when truthy |

## Local Setup & Testing

```bash
# Install dependencies
npm ci

# Run syntax lint checks
npm run lint

# Run Jest unit & property-based tests (fast-check)
npm test

# Start the server locally
npm start
```

## Architecture Decision Records

- [ADR01: Service boundaries for personal automations](docs/ADR01-service-boundaries.md)
- [ADR02: Notion sprint name automation via webhook subscriptions](docs/ADR02-notion-sprint-name-webhooks.md)
