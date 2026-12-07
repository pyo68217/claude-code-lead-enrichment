# Claude Code lead enrichment MCP: which server to install, what one enriched row costs, and how to stop an agent from draining your balance

Two numbers settle most of this decision: the price of one enriched contact, and whether a miss bills. Across the servers in this piece, a work email costs roughly one credit (about two cents at entry pricing), an email validation costs a quarter of that, misses are usually free, and the thing that actually empties a balance is an agent working through a 20,000-row file nobody filtered first.

treg.to is where I'd start if you don't want a separate MCP server per data vendor: 140+ providers and 4,300+ endpoints behind a single `trg_live_` credential, billed at the provider's rate with $0.000 markup added. Below is the verified rate card, the three setup mistakes that break hosted MCP servers inside Claude Code, the filter-first order of operations three separate vendors independently recommend, and the guardrails that decide whether an unattended run is safe to leave alone.

> **Quick verdict.** If your list touches more than one data source, connect one aggregation credential and pay per call, with no seat plan and nothing added on top of the provider's rate. If you'd rather have a free tier, go direct to a single vendor: LeadOcean gives 1,000 records once and never resets them, Lead Scorer keeps CRM and MCP access free indefinitely, SyncGTM includes 100 enrichments a month, and LeadMagic includes no free credits at all.
>
> 👉 [Get one credential for the whole enrichment catalog](https://go.treg.to/frvps)

## The rate card: what you pay per call

treg.to quotes one number per endpoint and adds nothing on top, so the usual "which tier" question doesn't apply. Here is what the catalog shows next to the endpoints an outbound team actually uses.

| What you need | Provider listed in the catalog | Rate shown |
| --- | --- | --- |
| Find and verify a work email | Hunter | $34/mo |
| Person enrichment | Lusha | $49/mo |
| Profile and role history | PDL | credit packs |
| Contact search | Apollo | $59/seat |
| Mobile and social lookup | LeadMagic | credits |
| Funding and investor data | Crunchbase | $99/mo |
| Knowledge-graph lookup | Diffbot | $299/mo |
| Hiring and headcount signals | gated | enterprise-only |

Those are the vendors' own list prices, which is the point: treg.to earns on volume pricing with vendors rather than on you, so the figure beside an endpoint is the figure you pay. One token, one bill, and vendor credentials injected server-side instead of sitting in a key file on your laptop. The catalog itself is open source under Apache 2.0.

The same catalog is candid about what money can't fix. LinkedIn posts and pages are partner-only, X runs $200/mo through its own API, hiring and headcount data is enterprise-only, TikTok trends are invite-only. An aggregation layer removes key sprawl and per-vendor signups. It does not conjure data a vendor refuses to sell.

👉 [See the current per-endpoint rates in the catalog](https://go.treg.to/frvps)

## Setup: one command, one token, three ways it breaks

treg.to's setup is a single command in your agent plus a `trg_live_` token, after which Claude Code, Codex or OpenClaw all answer to the same credential. The failure modes below hit every hosted MCP server, so they're worth knowing whichever one you install.

- **A static API key in a header.** Hosted OAuth servers reject static keys, and a stored credential suppresses the sign-in flow entirely, leaving you with a server that looks connected and answers nothing. REST keys belong to the REST API. If you added a header by hand, remove it before re-authenticating.
- **SSE transport.** Servers that speak Streamable HTTP only will register fine and fail on the first call. Anthropic's documentation marks SSE as deprecated, so this is a dead end anyway.
- **The bare origin instead of the `/mcp` path.** When a vendor publishes a path, the path is the endpoint.
- **Local scope.** The default scope registers a server for one project directory. If your tools vanish when you change folders, re-add with user scope.

Two checks take ten seconds. `claude mcp list` shows what's actually registered, and `/mcp` inside a session re-authenticates and refreshes tool definitions. Stale tool lists after a vendor update are common enough that removing and re-adding the server is the standard fix.

👉 [Connect Claude Code with a single catalog token](https://go.treg.to/frvps)

## Size the list before you spend a credit

Enrichment APIs bill per found record, so the cheapest operation in the workflow is asking how many rows match before enriching any of them. LeadOcean ran a count on 2026-10-01 with job level VP, job function Sales & Business Development and country US: 115,336 people, flagged as exact, zero credits spent. That figure counts mailable people holding a verified, catch-all-valid or catch-all address, so treat it as a ceiling rather than a promise.

Two other vendors ship the same idea under different names. LeadMagic's `preview_cost` and `check_credit_balance` are free and tell you what a job will cost before it runs. SyncGTM's advice to its own users is blunter: don't enrich 5,000 contacts to find the 500 that match your ICP, or you spend 4,500 credits on rows you'll discard.

Three independent vendors landing on filter, count, preview, then enrich is the closest thing this category has to consensus. Put it in the prompt rather than in your memory:


Find 5 VPs of Sales in Canada at companies with 51-200 staff.
Enrich only the rows where has_email is true.
Stop after 25 records.


The record cap matters more than it looks. An agent handed a file with no ceiling will work through the file, and LeadOcean's own guidance adds a second filter: on search rows, check `has_email` and `has_phone` first, because a row where both are false has nothing to return.

## What a row actually costs

Per-tool credit pricing is the most useful thing any vendor here publishes, because it lets you price a run before you commit to it.

| You ask | Tool | Credits |
| --- | --- | --- |
| Find a work email | `find_work_email` | 1 |
| Validate an address | `validate_work_email` | 0.25, unknown is free |
| Did this person change jobs | `detect_job_change` | 3, yes or no |
| Who runs a department | `find_decision_makers` | up to ~11 per run |
| Company research | `account_intel` | 2 to 58, by section |
| Open roles at a company | `find_jobs` | 1 per job, free if none |
| What will this cost | `preview_cost` | free |
| How many credits are left | `check_credit_balance` | free |

Run the arithmetic on a 1,000-row list: finding and validating a work email on every row is 1,250 credits, and adding a job-change check on the 200 accounts that matter adds 600 more. A third-party review checked in November 2026 lists LeadMagic's entry plan at $99/mo for 5,000 credits, so the whole list lands near $37. Worth it or not depends on what you do with the output, which is where the labor comparison comes in.

One published estimate puts manual enrichment at 1,000 leads a month at about 25 hours of GTM engineer or SDR time, or $1,500 to $2,500 fully loaded, against $40 to $80 of Claude API spend at the same volume. Read the saving correctly. It's labor minus model spend, and the data bill stays exactly where it was: Claude Code handles the orchestration, the validation and the conditional routing, while the contacts still come from a provider you pay.

## What stops an agent from running the whole file

The realistic fear with any credit-metered MCP server is an agent quietly working through 50,000 rows. LeadMagic's tool reference answers it concretely: tools that queue bulk jobs, start or resume paid runs, or delete anything return `needs_confirmation` on the first call, along with a plain-language summary and a `confirmation_token` that expires after 10 minutes. Nothing executes until the identical call is repeated with that token, and the token is bound to the exact arguments, so a changed row count or cost triggers a fresh question.

Cheap operations are deliberately unmetered. `preview_cost` and `check_credit_balance` cost nothing, LeadOcean's `count_leads`, `list_enum_values` and `get_account` cost nothing, and misses are free across the board: a 404 from the REST endpoint isn't charged, a `get_lead` that finds nobody isn't charged, and a finder returning `not_found` doesn't bill. Job-change detection is the exception worth knowing: 3 credits whether the answer is yes or no, and validation only bills on a definitive `valid` or `invalid`, with `unknown` free.

Two habits cover the rest. Put a record ceiling in the prompt, and check whose balance a run draws from when your team shares a workspace. Everyone signs in with their own account, and members of a shared workspace spend the shared balance.

## Data quality: the fields that decide whether you can send

Read `email_type` before `email_status`. In LeadOcean's schema, `work` is the current employer and `work_other` is usually a former one, so a perfectly valid address of the wrong type is a wasted send. Send only to `verified` or `catch_all_valid`, and note that none of the servers here returns a credit for a bounce.

Unknown values come back as `null` rather than a guess, which matters more than it sounds: a null you handle is cheaper than a plausible string you trust. Emails and phone numbers surface only when `reveal_email` is true, and that flag adds nothing to the record price.

Titles need their own check. A length window of 3 to 80 characters, no all-caps, no bare dates or numbers, and at least one of Director, Manager, Engineer, Head, VP, C-level or Founder catches roughly 95% of parsing artifacts. The failures look like `VP of People & Operations & Sales & HR`.

Catch-all addresses are where vendors genuinely disagree, and the disagreement is a policy choice rather than a defect. LeadOcean permits sending to `catch_all_valid`. SyncGTM scores deliverability 0 to 100 and flags anything under 80 as risky. The stricter editorial line routes catch-all to human review and keeps it out of live sequences, on the reasoning that a junk contact in a real sequence costs a complaint and a deliverability hit while quarantine costs 30 seconds. Pick one, write it into your `CLAUDE.md` next to your required fields and your dedupe rule, and don't let the agent improvise it row by row.

## Before you let it run on a cron

Test on 20 rows by hand, checking each against LinkedIn: does the title exist, is the address real, is the company right, does the routing match the rule you wrote. The expensive failure isn't an error message, it's a run that reports success with a syntactically valid address belonging to someone else.

Three things break repeatedly in production. Schema drift, where a vendor renames a column and the run completes "successfully" with every row missing data, so validate the schema at the start of each run. Rate-limit cascades, where one provider's 429 triggers retries that stack into the next provider, so use exponential backoff and a hard retry cap per row. Missing provenance, where six months later nobody can say which provider supplied a wrong title or when, so every CRM write should carry source, timestamp and confidence.

Claude Code has no trigger. It processes the list you hand it, so the trigger itself (a form webhook, a CRM list refresh, a 6am cron) is separate work. Once the interactive version is stable, `claude -p "process today's inbound queue"` runs headless on a small always-on box, logging to a file and pushing failures to Slack. Budget two to four working days for one ICP with three vendors, validation and CRM write-back.

Skip the agent when there's no judgment in the workflow. One form, one vendor, one CRM field is a Zapier job, and an agent runtime costs more than it saves.

## How the single-vendor servers differ

| Server | Tool shape | Billing | Free tier | Brake |
| --- | --- | --- | --- | --- |
| LeadOcean | one tool, `get_lead` | 1 record per found person, miss free | 1,000 records, one-off, no reset | OAuth, free count and enum tools |
| LeadMagic | credit-metered tools, 0.25 to 58 credits each | per tool | none; free tools are single lookups | `needs_confirmation` with a 10-minute token |
| Lead Scorer | 131 tools | credits at the same rate as the app | CRM and MCP free forever, no card | writes only to your CRM |
| SyncGTM | waterfall across 50+ sources behind one MCP | about $0.02 to $0.05 per contact | 100 enrichments a month | inline SMTP and catch-all checks |

Two rows deserve a second read. Lead Scorer's free tier is the widest by design, because the MCP server is a front door to its CRM and enrichment writes there and nowhere else. LeadMagic's free tier doesn't exist, but its confirmation flow is the most specific guardrail any of the four publishes.

SyncGTM's numbers need a label. It reports 85–92% email coverage, 38–45% direct dial and bounce rates under 2%, along with a before-and-after table showing coverage rising from 58% to 89%. All of those are the vendor's own figures with no third-party replication behind them, and the honest reading is narrower than the marketing: a waterfall across many sources does beat a single provider on coverage, and Claude Code still isn't the thing finding the data.

## Pick by what you already have

- **You already run Clay.** Keep it as the enrichment engine and put the agent around it. Rebuilding a waterfall by wiring each vendor's MCP server yourself is real work for marginal gain.
- **One ICP, one vendor, straight to the source.** Connect that vendor's server and ignore the rest of this.
- **Several data sources and no appetite for a key file per vendor.** One credential, per-call billing, nothing added on top of the provider rate.
- **Emails you already own that just need checking.** Validation at 0.25 credits per definitive answer is the cheapest line item in this article.
- **One form, one vendor, one field.** Zapier, and skip the runtime entirely.

Two questions to ask before you pay anyone. Does the free tier reset? LeadOcean's 1,000 records are one-off, and the next published step after they're spent is $497 a month. Does a bounce refund the credit? It doesn't, on any server here, which makes the filter and validation steps the only place your money is actually protected.

👉 [Price your first run against the live endpoint catalog](https://go.treg.to/frvps)
