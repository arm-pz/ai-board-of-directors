# Changelog

## 0.1.0 (2026-12-27)

- Initial release. An AI Board of Directors for product, content, growth, offer, pricing, positioning and business decisions: five simulated mental-model seats (Munger for Risk, Hormozi for Math & Offers, MrBeast for Attention, Musk for Speed, Jobs for Taste & Simplicity), a neutral-framing check, four meeting modes (Executive Session, Devil's Advocate / Premortem, Innovation Lab, Strategic Retreat), two rounds with by-name challenges, and a Chair's Board Resolution with vote tally, winning plan, three failure modes, dissent, assumptions requiring grounding, and one next action.
- Boundary: technical architecture, code or repo plan reviews, and generic multi-role pressure tests go to arm-pz/crash-test.
- Source credit: Parker (@DotComParker), X Article, https://x.com/DotComParker/status/2136549871700320561. Restated in our own words.
- `scripts/board_check.py`: read-only checker for Board Resolution reports and session briefs. Standard library only.
- Tests: 31 script tests pass; `check_skill.py` 0 fail, 0 warn; 14 trigger cases reviewed by hand, not executed in a live session.
