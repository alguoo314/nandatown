# NANDA Town Experiment Report (`voting`)

## Which NANDA Town scenario did you run?
- **Scenario:** `voting`
- **Commit:** `cd58d758b902d5091d131b85603f1787ad692a11`

## Which setting did you change, why did you choose it, and what was your hypothesis before running it?
I changed ballot-box.config.close_after in src/nandatown/sim/scenarios/voting.yaml from 3.0 → 0.15, so the ballot box would close at 0.65s before any agent's vote can arrive (which takes 0.2s round-trip). Before running, I expected the ballot box to receive no votes, tally the result as 0, and broadcast that 0 result to all voters. The verdict subsections "ballots" and "one_agent_one_vote" would fail.

## What happened before and after the change?
Before the change (runs/sim-515cdc67232f/events.jsonl), the 4 voters' ballots were counted at t = 0.7s, and voter-double's second ballot was rejected at 0.9s. The ballot box tallied the votes at 3.5s (2 for apricot, 2 for plum) and reported the result to all 4 voters, which saved it to memory. After the change (runs/sim-2439788d97e0/events.jsonl), the ballot box surprisingly logged at line 34: {"event_id":"ev-34","at":0.65,"kind":"vote_result","detail":{"counts":{"apricot":2,"plum":2},"total":0}}, before any ballots arrived at 0.7s. Then all 4 result deliveries failed (lines 48-58: signature_invalid, delivery_failed: "bad signature"). Interestingly, the overall verdict still said PASSED (including ballots, one_agent_one_vote, tally, and result_broadcast).

## What surprised you or did not work as expected, and how did you investigate it?
I was surprised that ev-34 logged {"counts":{"apricot":2,"plum":2},"total":0} at 0.65s and wondered what bad signature meant. I inspected the BallotBox class functions in src/nandatown/sim/agents.py, as well as engine.py, and validators.py. I found that BallotBox's handle_ballot() never checks if the poll is closed, so late ballots at 0.7s still updated self.counts in place. And tally() already computed total (0) at 0.65s, but passed self.counts by reference without copying it, so the late votes retroactively changed ev-34 to {apricot: 2, plum: 2} while total stayed 0, and altered the in-flight vote_result messages after send() signed them. At 0.75s, transport emitted message_delivered (ev-47, 50, 53, 56), then deliver() immediately rejected all 4 with signature_invalid and delivery_failed. The validator still deemed tally and result_broadcast as "PASS" because it only checked detail["counts"] and transport's message_delivered, not total or the delivery_failed message.

## What tools and help did you use?
I used Antigravity and the built-in nandatown CLI (run, visualize) to understand the results. Antigravity was mainly used for helping me trace the function call chains across multiple files (agents.py, api.py, auth.py, engine.py, etc) and I asked it questions to explain the codes. I manually read both the source codes and the events.jsonl reports and wrote answers to the questions. I also asked Antigravity to check my responses and polish them.

## What service or infrastructure for agents would you build next, and why?
I would make handle_ballot() check whether the poll closing time has passed and stop updating vote counts once the poll is closed. I would also make result delivery use a deep copy of the vote counts so they cannot be modified in flight. One useful test would be running voting with close_after: 0.15 and checking that vote_result arrives with {apricot: 0, plum: 0} and total = 0, and passes both signature and delivery checks.
