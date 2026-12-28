# LinkedIn Outbound Doctor

> As more of outbound gets automated, the one thing I believe keeps GTM engineers and campaign operators relevant is the eye to read metrics and apply judgment, making every campaign stronger than the last. After running outbound across 15 companies in disparate industries, this is my attempt to democratize the judgment honed over that time.

Diagnostic skill for LinkedIn outbound campaigns (`SKILL.md`). Evaluates acceptance rate (under 40%), reply rate (under 15%), and positive reply rate (under 5% when total replies are at least 15%), then returns an uncapped menu of list-exclusion, account, timing, offer, and copy fixes.

## Usage
- **Skill / Plugin upload:** Download or upload [`SKILL.md`](./SKILL.md) directly into supported skill/plugin uploaders. It is especially effective attached in an LLM environment that also connects to your LinkedIn outbound tool's MCP server so it can pull live campaign numbers and message history directly.
- **Inputs:** Campaign metrics (`connections_sent`, `connections_accepted`, `replies_received`, optional `replies_positive`), ICP baselines (`positive_reply_icp`, `past_client_icp`, `niche_icp`), optional `reply_texts`, and `messages`.

## License
MIT — see [`LICENSE`](./LICENSE).
