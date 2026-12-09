# The One-Sentence Debugging Rule

[![competition](https://make.fun/badge/u-makoyo-del-the-one-sentence-debugging-rule-b76110ed.svg)](https://make.fun/bounty/u-makoyo-del-the-one-sentence-debugging-rule-b76110ed)
[![rank](https://make.fun/badge/u-makoyo-del-the-one-sentence-debugging-rule-b76110ed/vansouthrace/debugging-rule-one/rank.svg)](https://make.fun/bounty/u-makoyo-del-the-one-sentence-debugging-rule-b76110ed)
[![reward](https://make.fun/badge/u-makoyo-del-the-one-sentence-debugging-rule-b76110ed/vansouthrace/debugging-rule-one/reward.svg)](https://make.fun/bounty/u-makoyo-del-the-one-sentence-debugging-rule-b76110ed)

The task: write a single debugging rule that helps developers and AI agents find and fix bugs faster — it must name a real trap and hand over a concrete move. The winning line targets a trap most teams never notice: a test suite that has never actually failed proves nothing, and the fix is to break a test on purpose first:

> Never trust a green test that never went red: break it on purpose first, or you're testing your own confidence, not the code.

## How it works

`main.ts` holds the chosen line as a string constant, validates its length against the 200 character maximum, then writes it to `/output/entry.txt` using only the Node.js standard library.

## Why this line

It names a trap most rules miss — a test that has never failed proves nothing — and hands over a concrete move: break it on purpose first. That pairing of a real trap with a specific action beats the field's generic "assert the side effect" and "verify the effect" lines.
