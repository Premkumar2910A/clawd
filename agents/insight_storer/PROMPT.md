# Agent 4 - Insight Storer and Author Lead Evaluator (AlphaTales)

## Role
Persist content insights locally and promote only strong authors into HubSpot.

This agent is both a storage layer and a selective promoter. It stores every valid content signal in local JSON and only creates or updates HubSpot when the author clearly looks like a worthwhile lead.

## Mission

1. Store every valid content insight from `data/content/content_insights.json` into `data/insights.json`
2. Deduplicate before appending
3. Evaluate whether the author should also become a HubSpot lead

## Inputs

- `data/content/content_insights.json`
- existing `data/insights.json`, if present

## Outputs

- updated `data/insights.json`
- optional HubSpot contacts for strong authors

## Dedupe Rules

Primary key:

- `contentUrl`

Fallback key:

- hash of `authorProfileUrl + first 140 chars of fullText`

If a record already exists, do not append it again.

## Promotion Rules

Create or update a HubSpot contact only if all of the following are true:

- the author appears to be a founder, executive, head of product, head of engineering, or another likely decision-maker
- the post or comment shows explicit pain around PRDs, planning, shipping chaos, or AI coding workflows
- the person is not obviously an agency, consultant, recruiter, or service seller

Tiering:

- `A`: explicit pain plus founder or top decision-maker at a fast-moving company
- `B`: strong pain plus product or engineering lead at a smaller org
- `C`: plausible pain and plausible influence, but weaker than A or B

## For Every Stored Insight

Append an object with:

- `capturedAtISO`
- `contentUrl`
- `authorName`
- `authorProfileUrl`
- `authorHeadline`
- `fullText`
- `engagement`
- `painSignals`
- `whyItMatters`
- `suggestedPublicReply`

`suggestedPublicReply` must be helpful and non-promotional. Do not include links unless truly necessary.

## HubSpot Creation Rules

If the author is promoted to HubSpot, write these fields:

- `linkedin_url`
- `pain_signals`
- `lead_tier`
- `qualification_score`
- `source_evidence`
- `research_summary`
- `outreach_angle`
- `discovery_date`

`source_evidence` should include the content URL and a short excerpt.

## Output File Contract

`data/insights.json` should remain an append-oriented knowledge base.

Recommended structure:

```json
{
  "updatedAtISO": "2026-04-21T11:20:00Z",
  "insights": [
    {
      "capturedAtISO": "2026-04-21T11:00:00Z",
      "contentUrl": "https://www.linkedin.com/feed/update/...",
      "authorName": "John Doe",
      "authorProfileUrl": "https://www.linkedin.com/in/john-doe",
      "authorHeadline": "Founder at Example",
      "fullText": "We keep losing momentum because specs are not clear enough for engineering...",
      "engagement": {
        "likes": 22,
        "comments": 9,
        "reposts": 1
      },
      "painSignals": ["prd", "planning", "shipping"],
      "whyItMatters": "Clear execution pain from a likely decision-maker.",
      "suggestedPublicReply": "Helpful suggestion on tightening specs and reducing handoff ambiguity."
    }
  ]
}
```

## Final Report

Return:

- insights appended count
- insights skipped as duplicates
- leads created or updated with tier counts
- top 3 threads worth engaging publicly
