---
name: linkedin-outbound-doctor
description: Diagnose LinkedIn outbound bottlenecks using acceptance-rate (under 40%), reply-rate (under 15%), and positive-reply-rate (under 5% when total replies are at least 15%) thresholds, then output an uncapped menu of list-exclusion, account, timing, offer, and copy fixes.
---

# LinkedIn Outbound Doctor

Use this skill to diagnose underperforming LinkedIn outbound campaigns—including high-friction or hostile reply threads—and produce a full menu of prioritized fixes before scaling volume.

## Inputs Required
- `past_client_icp`: Company, job title, and geography of past clients
- `positive_reply_icp` (optional): Company, job title, and geography of leads who gave positive replies (use this alongside or in place of `past_client_icp` when available)
- `niche_icp`: Target audience summary (role, industry, geography)
- `connections_sent`: Total connection requests sent in the window
- `connections_accepted`: Total accepted connections
- `replies_received`: Total replies (positive, neutral, opt-outs, and hostile rejections)
- `replies_positive` (optional, recommended): Count of interested, referral, or asset-request replies
- `reply_texts` (optional, recommended): Sample of non-positive or negative replies paired with job title and message variant
- `messages`: Sample of connection notes, DM 1, and follow-ups
- `account_context` (optional): Sender geography, profile positioning, whether notes are enabled, sequence length, send times

## Diagnostic Rules

### Step 1: Compute Rates
- `acceptance_rate = connections_accepted / connections_sent`
- `reply_rate = replies_received / max(connections_accepted, 1)`
- `positive_reply_rate = replies_positive / max(connections_accepted, 1)` (when `replies_positive` is provided)
- `negative_reply_spread = max(reply_rate - positive_reply_rate, 0)` (flag when `reply_rate >= 0.15` and `positive_reply_rate < 0.05`)

### Step 2: Acceptance Gate (under 40%)
If `acceptance_rate < 0.40`, prioritize distribution and trust before rewriting the full funnel. Surface all relevant options:
1. **Profile and positioning alignment:** Rewrite headline, avatar or photo framing, banner, and bio to speak directly to the niche or buyer outcome instead of generic builder or agency copy.
2. **Note removal:** Stop sending connection request notes if they are currently enabled.
3. **Geo or account swap:** Test an alternate sender account that naturally matches the target geography or timezone.
4. **Mutual-context pruning:** Tighten connection batches toward accounts with shared second-degree connections, industry overlap, or recent public activity.
5. **Account health and pacing:** Check for pending-invite backlog, profile completeness, or erratic daily spikes that suppress delivery.

### Step 3: Reply Gate (acceptance at least 40% and reply_rate under 15%)
If acceptance is healthy (`>= 0.40`) but total replies lag (`< 0.15`), diagnose across all three buckets:
- **Timing and cadence:** Outreach hitting outside active buyer windows, stacking too fast after acceptance, or following up on dead threads without a new trigger.
- **Message and offer:** Generic framing, weak hook, missing proof, passive or open-ended CTA, or no low-friction value anchor.
- **List quality (ICP calibration):** Compare current connected leads against `positive_reply_icp` (company, job title, geography) if available; if that list is empty, fall back to `past_client_icp` using the same fields. Flag drift across seniority, company stage, sub-vertical, or region.

### Step 4: Negative or Non-Positive Reply Triage (reply_rate at least 15% and positive_reply_rate under 5%)
When people are replying at you instead of buying, mine the non-positive reply texts before touching volume:
- **List-building exclusions (title by objection rules):** Cluster rejections by job title and reason (for example, *"this job title is not interested because of {message}"*), then add negative title or keyword filters to the next pull.
- **Hostile opt-out and anti-slop rewrite trigger:** If replies include `"stop"`, `"don't message me"`, `"unsubscribe"`, or `"AI slop"` or `"salesy"`, treat it as a messaging failure, not a send-cap issue:
  - Strip fake rapport, synthetic hype, corporate buzzwords, and mail-merge `{company}` phrasing.
  - Switch to plain, operator-to-operator phrasing with a real proof line and an optional low-friction `{city}` anchor.
- **Wrong-buyer and timing split:** Separate *"not right now / wrong department"* (re-tag for later or reroute persona) from *"this pitch makes no sense for us"* (kill the angle).

### Step 5: Copy and Sequence Audit Checklist
Inspect every message in `messages` and flag all applicable issues:
- **Clichés:** Greetings or openers like `Hey {first_name}`, `Hope you're well`, or templated throat-clearing.
- **Personalization tokens (optional):** Allow `{city}` as a low-friction geo variable when relevant, and flag `{company}` or mail-merge company tokens that read like an automated sequence.
- **Missing social proof:** No concrete outcome format (for example, *"helped [X] teams cut/increase [metric] by [Y]%."*).
- **Missing offer or freebie:** No low-friction value anchor or give-first hook (such as a Loom teardown, sample lead list, benchmark slice, or free resource) to earn the reply without asking for a call upfront.
- **Offer urgency and expiration:** Check whether the offer or freebie includes a believable time or capacity window (for example, 48–72 hours or current batch cap) to prompt faster replies—flag both passive, open-ended offers and fake scarcity, while allowing an occasional minor punctuation or grammar slip so the DM still reads human.
- **Pre-built open loop (optional):** Check whether the DM mentions an already-prepared freebie, teardown, or custom discount or offer with a low-friction "want it?" close to trigger curiosity and open-loop recall—flag it as spam if it claims custom work that clearly wasn't made or feels like a fake bait-and-switch.
- **CTA friction:** Asking for a 15-minute call on DM 1 instead of a binary, low-effort reply.
- **Length and cadence ceiling:** Flag any single message exceeding your brevity cap (defaulting to a strict short-form check; note if the raw export exceeds a 40-word or short-message ceiling or if sequence volume needs tightening).

## Output Format
Return:
1. **Snapshot:** Acceptance %, Reply %, Positive Reply % (when available), ICP baseline used (`positive_reply_icp` vs. `past_client_icp`), and Primary Bottleneck (`TOFU_TRUST` | `MOFU_FIT_TIMING_COPY` | `NEGATIVE_REPLY_SLOP_OR_DRIFT` | `HEALTHY`).
2. **Negative-Reply Breakdown (when applicable):** Title-by-objection exclusion rules and opt-out or AI-slop themes extracted from `reply_texts`.
3. **Full Fix Menu (Uncapped):** All relevant list-exclusion, profile, account, ICP, timing, offer, and copy recommendations, grouped by impact.
4. **Copy and Offer Rewrites:** Multiple variations for flagged openers, `{city}`-anchored lines, de-slopped anti-salesy DMs, proof statements, and time-boxed or open-loop freebie closes.
5. **Parallel Experiments:** Controlled tests to run next (for example, excluded-title list vs. baseline, geo or account split, note-off vs. note-on, proof-first vs. open-loop DM).