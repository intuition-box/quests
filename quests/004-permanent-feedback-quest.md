# Quest 4: Permanent feedback

|              |                                                                    |
| ------------ | ------------------------------------------------------------------ |
| **Opens**    | Proposed first cycle: Monday 2026-12-28 00:00 UTC; following cycles open the day after the previous close. |
| **Closes**   | No final end. Each 90-day cycle closes at 23:59 UTC on its last day and the next opens the next day. Proposed first close: Sunday 2027-03-28 23:59 UTC. |
| **Reward**   | $250 in USDC per cycle, shared by the three entries members vote highest for. |
| **Where**    | [dao.intuition.box](https://dao.intuition.box), Quests |

## Why a permanent feedback quest

Quest 1 asks for feedback, and Quest 2 builds the feedback it wins. But after Quest 1
closes, feedback has no home: the next quest is a build quest, not a listen quest. A
permanent feedback quest keeps a listening channel open, so the DAO's backlog is fed
continuously instead of once per quest cycle.

The quest runs in 90-day cycles. From a member's side it is permanent: there is always a
current cycle, and when one ends a new one starts. A cycle boundary gives the team a
natural point to turn the winning feedback into issues and to pick the next build.

## What to do

Use one of the four products below, ideally with someone who has never seen it. Find one
obstacle: a place where you or they got stuck, confused, or gave up. Document it, and
recommend one specific improvement.

| Product                    | Link                                                          | Look at                                                                  |
| -------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------- |
| The intuition.box DAO app  | [dao.intuition.box](https://dao.intuition.box)                 | Joining, choosing delegates, voting on a quest, the treasury and budget |
| atlas.box                  | [atlas.box](https://atlas.box)                                | Finding and reading what is on the Intuition graph                       |
| The Intuition docs, v2 beta | [docs.intuition.systems/docs](https://www.docs.intuition.systems/docs) | The v2 beta pages only; older versions are out of scope                  |
| The new onboarding         | [learn.intuition.box](https://learn.intuition.box)             | Getting started with Intuition from zero                                 |

## Your entry

One entry covers one obstacle in one product. Post it in the DAO app, with a link to where
the full write-up lives (a GitHub issue, a post, a document). The write-up gives:

1. **The product and the page**, with its link.
2. **What happened**: what you or the person tried to do, and where it went wrong.
3. **The evidence**: a screenshot, a screen recording, or the exact text that confused.
4. **The improvement**: one change, specific enough that someone could build it. "Make it
   clearer" is not specific; "Rename the button 'Stake' to 'Vote for this', because…" is.

You may send several entries, one per obstacle.

## How entries are judged

Members vote by staking on the entries in the DAO app. The best entries:

- describe an obstacle a real newcomer hits, not a matter of taste;
- show it with evidence;
- propose an improvement small enough to build in a week.

The top three entries share the $250 reward. If fewer than three entries are eligible,
the reward is shared among the entries that qualify. Ties are split evenly.

## How winning feedback becomes an issue

Within 7 days after a cycle closes, the DAO team opens one issue in
[intuition-box/DAO](https://github.com/intuition-box/DAO/issues) for each of the top three
entries. Each issue:

- links back to the DAO app entry and the full write-up;
- states the obstacle, the evidence and the proposed improvement;
- is labelled `feedback` and `quest-4`, and added to the DAO kanban;
- names the first step, small enough to become a future quest.

The team publishes a short cycle note: what came in, what became an issue, and what is
next. The next implementation quest can pick any opened issue, not only a winner.

## Cycle mechanics

- A cycle is 90 days. Entries are accepted from the start of the cycle until it closes.
- Each cycle is one quest in the DAO app. Members may stake on entries throughout the
  cycle; the final 7 days are the voting sprint before the close block, which decides the
  standings.
- Delegates follow the same delegation window as the other quests: start + 3 days to
  end - 1 day, once per delegation and per quest, within the cap. The owner can withdraw
  and re-split before the close.
- Entries stay open to new feedback all cycle, so the quest is a standing listening
  channel, not a one-week event. Winners are the top three eligible entries at the close
  snapshot.
- The reward is paid in USDC to the wallets that posted the winning entries, as in the
  other quests, proposed within 7 days after the close together with the cycle note. Any
  different payout timing is announced before the cycle opens.

## Out of scope

- Bugs already reported, unless you add new evidence or a better fix.
- Versions of the Intuition docs other than v2 beta.
- Feedback on Intuition products outside the four above.
- Changes to the Intuition protocol itself.
- The price of TRUST or any token.
- Proposals about other DAOs.

## Open questions for the team

This brief is written to be accepted or changed in one discussion. The defaults above can
be settled here:

1. Is a 90-day cycle the right length, or should cycles follow calendar quarters?
2. Is $250 per cycle the right reward, or should it be a larger rolling pool?
3. Who curates the cycle note and opens the three issues? Proposed default: the DAO team,
   or a volunteer named in the cycle note before the cycle opens.
4. Does the next cycle open automatically the day after the close, as proposed, or wait
   for a team decision? If paused, the pause is announced before the close.

## Success for a cycle

The cycle is working if:

- at least one entry comes from a first-time or infrequent user;
- the top three entries become three linked DAO issues;
- at least one issue becomes a first step in a later quest or pull request;
- the cycle note is published and the next cycle opens without a gap.