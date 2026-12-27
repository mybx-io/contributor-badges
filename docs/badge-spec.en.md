# MyBX Order Contributor Badge System: Specification (Public v2.3)

Date: 2026-12-24
Note: all numbers and thresholds marked "example" are placeholders with no measured data. Names and badges have not been trademark-checked. Cornerstone, Archon, Herald and Warden are known to need extra checking.

## 1. Principles
1. A badge shows contribution level only. It does not show returns, investment, qualifications or credentials.
2. Badges come only from contributions that passed review and were genuinely reused by others. They cannot be bought, transferred or self-reviewed.
3. Rank and honors are separate lines. Honors are granted only, carry no permissions or returns, and do not change rank progress.
4. External AI can read rank, honors and Order identifiers (section 8). No private data or amounts are included.
5. Restraint: titanium look. Example serial numbers are always shown as "∞BX #•••".

## 2. Nine ranks (names and thresholds are examples)
| Lv | Name | Chinese | Condition to advance (example) |
|---|---|---|---|
| 1 | Squire | 侍从 | First contribution passes review |
| 2 | Legionary | 军团兵 | 3 contributions passed in total |
| 3 | Optio | 副百夫长 | Contributions reused by others 10 times |
| 4 | Decurion | 骑队长 | 30 consecutive days of contribution and 3 endorsements from others |
| 5 | Herald | 传令官 | Brings in 3 new contributors who each have a passed contribution |
| 6 | Knight | 骑士 | Circles or skills built are reused 100 times |
| 7 | Banneret | 旗骑士 | Founds an Order with 3 active contributors |
| 8 | Castellan | 城守 | Order reaches 30 active contributors and holds for 90 days |
| 9 | Archon | 执事长 | Conferred by the founders, cannot be applied for |

Ranks carry no fee and cannot be purchased.

Rules: every level needs all of its conditions. Levels 1 to 6 are suggested by the system from records and confirmed by maintainers. Levels 7 and 8 get manual review. Level 9 is conferred by the founders, and only to contributors who already have passed contributions.

## 3. Contribution points (example weights)
| Category | Examples | Cap per category (example) |
|---|---|---|
| Skills | Skills and templates that passed review | 40% |
| Circles | Founding and sustaining an active circle | 25% |
| Onboarding | A new contributor completes a first passed contribution | 20% |
| Endorsement and review | Reviewing others' work, with review quality verified | 15% |

Only results that passed review and were reused by others count. Mutual boosting, multiple accounts for one person and template flooding earn nothing.

## 4. Keeping rank, pausing and demotion
- 90 days without contribution: rank is paused (kept, no further advancement).
- Verified cheating, plagiarism or violations may lead to demotion or suspension. Demotion needs a written reason and one appeal to a maintainer not involved in the case.
- No deletion-style penalties. Withdrawing an honor also follows the By Council process, with a written reason.

## 5. Honorary titles (By Council)
| Title | Chinese |
|---|---|
| Founding Knight | 创始骑士 |
| Cornerstone | 基石贡献者 |
| Torchbearer | 持灯者 |
| Warden | 守卫官 |
| Emeritus | 荣休 |

Honorary titles are granted By Council. They cannot be bought or transferred. Founding Knight is open to nomination, by yourself or by others, during the founding period. The other titles cannot be applied for. A nomination is not a grant. Each grant states its reason and is recorded. They carry no permissions or returns and do not change rank.

## 6. Founding your own Order
- Condition: Knight or above, with 3 active contributors (example).
- Elements: a name, a shield and an oath. The contributor card edge shows the Order mark.
- Names must not copy real historical orders or third-party brands. A trademark check is required before launch (not done yet).
- No Order may charge for entry, promise returns or sell ranks. Any such case is suspended and reviewed.

## 7. Red lines and compliance
- No implied financial, medical or legal qualification, and no promised returns.
- Badges and honors do not change fees, permissions or risk controls. Anything involving money or sending people always needs a human to confirm.
- No unsourced numbers (headcounts, rankings).

## 8. Protocol and data (pre-release design, not open)
```json
{
  "contributor": {
    "rank": 4,
    "rank_name": "Decurion",
    "honors": ["cornerstone"],
    "order": "example-order-slug",
    "status": "active"
  }
}
```
Only rank, honors and Order identifier are public. No names, contact details or amounts. Design only, not implemented.

## 9. Visual
Obsidian #0B0D12, champagne gold #D0BC91, light champagne #D4BD8F, paper #FDFCFB, brushed silver-titanium edge. A gold edge appears only on Lv. 9 and the honor shields. Badge subtitles are at least 11px.

## 10. Risks and blind spots
| Risk | Response |
|---|---|
| Score gaming, multiple accounts | Count only reused results, cap each category, merge multiple accounts of one person |
| Read as proof of returns | Fixed disclaimer, banned-word list, independent review |
| Trademark conflict | The 14 names and Order naming rules are checked before launch (not done yet) |
| Unreasonable thresholds | Calibrate with baseline data, display-only at first |
| Honors described as a purchase | No fees, granted only By Council, reasons stated. Torchbearer explicitly does not depend on payment |
