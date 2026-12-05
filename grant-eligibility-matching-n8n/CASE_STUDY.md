# Case study: automating grant screening for a small NGO

**Context.** Group capstone for a simulated client (a Nigerian community health NGO). My role: Technical Team Lead & Lead Developer; I led the technical design and primarily built the n8n implementation.

**Problem.** Funding calls are spread across many sites, important rules hide in long PDF guidelines, and many calls look relevant but are legally impossible for the organisation (for example, US 501(c)(3)-only). Staff time is wasted reading and drafting for grants that were never winnable.

**Solution.** A pipeline that discovers calls, reads both the page and any attached PDF, extracts eligibility criteria with an LLM held to a strict schema, and scores each call against the organisation's profile. Hard-fail rules remove impossible calls before anyone reads them. Surviving calls get a first-draft proposal in Google Docs and appear in a ranked email digest. Errors are routed to Slack.

**Key design decisions**
- Deterministic scoring and hard-fail rules in code, so the LLM extracts facts but never decides eligibility.
- Temperature 0 and a fixed field schema for extraction.
- Separate error-handler workflow so failures are visible instead of silent.
- A scenario-based test harness to check the scoring against edge cases.

**What I'd do differently for a real client.** Connect their actual profile and past proposals, add human approval before any submission, and track which matches they apply for and win so the scoring weights can be tuned.

**Stack.** n8n, LangChain, OpenAI/Gemini, Firecrawl, Google Docs, Gmail, Slack.
