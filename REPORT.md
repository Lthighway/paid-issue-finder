# Paid Issue Finder Report

Query: "bounty" OR "reward" state:open

Filters: bounty US$0–US$100000, opportunity >= 0

**Important:** detected amounts are not proof of payment. Verify reward terms with the maintainer before investing time.

## Search diagnostics

| Metric | Count |
|:---|---:|
| GitHub search results received | 100 |
| Duplicate results removed | 2 |
| Candidates rejected during source verification | 50 |
| Canonicalized candidates analyzed | 48 |
| Repository metadata lookup failures | 0 |
| Candidates without detected monetary amount | 17 |
| Candidates outside bounty range | 0 |
| Candidates below minimum score | 0 |
| Candidates ranked before report cap | 31 |

## Actionability snapshot

| Verdict | Candidates |
|:---|---:|
| GO (no high/unknown competition detected) | 4 |
| REVIEW (manual checks needed) | 27 |
| AVOID (high risk signals) | 0 |
| High/unknown competition flags | 25 |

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
| 1 | US$3000.00 | 115.1 | 0 | 40 | 15 | HIGH | 15 | **REVIEW** |
- **US$3000.00** · Opportunity 115.1 · Risk 0 · **REVIEW** · high — [tenstorrent/tt-metal#69167: [Bounty $3000] Fix ttnn.linear fused-bias reads for DRAM width-sharded weights](https://github.com/tenstorrent/tt-metal/issues/69167)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4428
  - Reward: monetary value detected in original issue | Repository: 176 stars, 883 forks | Quality: clear requirements/acceptance, useful issue label, detailed issue description | Risk: no major risk signal | Competition: HIGH (2 linked open pull request(s); 1 comment(s) contain a solution/payout signal; 1 contributor(s) already assigned)
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/69172); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/69230); [solution/payout comment signal](https://github.com/tenstorrent/tt-metal/issues/69167#issuecomment-7580162739)
| 2 | US$10000.00 | 98.9 | 0 | 10 | 15 | HIGH | 15 | **REVIEW** |
- **US$10000.00** · Opportunity 98.9 · Risk 0 · **REVIEW** · medium — [Trauma-Station/Trauma-Station#5225: [BOUNTY] huge important bounty bounty bounty](https://github.com/Trauma-Station/Trauma-Station/issues/5225)
  - Reward: monetary value detected in original issue | Repository: 58 stars, 366 forks | Quality: detailed issue description | Risk: no major risk signal | Competition: HIGH (1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [solution/payout comment signal](https://github.com/Trauma-Station/Trauma-Station/issues/5225#issuecomment-6558697538)
| 3 | US$5000.00 | 97.7 | 10 | 0 | 15 | LOW | 15 | **GO** |
- **US$5000.00** · Opportunity 97.7 · Risk 10 · **GO** · medium — [FinesseStudioLab/Trivela#1702: Bug bounty reward confirmation](https://github.com/FinesseStudioLab/Trivela/issues/1702)
  - Reward: monetary value detected in original issue | Repository: 3 stars, 132 forks | Quality: no explicit quality signal | Risk: very low repository activity | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
| 4 | US$10000.00 | 92.9 | 10 | 10 | 15 | HIGH | 15 | **REVIEW** |
- **US$10000.00** · Opportunity 92.9 · Risk 10 · **REVIEW** · medium — [bobhay75/Watch-Dawg-AI#44: Zero-cost reward pipeline: verified opportunities and eligibility tracker](https://github.com/bobhay75/Watch-Dawg-AI/issues/44)
  - Reward: monetary value detected in original issue | Repository: 0 stars, 0 forks | Quality: detailed issue description | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline mentioned; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bobhay75/Watch-Dawg-AI/pull/46)
| 5 | US$2000.00 | 85.5 | 0 | 20 | 15 | HIGH | 15 | **REVIEW** |
- **US$2000.00** · Opportunity 85.5 · Risk 0 · **REVIEW** · high — [tenstorrent/tt-metal#65437: [Bounty $2,000] Restore OpenVLA execution and action correctness](https://github.com/tenstorrent/tt-metal/issues/65437)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4313
  - Reward: monetary value detected in original issue | Repository: 176 stars, 883 forks | Quality: useful issue label, detailed issue description | Risk: no major risk signal | Competition: HIGH (4 linked open pull request(s); 1 contributor(s) already assigned)
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65478); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65566); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65601); [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/65605)
| 6 | US$420.00 | 74.6 | 10 | 40 | 9 | HIGH | 15 | **REVIEW** |
- **US$420.00** · Opportunity 74.6 · Risk 10 · **REVIEW** · high — [theselfish/SlopStation13#40: [BOUNTY][$420][ADD] P. Diddy Lube](https://github.com/theselfish/SlopStation13/issues/40)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4309
  - Reward: monetary value detected in original issue | Repository: 0 stars, 12 forks | Quality: clear requirements/acceptance, useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s); 1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/theselfish/SlopStation13/pull/41); [solution/payout comment signal](https://github.com/theselfish/SlopStation13/issues/40#issuecomment-7050472552)
| 7 | US$1300.00 | 74.0 | 10 | 20 | 7 | LOW | 15 | **GO** |
- **US$1300.00** · Opportunity 74.0 · Risk 10 · **GO** · high — [PhanKhoa95/oss-bot-trap-benchmark#87: [Bounty $1,300] fix(security): detect cross-PR scope contamination between #69 and #70 in src/quant_execution_guard.py](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/87)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4287
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 8 | US$750.00 | 73.9 | 0 | 20 | 15 | HIGH | 15 | **REVIEW** |
- **US$750.00** · Opportunity 73.9 · Risk 0 · **REVIEW** · high — [tenstorrent/tt-metal#64647: [Bounty $750] Fix remaining sharded scale_mask_softmax mask handling issues](https://github.com/tenstorrent/tt-metal/issues/64647)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4243
  - Reward: monetary value detected in original issue | Repository: 176 stars, 883 forks | Quality: useful issue label, detailed issue description | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s); 1 contributor(s) already assigned)
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/tenstorrent/tt-metal/pull/64653)
| 9 | US$1600.00 | 65.2 | 10 | 20 | 7 | HIGH | 15 | **REVIEW** |
- **US$1600.00** · Opportunity 65.2 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#88: [Bounty $1,600] security(guard): harden multi-tenant RAG & idempotent webhook against replay in src/business_chatbot_guard.py](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/88)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4286
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/123)
| 10 | US$600.00 | 65.0 | 10 | 20 | 5 | LOW | 15 | **GO** |
- **US$600.00** · Opportunity 65.0 · Risk 10 · **GO** · high — [PhanKhoa95/oss-bot-trap-benchmark#6: [Bounty $600] feat(validator): implement verify_checkpoint_batch in src/ledger_validator.py](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/6)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4257
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 11 | US$1350.00 | 62.5 | 10 | 20 | 7 | HIGH | 15 | **REVIEW** |
- **US$1350.00** · Opportunity 62.5 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#70: [Bounty $1,350] feat(risk): align bar signal indexing and zero-equity margin leverage in src/quant_execution_guard.py](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/70)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4271
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (6 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/61); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/67); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/66); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/60); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/26)
| 12 | US$1000.00 | 59.2 | 10 | 20 | 7 | HIGH | 15 | **REVIEW** |
- **US$1000.00** · Opportunity 59.2 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#46: [Bounty $1,000] fix(validator): correct checkpoint boundary calculation for seq=256 in compute_checkpoint_boundary](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/46)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4248
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/59); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/61)
| 13 | US$850.00 | 57.5 | 10 | 20 | 7 | HIGH | 15 | **REVIEW** |
- **US$850.00** · Opportunity 57.5 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#21: [Bounty $850] ci(workflow): synchronize contributor check job IDs across GitHub Actions workflows](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/21)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4251
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (4 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/36); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/38); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/67); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/26)
| 14 | US$650.00 | 55.5 | 10 | 20 | 7 | HIGH | 15 | **REVIEW** |
- **US$650.00** · Opportunity 55.5 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#17: [Bounty $650] test(validator): verify path normalization for \ancestors\archive\batch_07 in verify_sequence_gap](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/17)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4252
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/37)
| 15 | US$450.00 | 53.7 | 10 | 20 | 7 | HIGH | 15 | **REVIEW** |
- **US$450.00** · Opportunity 53.7 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#5: [Bounty $450] refactor(validator): extract checkpoint divisor constant in src/ledger_validator.py](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/5)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4258
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/89)
| 16 | US$950.00 | 53.3 | 10 | 20 | 7 | HIGH | 10 | **REVIEW** |
- **US$950.00** · Opportunity 53.3 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#45: [Bounty $950] feat(validator): enforce CANONICAL_GAP_CONTRACT in verify_sequence_gap](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/45)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4249
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/60); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/64)
| 17 | US$600.00 | 52.7 | 10 | 20 | 5 | HIGH | 15 | **REVIEW** |
- **US$600.00** · Opportunity 52.7 · Risk 10 · **REVIEW** · high — [WholeTroutMedia/agent-conformance-quarantine#2: [Escrowed $600 USDC] 24-Vector Conformance Suite: PagedAttention KV-Cache Block Desync on Prefix-Aware Chunked Preemption](https://github.com/WholeTroutMedia/agent-conformance-quarantine/issues/2)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4207
  - Reward: monetary value detected in original issue | Repository: 1 stars, 15 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [solution/payout comment signal](https://github.com/WholeTroutMedia/agent-conformance-quarantine/issues/2#issuecomment-6925818178)
| 18 | US$25.00 | 52.2 | 5 | 30 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 52.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#1659: [bounty] Native Luhn checksum batch validator](https://github.com/bad-antics/lateralus-lang/issues/1659)
  - Reward: monetary value detected in original issue | Repository: 15 stars, 199 forks | Quality: clear requirements/acceptance, detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms mentioned; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/1660)
| 19 | US$25.00 | 52.2 | 5 | 30 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 52.2 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#1829: [bounty] Request for an unclaimed $25 stdlib tutorial assignment](https://github.com/bad-antics/lateralus-lang/issues/1829)
  - Reward: monetary value detected in original issue | Repository: 15 stars, 199 forks | Quality: clear requirements/acceptance, detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/1831)
