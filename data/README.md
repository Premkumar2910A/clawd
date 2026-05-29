# AlphaTales Local Data Store

This folder is the JSON audit layer for the AlphaTales pipeline.

## Canonical Files

- `data/leads/raw_candidates.json`
  Raw profile candidates collected by the LinkedIn profile scout.

- `data/leads/qualified_leads.json`
  Processed lead decisions and HubSpot sync outcomes.

- `data/content/content_insights.json`
  Raw posts and comments collected by the content scout.

- `data/insights.json`
  Deduped, append-oriented knowledge base of content insights.

## Storage Rules

- Keep raw collection separate from qualified CRM output.
- Prefer append or replace-at-file-level patterns that are easy to audit.
- Include timestamps such as `capturedAtISO`, `processedAtISO`, or `updatedAtISO`.
- Include a `runId` on scout and processor outputs whenever possible.
- Never store secrets here.

## Purpose Of Each Layer

- `raw_candidates.json` answers: what did we find?
- `qualified_leads.json` answers: what did we decide and sync?
- `content_insights.json` answers: what did the market say this run?
- `insights.json` answers: what durable market memory do we want to keep?

Secrets such as the HubSpot access token must not be stored in this folder.
