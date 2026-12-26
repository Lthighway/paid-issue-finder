# Paid Issue Finder Report

Query: "bounty" OR "reward" state:open

Filters: bounty US$0–US$100000, opportunity >= 0

**Important:** detected amounts are not proof of payment. Verify reward terms with the maintainer before investing time.

## Search diagnostics

| Metric | Count |
|:---|---:|
| GitHub search results received | 100 |
| Duplicate results removed | 0 |
| Candidates rejected during source verification | 81 |
| Canonicalized candidates analyzed | 19 |
| Repository metadata lookup failures | 0 |
| Candidates without detected monetary amount | 1 |
| Candidates outside bounty range | 0 |
| Candidates below minimum score | 0 |
| Candidates ranked before report cap | 18 |

## Actionability snapshot

| Verdict | Candidates |
|:---|---:|
| GO (no high/unknown competition detected) | 6 |
| REVIEW (manual checks needed) | 12 |
| AVOID (high risk signals) | 0 |
| High/unknown competition flags | 11 |

GO is a screening result only; confirm the original issue, competition, eligibility, and payout terms before starting.

## How to interpret this report

- **Opportunity** is a ranking score, not a probability of success or payment.
- **GO** means no high/unknown competition flag was detected and the score/risk thresholds were met; it is not a guarantee that the bounty is valid or unpaid.
- **REVIEW** means manually inspect the original issue, open pull requests, comments, assignment status, eligibility, deadlines, and payout terms before starting.
- **HIGH competition** means linked open pull requests, solution/payout signals, or an assigned contributor were detected.
- **Risk** is a heuristic based on suspicious wording, weak payment claims, repository status/activity, and discussion signals; it cannot establish trustworthiness.

## Ranked opportunities

| Rank | Bounty | Opportunity | Risk | Quality | History | Competition | Maintainer | Verdict |
|---:|---:|---:|---:|---:|---:|:---:|---:|:---|
| 1 | US$200.00 | 77.2 | 5 | 30 | 15 | LOW | 10 | **GO** |
- **US$200.00** · Opportunity 77.2 · Risk 5 · **GO** · medium — [UniflexAI/tinynav#291: Unitree Go2 Isaac Sim bounty: is native Windows simulation eligible?](https://github.com/UniflexAI/tinynav/issues/291)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4576
  - Reward: monetary value detected in original issue | Repository: 398 stars, 49 forks | Quality: clear requirements/acceptance, detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
| 2 | US$50.00 | 71.8 | 10 | 40 | 5 | HIGH | 15 | **REVIEW** |
- **US$50.00** · Opportunity 71.8 · Risk 10 · **REVIEW** · high — [madin-ll/bounty-pipeline-e2e-verify#1: 💎 Bounty $50: parse_duration drops the days (d) unit](https://github.com/madin-ll/bounty-pipeline-e2e-verify/issues/1)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4528
  - Reward: monetary value detected in original issue | Repository: 0 stars, 44 forks | Quality: clear requirements/acceptance, useful issue label, reproduction guidance | Risk: very low repository activity | Competition: HIGH (7 linked open pull request(s); 2 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/3); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/4); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/5); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/7); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/8)
