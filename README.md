# Grant Eligibility Matching & Application Pre-Filler (n8n)

An n8n system that finds funding opportunities, reads the eligibility rules (including those buried in attached PDFs), scores each one against an organisation's profile, drafts a first-pass proposal, and emails a ranked shortlist.

> **Context:** Group capstone project from the TechCrush AI Automation bootcamp, built for a **simulated client**: G12 Community Health Initiative (G12-CHI), a fictional Nigerian health NGO. **My role: Technical Team Lead & Lead Developer; I led the technical design and primarily built the n8n implementation.** The profile and scenarios are illustrative, not a real client engagement.

## The problem
Small NGOs lose a lot of time to grants they can't win: funding is scattered across portals, key criteria sit inside 20+ page PDFs, and some calls are restricted to US 501(c)(3) entities or to organisations with much larger budgets. Proposal boilerplate also gets rewritten again and again.

## What the workflow does
1. **Ingest** opportunities from several sources on a schedule.
2. **Deep-scrape** the page, and if an attached guidelines PDF is detected, scrape that too (Firecrawl).
3. **Extract** a fixed set of eligibility fields with an LLM information extractor at temperature 0 to limit hallucination.
4. **Score** the opportunity against the organisation profile on a 100-point model, with hard-fail rules.
5. **Draft** a six-section proposal in Google Docs, with instructions not to invent facts.
6. **Digest**: loop through results and email a shortlist with match scores, status tags and urgency flags.
7. **Alert**: failures are caught by a separate error-handler workflow and posted to Slack.

## Scoring model

| Component | Weight |
|---|---|
| Mission / programme alignment | 30 |
| Geographic eligibility | 20 |
| Organisation-type eligibility | 20 |
| Grant-size compatibility | 15 |
| Relevant experience | 10 |
| Deadline feasibility | 5 |

**Tiers:** 80–100 Strong Match · 60–79 Review Required · below 60 Low Match.
**Hard-fail (score = 0):** requires US 501(c)(3) with no equivalent, for-profit/government-only, geography excludes the organisation, individual fellowships, multi-decade history requirement, turnover requirement far above the organisation's budget, or capital-only campaigns.

## What's in this repo
```
workflows/
  multi-grant-matching-workflow.json        # main multi-grant pipeline (36 nodes)
  grant-eligibility-matching-workflow.json  # single-source scoring variant (25 nodes)
  error-handler-slack-workflow.json         # error trigger -> Slack alert
test_workflow.js                            # scenario-based test harness
```

## Setup
1. Import the workflow JSON files into n8n.
2. Create your own credentials: LLM provider (OpenAI or Gemini), Firecrawl, Google Docs/Gmail, Slack. **No keys are included in this repo.**
3. Replace the placeholder values (`FIRECRAWL_API_KEY_PLACEHOLDER`, Slack webhook, example emails) with your own.
4. Set the error-handler workflow as the error workflow for the main pipeline.

## Testing
`test_workflow.js` runs scenario cases through the scoring logic: strong match, wrong geography, budget above threshold, non-aligned sector, micro-grant, expired deadline, review-tier grant, and disqualified entity type, among others.

```bash
node test_workflow.js
```

## Tech
n8n · LangChain information extractor · OpenAI GPT-4o / Google Gemini · Firecrawl · Google Docs · Gmail · Slack
