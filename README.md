# ai-board-of-directors

An AI Board of Directors for product, content, growth, offer, pricing,
positioning and business decisions. Five simulated mental-model advisors argue
from different lenses, challenge each other by name, and vote, so a decision
gets real friction instead of a yes-man. A neutral Chair writes a Board
Resolution with the vote tally, the winning plan, the three biggest failure
modes, the dissenting opinions, the assumptions that still need checking, and
one next action. You make the call.

Install:

```
npx skills add arm-pz/ai-board-of-directors
```

## The five seats

| Seat | Simulated persona | Pushes on |
|---|---|---|
| Risk | Charlie Munger | Inversion, how it fails, biases, bad incentives, opportunity cost |
| Math & Offers | Alex Hormozi | Unit economics, cash flow, conversion bottlenecks, offer design, proof of demand |
| Attention | MrBeast | Packaging, hooks, retention, shareability, why a stranger stops scrolling |
| Speed | Elon Musk | First principles, deleted steps, compressed timelines, inherited constraints |
| Taste & Simplicity | Steve Jobs | One unmistakable idea, craft, brand equity, emotional resonance |

All five are simulated mental-model personas inspired by documented public
ideas. They are not the real people, not their statements, and not
endorsements. You can swap in domain seats, as long as every seat optimizes a
metric another seat is willing to sacrifice.

## Four meeting modes

| Mode | Use it for |
|---|---|
| Executive Session | Choosing between two or three paths |
| Devil's Advocate / Premortem | An idea you already love: 2 advocates vs 3 skeptics, a 12-month failure autopsy |
| Innovation Lab | Getting unstuck: each seat pitches one bold concept, then they merge and vote |
| Strategic Retreat | Quarterly look at 1-, 5- and 10-year effects on wealth, freedom, health and reputation |

## How a session runs

1. **Neutral-framing check.** The request is rewritten as a neutral brief with the options and the facts you gave. No preferred answer is fed to the room.
2. **Round 1.** Each seat gives its own position in 3 to 5 sentences.
3. **Round 2.** Every seat challenges at least one other seat by name, then revises or holds. Two rounds by default.
4. **Board Resolution.** Vote tally, winning plan, three failure modes, dissent, assumptions requiring grounding, one next action.

Where the host supports parallel subagents (Claude Code, Cursor, Codex, Grok
Bot), the five seats run as independent subagents. In one chat thread the skill
says plainly that it is a single-thread simulation.
`references/standalone-prompt.md` has a copy-paste prompt for any chat and a
short note on splitting the seats into separate bots in a group chat.

## Check a report

```
python3 scripts/board_check.py resolution report.md
python3 scripts/board_check.py brief brief.txt
```

Read-only, standard library only. It checks seats, Round 2 by-name challenges,
the resolution sections, exactly three failure modes, one next action, the
independence label, and flattery or leading wording.

## Ask it things like

- "Convene my AI board of directors on this product launch."
- "Executive session: price my course at $99 or $299? Here are my sales numbers."
- "Play devil's advocate on this offer I love."
- "Run an innovation lab for my next video."
- "Have Munger, Hormozi, MrBeast, Musk and Jobs pressure-test my growth plan."

## Not for

Technical architecture, code or repository plan reviews, debugging hypotheses,
or a generic multi-role pressure test. Use
[arm-pz/crash-test](https://github.com/arm-pz/crash-test) for those.

## Credit

Inspired by Parker (@DotComParker), X Article on the AI Board of Directors:
https://x.com/DotComParker/status/2136549871700320561. The method is restated in
our own words. It keeps the spirit of crash-test: opposed roles, a dissent log,
grounding, and honest disclosure of independence.

## Tests

- `scripts/test_board_check.py`: 31 tests pass.
- `check_skill.py`: 0 fail, 0 warn.
- 14 trigger cases in `evals/evals.json`, reviewed by hand, not run in a live session.

## License

MIT-0. Version 0.1.0.