| 3 | US$50.00 | 65.6 | 0 | 10 | 15 | LOW | 10 | **GO** |
- **US$50.00** · Opportunity 65.6 · Risk 0 · **GO** · medium — [firecrawl/firecrawl#6679: [Propuesta bounty] Ejemplo JS/Node: extraer entradas recientes de un changelog a JSON — US$50](https://github.com/firecrawl/firecrawl/issues/6679)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4582
  - Reward: monetary value detected in original issue | Repository: 224240 stars, 11696 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 4 | US$200.00 | 57.2 | 5 | 10 | 15 | LOW | 10 | **GO** |
- **US$200.00** · Opportunity 57.2 · Risk 5 · **GO** · medium — [UniflexAI/tinynav#292: [Bounty] Would desktop GPU benchmarks qualify for DINOv2 INT8?](https://github.com/UniflexAI/tinynav/issues/292)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4577
  - Reward: monetary value detected in original issue | Repository: 398 stars, 49 forks | Quality: detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 5 | US$25.00 | 50.6 | 0 | 10 | 5 | LOW | 15 | **GO** |
- **US$25.00** · Opportunity 50.6 · Risk 0 · **GO** · medium — [bad-antics/lateralus-lang#2882: [bounty] Python port — detect long floats across a weaving repeat](https://github.com/bad-antics/lateralus-lang/issues/2882)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4573
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 6 | US$25.00 | 50.6 | 0 | 10 | 5 | LOW | 15 | **GO** |
- **US$25.00** · Opportunity 50.6 · Risk 0 · **GO** · medium — [bad-antics/lateralus-lang#2912: [bounty] Python port — mixed-row pallet loading](https://github.com/bad-antics/lateralus-lang/issues/2912)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4580
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 7 | US$25.00 | 50.6 | 0 | 10 | 5 | LOW | 15 | **GO** |
- **US$25.00** · Opportunity 50.6 · Risk 0 · **GO** · medium — [bad-antics/lateralus-lang#2897: [bounty] Eligibility check for a two-lane ferry loading Python port](https://github.com/bad-antics/lateralus-lang/issues/2897)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4569
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
| 8 | US$25.00 | 45.8 | 0 | 10 | 5 | MEDIUM | 15 | **REVIEW** |
- **US$25.00** · Opportunity 45.8 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2880: [bounty] stdlib/time/tz.ltl tutorial — why Berlin sees 02:30 twice](https://github.com/bad-antics/lateralus-lang/issues/2880)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4574
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: MEDIUM (active discussion; inspect comments before starting)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 9 | US$35.00 | 43.5 | 5 | 10 | 15 | HIGH | 10 | **REVIEW** |
- **US$35.00** · Opportunity 43.5 · Risk 5 · **REVIEW** · medium — [UniflexAI/tinynav#290: Control bounty: should shifting waypoint timestamps preserve the sampled path?](https://github.com/UniflexAI/tinynav/issues/290)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4578
  - Reward: monetary value detected in original issue | Repository: 398 stars, 49 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/UniflexAI/tinynav/pull/297)
| 10 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2901: [bounty] Python port — Kubernetes quota drift summary](https://github.com/bad-antics/lateralus-lang/issues/2901)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4568
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (3 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/dmulizhihui/lateralus-lang/pull/1); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2904); [linked open pull request](https://github.com/dmulizhihui/lateralus-lang/pull/2)
| 11 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2914: [bounty] Python port — thread left on sewing-machine bobbins](https://github.com/bad-antics/lateralus-lang/issues/2914)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4579
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2919)
| 12 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2884: [bounty] Buishand range test — eligibility question before claiming](https://github.com/bad-antics/lateralus-lang/issues/2884)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4571
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2902)
| 13 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2896: [bounty] Python port — cold-chain temperature excursion summary](https://github.com/bad-antics/lateralus-lang/issues/2896)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4570
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2907)
| 14 | US$25.00 | 38.6 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2910: [bounty] My application for the Python port — photo print sizing (awaiting review)](https://github.com/bad-antics/lateralus-lang/issues/2910)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4581
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2980)
| 15 | US$25.00 | 38.6 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2905: [bounty] Is the $25 Python port open for weighted interval scheduling with a job limit?](https://github.com/bad-antics/lateralus-lang/issues/2905)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4567
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2908)
| 16 | US$75.00 | 31.9 | 10 | 0 | 15 | HIGH | 15 | **REVIEW** |
- **US$75.00** · Opportunity 31.9 · Risk 10 · **REVIEW** · medium — [Hobie1Kenobi/agentic-crypto-swarm-prototype#52: [BOUNTY][Example] Python LangGraph buyer-agent quickstart with offline mock 402 + tests — $75 USDC](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/issues/52)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4566
  - Reward: monetary value detected in original issue | Repository: 0 stars, 7 forks | Quality: no explicit quality signal | Risk: very low repository activity | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/pull/53); [linked open pull request](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/pull/54)
| 17 | US$150.00 | 30.0 | 0 | 0 | 5 | HIGH | 15 | **REVIEW** |
- **US$150.00** · Opportunity 30.0 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2073: [bounty] rosetta-20](https://github.com/bad-antics/lateralus-lang/issues/2073)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4487
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: no explicit quality signal | Risk: no major risk signal | Competition: HIGH (4 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2080); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2382); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2485); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2535)
| 18 | US$25.00 | 28.6 | 0 | 0 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 28.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2863: [bounty] Python port of a thermal printer row cooldown simulator](https://github.com/bad-antics/lateralus-lang/issues/2863)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4564
  - Reward: monetary value detected in original issue | Repository: 17 stars, 288 forks | Quality: no explicit quality signal | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2864)

---

**Report generated:** 2026-12-26 17:38 UTC

### Help shape Paid Issue Finder

Did this report save you time? Tell us what was useful, what was wrong, and which filters or alerts would be worth using: [share product feedback](https://github.com/Lthighway/paid-issue-finder/issues/new?template=product_feedback.yml).

Free experimental MVP; detected rewards are not payment guarantees.

### Support the free report

If this independent tool saves you time, you can [support its development](https://omnia-store.pages.dev/support/#tsedaka).
Contributions are voluntary, and no service, feature, reward or financial return is promised.

### More free developer tools

- [OMNIA JSON Lab — private JSON formatter](https://omnia-store.pages.dev/tools/json-lab/)
- [OMNIA Data Lab — private CSV cleaner](https://omnia-store.pages.dev/tools/data-lab/)
- [OMNIA Data Bridge — private CSV ↔ JSON converter](https://omnia-store.pages.dev/tools/csv-json/)
- [OMNIA Log Sanitizer — hide common secrets before posting logs](https://omnia-store.pages.dev/tools/log-sanitizer/)

These free tools process input locally in the browser and do not require a paid subscription.
