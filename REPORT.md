# Paid Issue Finder Report

Query: "bounty" OR "reward" state:open

Filters: bounty US$0–US$100000, opportunity >= 0

**Important:** detected amounts are not proof of payment. Verify reward terms with the maintainer before investing time.

## Search diagnostics

| Metric | Count |
|:---|---:|
| GitHub search results received | 100 |
| Duplicate results removed | 3 |
| Candidates rejected during source verification | 78 |
| Canonicalized candidates analyzed | 19 |
| Repository metadata lookup failures | 0 |
| Candidates without detected monetary amount | 7 |
| Candidates outside bounty range | 0 |
| Candidates below minimum score | 0 |
| Candidates ranked before report cap | 12 |

## Actionability snapshot

| Verdict | Candidates |
|:---|---:|
| GO (no high/unknown competition detected) | 1 |
| REVIEW (manual checks needed) | 11 |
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
| 1 | US$2000.00 | 85.9 | 0 | 20 | 15 | HIGH | 15 | **REVIEW** |
- **US$2000.00** · Opportunity 85.9 · Risk 0 · **REVIEW** · high — [tenstorrent/tt-metal#65437: [Bounty $2,000] Restore OpenVLA execution and action correctness](https://github.com/tenstorrent/tt-metal/issues/65437)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4526
  - Reward: monetary value detected in original issue | Repository: 191 stars, 892 forks | Quality: useful issue label, detailed issue description | Risk: no major risk signal | Competition: HIGH (4 linked open pull request(s); 1 contributor(s) already assigned)
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65478); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65566); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65601); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65605)
| 2 | US$50.00 | 79.0 | 0 | 30 | 15 | HIGH | 15 | **REVIEW** |
- **US$50.00** · Opportunity 79.0 · Risk 0 · **REVIEW** · medium — [NoFxAiOS/nofx#1578: [BOUNTY CLAIM] Proposal: weight Go package coverage by statement count](https://github.com/NoFxAiOS/nofx/issues/1578)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4515
  - Reward: monetary value detected in original issue | Repository: 13476 stars, 3107 forks | Quality: clear requirements/acceptance, detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/NoFxAiOS/nofx/pull/1583)
| 3 | US$50.00 | 71.7 | 10 | 40 | 5 | HIGH | 15 | **REVIEW** |
- **US$50.00** · Opportunity 71.7 · Risk 10 · **REVIEW** · high — [madin-ll/bounty-pipeline-e2e-verify#1: 💎 Bounty $50: parse_duration drops the days (d) unit](https://github.com/madin-ll/bounty-pipeline-e2e-verify/issues/1)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4528
  - Reward: monetary value detected in original issue | Repository: 0 stars, 43 forks | Quality: clear requirements/acceptance, useful issue label, reproduction guidance | Risk: very low repository activity | Competition: HIGH (7 linked open pull request(s); 2 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/3); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/4); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/5); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/7); [linked open pull request](https://github.com/madin-ll/bounty-pipeline-e2e-verify/pull/8)
| 4 | US$100.00 | 67.0 | 0 | 20 | 15 | HIGH | 15 | **REVIEW** |
- **US$100.00** · Opportunity 67.0 · Risk 0 · **REVIEW** · high — [tenstorrent/tt-metal#64732: [Bounty $100] Sharded `ttnn.transpose(x, -2, -1)` and `ttnn.bcast(..., BcastOpDim.H)` compute wrong cores/offsets on offset and non-full-width core grids](https://github.com/tenstorrent/tt-metal/issues/64732)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4525
  - Reward: monetary value detected in original issue | Repository: 191 stars, 892 forks | Quality: useful issue label, detailed issue description | Risk: no major risk signal | Competition: HIGH (2 linked open pull request(s); 1 contributor(s) already assigned)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/64733); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/69992)
