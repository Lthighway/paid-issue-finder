# Paid Issue Finder Report

Query: "bounty" OR "reward" state:open

Filters: bounty US$0–US$100000, opportunity >= 0

**Important:** detected amounts are not proof of payment. Verify reward terms with the maintainer before investing time.

## Search diagnostics

| Metric | Count |
|:---|---:|
| GitHub search results received | 100 |
| Duplicate results removed | 1 |
| Candidates rejected during source verification | 69 |
| Canonicalized candidates analyzed | 30 |
| Repository metadata lookup failures | 0 |
| Candidates without detected monetary amount | 1 |
| Candidates outside bounty range | 0 |
| Candidates below minimum score | 0 |
| Candidates ranked before report cap | 29 |

## Actionability snapshot

| Verdict | Candidates |
|:---|---:|
| GO (no high/unknown competition detected) | 2 |
| REVIEW (manual checks needed) | 27 |
| AVOID (high risk signals) | 0 |
| High/unknown competition flags | 20 |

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
| 1 | US$20000.00 | 120.0 | 0 | 30 | 15 | HIGH | 15 | **REVIEW** |
- **US$20000.00** · Opportunity 120.0 · Risk 0 · **REVIEW** · medium — [Solizardking/Crust#766: [Imperial × Crust bounty] IMP-03: Fictional fee and funding display (0.25 SOL)](https://github.com/Solizardking/Crust/issues/766)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4588
  - Reward: monetary value detected in original issue | Repository: 127 stars, 151 forks | Quality: clear requirements/acceptance, detailed issue description | Risk: no major risk signal | Competition: HIGH (1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline mentioned; payment actually confirmed: NO
  - Competition evidence: [solution/payout comment signal](https://github.com/Solizardking/Crust/issues/766#issuecomment-8098719721)
| 2 | US$50.00 | 58.8 | 0 | 10 | 15 | HIGH | 15 | **REVIEW** |
- **US$50.00** · Opportunity 58.8 · Risk 0 · **REVIEW** · medium — [firecrawl/firecrawl#6679: [Propuesta bounty] Ejemplo JS/Node: extraer entradas recientes de un changelog a JSON — US$50](https://github.com/firecrawl/firecrawl/issues/6679)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4582
  - Reward: monetary value detected in original issue | Repository: 224541 stars, 11720 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/firecrawl/firecrawl/pull/6691); [linked open pull request](https://github.com/firecrawl/firecrawl/pull/6693)
| 3 | US$200.00 | 58.2 | 5 | 10 | 15 | LOW | 10 | **GO** |
- **US$200.00** · Opportunity 58.2 · Risk 5 · **GO** · medium — [UniflexAI/tinynav#292: [Bounty] Would desktop GPU benchmarks qualify for DINOv2 INT8?](https://github.com/UniflexAI/tinynav/issues/292)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4577
  - Reward: monetary value detected in original issue | Repository: 398 stars, 70 forks | Quality: detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 4 | US$25.00 | 50.6 | 0 | 10 | 5 | LOW | 15 | **GO** |
- **US$25.00** · Opportunity 50.6 · Risk 0 · **GO** · medium — [bad-antics/lateralus-lang#2882: [bounty] Python port — detect long floats across a weaving repeat](https://github.com/bad-antics/lateralus-lang/issues/2882)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4573
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 5 | US$35.00 | 45.9 | 0 | 10 | 15 | HIGH | 10 | **REVIEW** |
- **US$35.00** · Opportunity 45.9 · Risk 0 · **REVIEW** · medium — [UniflexAI/tinynav#302: Test proposal for #300 — speed estimate when odometry arrives in pairs](https://github.com/UniflexAI/tinynav/issues/302)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4583
  - Reward: monetary value detected in original issue | Repository: 398 stars, 70 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/UniflexAI/tinynav/pull/301)
| 6 | US$25.00 | 45.5 | 0 | 10 | 5 | LOW | 10 | **REVIEW** |
- **US$25.00** · Opportunity 45.5 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#3007: [bounty] Python port — Cricket score and strike rotation calculator](https://github.com/bad-antics/lateralus-lang/issues/3007)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4595
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility mentioned; deadline not detected; payment actually confirmed: NO
| 7 | US$35.00 | 44.6 | 5 | 10 | 15 | HIGH | 10 | **REVIEW** |
- **US$35.00** · Opportunity 44.6 · Risk 5 · **REVIEW** · medium — [UniflexAI/tinynav#290: Control bounty: should shifting waypoint timestamps preserve the sampled path?](https://github.com/UniflexAI/tinynav/issues/290)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4578
  - Reward: monetary value detected in original issue | Repository: 398 stars, 70 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/UniflexAI/tinynav/pull/297)
| 8 | US$25.00 | 44.2 | 5 | 10 | 5 | LOW | 10 | **REVIEW** |
- **US$25.00** · Opportunity 44.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3009: [Feature]: [bounty] Python port — optimal resistor combination calculator](https://github.com/bad-antics/lateralus-lang/issues/3009)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4594
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 9 | US$25.00 | 44.2 | 5 | 10 | 5 | LOW | 10 | **REVIEW** |
- **US$25.00** · Opportunity 44.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#2998: [bounty] stdlib.serialize tutorial](https://github.com/bad-antics/lateralus-lang/issues/2998)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4590
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
| 10 | US$25.00 | 44.2 | 5 | 10 | 5 | LOW | 10 | **REVIEW** |
- **US$25.00** · Opportunity 44.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3037: [bounty] Python port — raster coastline length by terrain class](https://github.com/bad-antics/lateralus-lang/issues/3037)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4604
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
| 11 | US$25.00 | 44.2 | 5 | 10 | 5 | LOW | 10 | **REVIEW** |
- **US$25.00** · Opportunity 44.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3016: [bounty] Python port — Trading Risk and Position Size Calculator](https://github.com/bad-antics/lateralus-lang/issues/3016)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4593
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 12 | US$500.00 | 38.9 | 5 | 10 | 7 | HIGH | 10 | **REVIEW** |
- **US$500.00** · Opportunity 38.9 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3058: [bounty] aoc-2024-all-25](https://github.com/bad-antics/lateralus-lang/issues/3058)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4599
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3067)
| 13 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2914: [bounty] Python port — thread left on sewing-machine bobbins](https://github.com/bad-antics/lateralus-lang/issues/2914)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4579
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2919)
| 14 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2884: [bounty] Buishand range test — eligibility question before claiming](https://github.com/bad-antics/lateralus-lang/issues/2884)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4571
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2902)
| 15 | US$25.00 | 38.7 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.7 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2896: [bounty] Python port — cold-chain temperature excursion summary](https://github.com/bad-antics/lateralus-lang/issues/2896)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4570
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2907)
| 16 | US$25.00 | 38.6 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#3128: [bounty] Python port — rolling attendance alerts with excused sessions](https://github.com/bad-antics/lateralus-lang/issues/3128)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4605
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3147)
| 17 | US$25.00 | 38.6 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$25.00** · Opportunity 38.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2910: [bounty] My application for the Python port — photo print sizing (awaiting review)](https://github.com/bad-antics/lateralus-lang/issues/2910)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4581
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2980)
| 18 | US$250.00 | 36.4 | 5 | 10 | 7 | HIGH | 10 | **REVIEW** |
- **US$250.00** · Opportunity 36.4 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3050: [bounty] benchmark-ingest](https://github.com/bad-antics/lateralus-lang/issues/3050)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4602
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (4 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3062); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3064); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3066); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3067)
| 19 | US$400.00 | 35.9 | 5 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$400.00** · Opportunity 35.9 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3060: [bounty] package-registry-mvp](https://github.com/bad-antics/lateralus-lang/issues/3060)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4598
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3062)
| 20 | US$300.00 | 34.9 | 5 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$300.00** · Opportunity 34.9 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3063: [bounty] lsp-hover-signatures](https://github.com/bad-antics/lateralus-lang/issues/3063)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4596
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3064)
| 21 | US$150.00 | 34.8 | 0 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$150.00** · Opportunity 34.8 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#3051: [bounty] rosetta-20](https://github.com/bad-antics/lateralus-lang/issues/3051)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4603
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s); 1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3076); [solution/payout comment signal](https://github.com/bad-antics/lateralus-lang/issues/3051#issuecomment-8115515362)
| 22 | US$200.00 | 33.9 | 5 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$200.00** · Opportunity 33.9 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3065: [bounty] playground-gallery](https://github.com/bad-antics/lateralus-lang/issues/3065)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4597
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3066)
| 23 | US$250.00 | 33.8 | 15 | 10 | 0 | LOW | 10 | **REVIEW** |
- **US$250.00** · Opportunity 33.8 · Risk 15 · **REVIEW** · medium — [laymanzzh/bounty-scout#2: Bounty Scout 简报 2026-12-27](https://github.com/laymanzzh/bounty-scout/issues/2)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4601
  - Reward: monetary value detected in original issue | Repository: 0 stars, 0 forks | Quality: detailed issue description | Risk: very low repository activity, no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 24 | US$250.00 | 33.8 | 15 | 10 | 0 | LOW | 10 | **REVIEW** |
- **US$250.00** · Opportunity 33.8 · Risk 15 · **REVIEW** · medium — [laymanzzh/bounty-scout#1: Bounty Scout 简报 2026-12-27](https://github.com/laymanzzh/bounty-scout/issues/1)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4600
  - Reward: monetary value detected in original issue | Repository: 0 stars, 0 forks | Quality: detailed issue description | Risk: very low repository activity, no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 25 | US$25.00 | 33.5 | 0 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 33.5 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#3096: [Feature]: [bounty] Python port — round-robin tournament fixture generator](https://github.com/bad-antics/lateralus-lang/issues/3096)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4607
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3099); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3101)
| 26 | US$25.00 | 33.5 | 0 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 33.5 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#3125: [bounty] Python port — sprinkler coverage along a garden bed](https://github.com/bad-antics/lateralus-lang/issues/3125)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4606
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3126)
| 27 | US$25.00 | 32.2 | 5 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 32.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3093: [bounty] Python port — cold-chain temperature excursion summary](https://github.com/bad-antics/lateralus-lang/issues/3093)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4608
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3120)
| 28 | US$75.00 | 32.0 | 10 | 0 | 15 | HIGH | 15 | **REVIEW** |
- **US$75.00** · Opportunity 32.0 · Risk 10 · **REVIEW** · medium — [Hobie1Kenobi/agentic-crypto-swarm-prototype#52: [BOUNTY][Example] Python LangGraph buyer-agent quickstart with offline mock 402 + tests — $75 USDC](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/issues/52)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4566
  - Reward: monetary value detected in original issue | Repository: 0 stars, 8 forks | Quality: no explicit quality signal | Risk: very low repository activity | Competition: HIGH (3 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/pull/53); [linked open pull request](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/pull/54); [linked open pull request](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/pull/55)
| 29 | US$25.00 | 22.2 | 5 | 0 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 22.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#3077: [bounty] dict_encoding tutorial: why a fifth warehouse bin changes index width](https://github.com/bad-antics/lateralus-lang/issues/3077)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4610
  - Reward: monetary value detected in original issue | Repository: 17 stars, 301 forks | Quality: no explicit quality signal | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/3079)

---

**Report generated:** 2026-12-27 17:58 UTC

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