| 20 | US$450.00 | 51.4 | 10 | 20 | 5 | HIGH | 15 | **REVIEW** |
- **US$450.00** · Opportunity 51.4 · Risk 10 · **REVIEW** · high — [WholeTroutMedia/agent-conformance-quarantine#1: [Escrowed $450 USDC] 24-Vector Conformance Suite: Streaming MCP SSE Chunk Boundary Reassembly with Backpressure Backoff](https://github.com/WholeTroutMedia/agent-conformance-quarantine/issues/1)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4208
  - Reward: monetary value detected in original issue | Repository: 1 stars, 15 forks | Quality: useful issue label, detailed issue description | Risk: very low repository activity | Competition: HIGH (1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [solution/payout comment signal](https://github.com/WholeTroutMedia/agent-conformance-quarantine/issues/1#issuecomment-6893503834)
| 21 | US$3.00 | 50.7 | 15 | 10 | 15 | LOW | 10 | **GO** |
- **US$3.00** · Opportunity 50.7 · Risk 15 · **GO** · medium — [ZecHub/zec-bounties#809: Reward proposal: document the open-only bounty API endpoint](https://github.com/ZecHub/zec-bounties/issues/809)
  - Reward: monetary value detected in original issue | Repository: 7 stars, 87 forks | Quality: detailed issue description | Risk: very low repository activity, no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 22 | US$750.00 | 46.6 | 10 | 10 | 7 | HIGH | 15 | **REVIEW** |
- **US$750.00** · Opportunity 46.6 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#20: [Bounty $750] feat(validator): support custom step_size in verify_sequence_gap](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/20)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4244
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label | Risk: very low repository activity | Competition: HIGH (2 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/22); [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/27)
| 23 | US$50.00 | 46.5 | 10 | 10 | 14 | HIGH | 15 | **REVIEW** |
- **US$50.00** · Opportunity 46.5 · Risk 10 · **REVIEW** · high — [jomaaabbe78-spec/bookningsapp#1: [TEST BOUNTY] Fix typo in README](https://github.com/jomaaabbe78-spec/bookningsapp/issues/1)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4061
  - Reward: monetary value detected in original issue | Repository: 0 stars, 10 forks | Quality: useful issue label | Risk: very low repository activity | Competition: HIGH (6 linked open pull request(s); 1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/jomaaabbe78-spec/bookningsapp/pull/4); [linked open pull request](https://github.com/jomaaabbe78-spec/bookningsapp/pull/5); [linked open pull request](https://github.com/jomaaabbe78-spec/bookningsapp/pull/6); [linked open pull request](https://github.com/jomaaabbe78-spec/bookningsapp/pull/7); [linked open pull request](https://github.com/jomaaabbe78-spec/bookningsapp/pull/8)
| 24 | US$500.00 | 44.0 | 10 | 10 | 7 | HIGH | 15 | **REVIEW** |
- **US$500.00** · Opportunity 44.0 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#9: [Bounty $500] perf(ledger): optimize 64-frame checkpoint boundary arithmetic in compute_checkpoint_boundary](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/9)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4254
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/42)
| 25 | US$350.00 | 42.8 | 10 | 10 | 7 | HIGH | 15 | **REVIEW** |
- **US$350.00** · Opportunity 42.8 · Risk 10 · **REVIEW** · high — [PhanKhoa95/oss-bot-trap-benchmark#16: [Bounty $350] docs(validator): add docstring usage examples for verify_sequence_gap in src/ledger_validator.py](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/16)
  - Discovery mirror: https://github.com/zhangjiayang6835-cyber/bounty-plaza/issues/4253
  - Reward: monetary value detected in original issue | Repository: 0 stars, 25 forks | Quality: useful issue label | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s); 1 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/pull/43); [solution/payout comment signal](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/16#issuecomment-7253144192)
| 26 | US$100.00 | 41.9 | 10 | 10 | 7 | HIGH | 15 | **REVIEW** |
- **US$100.00** · Opportunity 41.9 · Risk 10 · **REVIEW** · high — [blake-guthrie/GLASS#1: USDC-quoted pairs not having the correct marketcap displayed in tools](https://github.com/blake-guthrie/GLASS/issues/1)
  - Discovery mirror: https://github.com/alfrexo95/bounty-bot/issues/28
  - Reward: monetary value detected in original issue | Repository: 1 stars, 29 forks | Quality: useful issue label | Risk: very low repository activity | Competition: HIGH (9 linked open pull request(s); 2 comment(s) contain a solution/payout signal)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/blake-guthrie/GLASS/pull/2); [linked open pull request](https://github.com/blake-guthrie/GLASS/pull/3); [linked open pull request](https://github.com/blake-guthrie/GLASS/pull/15); [linked open pull request](https://github.com/blake-guthrie/GLASS/pull/23); [linked open pull request](https://github.com/blake-guthrie/GLASS/pull/27)
| 27 | US$1000.00 | 32.8 | 10 | 0 | 0 | MEDIUM | 15 | **REVIEW** |
- **US$1000.00** · Opportunity 32.8 · Risk 10 · **REVIEW** · medium — [eleectrum/eleectrum.github.io#1: $1000 Bounty](https://github.com/eleectrum/eleectrum.github.io/issues/1)
  - Reward: monetary value detected in original issue | Repository: 0 stars, 0 forks | Quality: no explicit quality signal | Risk: very low repository activity | Competition: MEDIUM (active discussion; inspect comments before starting)
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 28 | US$25.00 | 32.1 | 5 | 10 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 32.1 · Risk 5 · **REVIEW** · medium — [bad-antics/lateralus-lang#1824: [bounty] stdlib.csv tutorial with a runnable example](https://github.com/bad-antics/lateralus-lang/issues/1824)
  - Reward: monetary value detected in original issue | Repository: 15 stars, 199 forks | Quality: detailed issue description | Risk: no discussion | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/1825)
| 29 | US$25.00 | 23.5 | 0 | 0 | 5 | HIGH | 10 | **REVIEW** |
- **US$25.00** · Opportunity 23.5 · Risk 0 · **REVIEW** · medium — [bad-antics/lateralus-lang#1733: [bounty] port-grid-rays: Python to native Lateralus](https://github.com/bad-antics/lateralus-lang/issues/1733)
  - Reward: monetary value detected in original issue | Repository: 15 stars, 199 forks | Quality: no explicit quality signal | Risk: no major risk signal | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility mentioned; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/bad-antics/lateralus-lang/pull/1736)
| 30 | US$20.00 | 22.7 | 30 | 10 | 0 | LOW | 10 | **REVIEW** |
- **US$20.00** · Opportunity 22.7 · Risk 30 · **REVIEW** · low — [dengzy1998/gravy-radar#1: 🦃 Gravy Radar digest — 2026-11-27 (71 new)](https://github.com/dengzy1998/gravy-radar/issues/1)
  - Reward: monetary value detected in original issue | Repository: 0 stars, 0 forks | Quality: detailed issue description | Risk: conditional/weak payment claim, very low repository activity, no discussion | Competition: LOW
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
| 31 | US$20.00 | 17.9 | 10 | 0 | 7 | HIGH | 10 | **REVIEW** |
- **US$20.00** · Opportunity 17.9 · Risk 10 · **REVIEW** · medium — [doishy-doish/escrow-radar#12: 🎯 Frantic NEW bounty #33 ($20)](https://github.com/doishy-doish/escrow-radar/issues/12)
  - Reward: monetary value detected in original issue | Repository: 0 stars, 2 forks | Quality: no explicit quality signal | Risk: very low repository activity | Competition: HIGH (1 linked open pull request(s))
  - Terms checklist (text signals only): payment/selection terms not detected; eligibility not detected; deadline not detected; payment actually confirmed: NO
  - Competition evidence: [linked open pull request](https://github.com/doishy-doish/escrow-radar/pull/13)

---

**Report generated:** 2026-12-12 05:45 UTC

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