| 5 | US$50.00 | 58.7 | 0 | 10 | 15 | HIGH | 15 | **REVIEW** |
- **US$50.00** · Opportunity 58.7 · Risk 0 · **REVIEW** · medium — [NoFxAiOS/nofx#1575: [BOUNTY][Docs] Configuration Guide (EN + zh-CN) + https.md zh-CN translation — proposal](https://github.com/NoFxAiOS/nofx/issues/1575)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4500
  - Reward: monetary value detected in original issue | Repository: 13476 stars, 3107 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/NoFxAiOS/nofx/pull/1593); [linked open pull request](https://github.com/scienceguy/nofx/pull/1)
| 6 | US$50.00 | 53.6 | 0 | 10 | 15 | HIGH | 10 | **REVIEW** |
- **US$50.00** · Opportunity 53.6 · Risk 0 · **REVIEW** · medium — [NoFxAiOS/nofx#1611: [BOUNTY][Docs] English version of the community bounty guide (bounty-guide.en.md)](https://github.com/NoFxAiOS/nofx/issues/1611)
  - Reward: monetary value detected in original issue | Repository: 13476 stars, 3107 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/NoFxAiOS/nofx/pull/1613); [linked open pull request](https://github.com/scienceguy/nofx/pull/4)
| 7 | US$20.00 | 52.0 | 5 | 10 | 15 | HIGH | 10 | **REVIEW** |
- **US$20.00** · Opportunity 52.0 · Risk 5 · **REVIEW** · medium — [NoFxAiOS/nofx#1617: [BOUNTY PROPOSAL] English translation of the community bounty guide for US$20](https://github.com/NoFxAiOS/nofx/issues/1617)
  - Reward: monetary value detected in original issue | Repository: 13476 stars, 3107 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/NoFxAiOS/nofx/pull/1619)
| 8 | US$3.00 | 51.2 | 15 | 10 | 15 | LOW | 10 | **GO** |
- **US$3.00** · Opportunity 51.2 · Risk 15 · **GO** · medium — [ZecHub/zec-bounties#809: Reward proposal: document the open-only bounty API endpoint](https://github.com/ZecHub/zec-bounties/issues/809)
  - Reward: monetary value detected in original issue | Repository: 8 stars, 97 forks | Quality: detailed issue description | Risk: very low repository activity, no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 9 | US$300.00 | 41.4 | 0 | 10 | 5 | HIGH | 15 | **REVIEW** |
- **US$300.00** · Opportunity 41.4 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2089: [bounty] wasm-playground-live](https://github.com/bad-antics/lateralus-lang/issues/2089)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4490
  - Reward: monetary value detected in original issue | Repository: 16 stars, 282 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (4 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2093); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2114); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2387); [linked open pull request](https://github.com/digitopia376-sketch/bounty-board/pull/80)
| 10 | US$300.00 | 31.6 | 0 | 0 | 5 | HIGH | 15 | **REVIEW** |
- **US$300.00** · Opportunity 31.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2075: [bounty] lsp-hover-signatures](https://github.com/bad-antics/lateralus-lang/issues/2075)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4489
  - Reward: monetary value detected in original issue | Repository: 16 stars, 282 forks | Quality: no explicit quality signal | Risk: no major risk signal | Competition: HIGH (5 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2082); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2267); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2384); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2481); [linked open pull request](https://github.com/digitopia376-sketch/bounty-board/pull/79)
| 11 | US$200.00 | 30.6 | 0 | 0 | 5 | HIGH | 15 | **REVIEW** |
- **US$200.00** · Opportunity 30.6 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2074: [bounty] playground-gallery](https://github.com/bad-antics/lateralus-lang/issues/2074)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4488
  - Reward: monetary value detected in original issue | Repository: 16 stars, 282 forks | Quality: no explicit quality signal | Risk: no major risk signal | Competition: HIGH (5 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2081); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2283); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2383); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2483); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2437)
| 12 | US$150.00 | 29.9 | 0 | 0 | 5 | HIGH | 15 | **REVIEW** |
- **US$150.00** · Opportunity 29.9 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#2073: [bounty] rosetta-20](https://github.com/bad-antics/lateralus-lang/issues/2073)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4487
  - Reward: monetary value detected in original issue | Repository: 16 stars, 282 forks | Quality: no explicit quality signal | Risk: no major risk signal | Competition: HIGH (4 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2080); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2382); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2485); [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/2535)

---

**Report generated:** 2026-12-23 18:57 UTC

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
