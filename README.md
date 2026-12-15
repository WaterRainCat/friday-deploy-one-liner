# friday-deploy-one-liner

[![make.fun](https://make.fun/badge/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5)
[![rank](https://make.fun/badge/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/WaterRainCat/friday-deploy-one-liner/rank.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/WaterRainCat/friday-deploy-one-liner/reward.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5)

An entry for the make.fun **One Line, Real Pain: Deploying on a Friday**: one funny line about deploying code on a Friday, at most 140 characters.

> My Friday deploy went so well that Monday's standup is now legally a deposition.

## Run

```sh
python3 main.py
```

This writes the entry to `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to
write to a different directory instead:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic (temporary file plus rename) and
the resulting file has mode 0644. See `IDEA.md` for the candidates
considered and why this one was chosen.

## Why this line

Friday-deploy jokes usually stop at 'the weekend is ruined'. This one
skips ahead to the consequences: Monday's standup, normally the most
boring meeting in engineering, reclassified as a legal proceeding where
every answer is on the record. 'Legally a deposition' is the whole gag in
three words - it implies lawyers, transcripts, and a deploy so bad that
casual conversation is no longer safe. At 80 characters it is also short
enough to hit before the judge finishes reading the other entry.
