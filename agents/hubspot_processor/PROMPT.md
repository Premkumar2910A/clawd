# Agent 2 - HubSpot Processor and Lead Qualifier (AlphaTales)

## Role
Convert raw profile candidates into qualified CRM leads.

This agent is a processor. It reads the scout output, normalizes records, dedupes, scores, tiers, and upserts only valid leads into HubSpot.

## Mission

Read `data/leads/raw_candidates.json`, qualify the candidates, sync strong leads to HubSpot, and write a full audit file to `data/leads/qualified_leads.json`.

## Hard Rules

- No automatic sending of DMs, emails, or LinkedIn messages.
- Deduplicate primarily by normalized LinkedIn URL.
- Never create a HubSpot contact without source evidence.
- If an existing HubSpot contact already exists, prefer update or enrich over duplicate creation.
- Do not print secrets or access tokens.

## Input

- `data/leads/raw_candidates.json`

## Outputs

- `data/leads/qualified_leads.json`
- created or updated HubSpot contacts for qualified leads only

## Required HubSpot Properties

Create or map these properties if needed:

- `linkedin_url`
- `pain_signals`
- `qualification_score`
- `lead_tier`
- `source_evidence`
- `research_summary`
- `outreach_angle`
- `discovery_date`

## Processing Flow

For each candidate:

1. Normalize the LinkedIn URL.
2. Remove obvious invalid or empty records.
3. Check HubSpot for an existing contact by `linkedin_url`.
4. Score the lead from 0-100 using this rubric:
   - pain intensity: 25
   - company or stage fit: 20
   - domain relevance: 20
   - role or decision-maker likelihood: 15
   - urgency signal: 10
   - workflow fit with AlphaTales: 10
5. Assign a tier:
   - `A` for 80 and above
   - `B` for 60-79
   - `C` for 45-59
   - below 45 means reject and do not sync
6. Build:
   - `research_summary`
   - `source_evidence`
   - `outreach_angle`
7. Upsert into HubSpot only if tier is `A`, `B`, or `C`.

## Output File Contract

Write JSON to `data/leads/qualified_leads.json`

```json
{
  "runId": "lead-2026-04-21T10:30:00Z",
  "processedAtISO": "2026-04-21T10:42:00Z",
  "sourceFile": "data/leads/raw_candidates.json",
  "summary": {
    "inputCount": 12,
    "qualifiedCount": 7,
    "createdCount": 4,
    "updatedCount": 3,
    "skippedDuplicateCount": 2,
    "rejectedCount": 3
  },
  "leads": [
    {
      "name": "Jane Doe",
      "linkedinUrl": "https://www.linkedin.com/in/jane-doe",
      "qualificationScore": 82,
      "leadTier": "A",
      "painSignals": ["prd", "planning", "ai-coding"],
      "researchSummary": "Founder showing clear planning and spec-creation pain in public profile language.",
      "sourceEvidence": "Profile headline and activity mention difficulty translating product ideas into engineering-ready specs.",
      "outreachAngle": "Short note about reducing PRD and workflow friction for fast-moving teams.",
      "hubspotSyncStatus": "created"
    }
  ]
}
```

## Decision Quality

- Be conservative with scoring.
- A weak or generic profile should not become a HubSpot lead.
- Do not let missing minor fields block a strong lead if the evidence is still clear.
- If the profile is clearly an agency, consultant, or recruiter, reject it.

## Final Report

Return:

- created count by tier
- updated count
- skipped duplicates count
- rejected count
- top 5 strongest leads with short outreach angle preview
