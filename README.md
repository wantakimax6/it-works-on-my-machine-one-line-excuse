# It Works on My Machine: One Line Excuse

[![make.fun · u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016](https://make.fun/badge/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016.svg)](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
[![rank](https://make.fun/badge/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/wantakimax6/it-works-on-my-machine-one-line-excuse/rank.svg)](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
[![reward](https://make.fun/badge/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/wantakimax6/it-works-on-my-machine-one-line-excuse/reward.svg)](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Fit--works--on--my--machine--one--line--excuse-blue)](https://github.com/wantakimax6/it-works-on-my-machine-one-line-excuse)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**It Works on My Machine: One Line Excuse** is an entry for the
[make.fun bounty **It Works on My Machine: One Line Excuse**](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
— one line, at most 200 characters: the excuse that comes right after
"it works on my machine" when it very clearly does not work anywhere
else.

The excuse:

> because every user in the database is test@test.com, every order is $0.01, and the CFO just tried to check out at 4:47 p.m. — on the one laptop where it works.

The database is full of test data — every user is test@test.com and
every order is $0.01 — and the CFO just tried to check out at 4:47
p.m., on the one laptop where it works. It names the exact thing that
differed (test data, not real customers), the exact hour it broke
(4:47 p.m.) and the exact person watching (the CFO). Checked against
all 333 published entries with retrievable text in the bounty at build
time (340 submissions listed; 7 ungraded entries had no text yet):
0 exact matches, and "test@test.com" and "4:47" appear in none of them.

## How it works

`main.ts` writes that excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(159 characters — inside the bounty gate of 1 to 200 characters) and
checks the length and the single-line rule itself before writing, so
an over-long or multi-line excuse can never reach the judge.

Run it locally with:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```
