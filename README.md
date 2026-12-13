# excuse-late-one-liner-01

[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/Oksidasi13/excuse-late-one-liner-01/rank.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/Oksidasi13/excuse-late-one-liner-01/reward.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)

Entry for the make.fun bounty [One Line: The Funniest Excuse for Being Late](https://make.fun/c/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64).

`main.ts` (Node standard library only, no network) writes one deadpan
excuse for being late to `entry.txt` in `$MAKEFUN_OUTPUT_DIR`
(default `/output`), creating the directory if needed. The line is
guarded to the gate's 1-200 character, single-line limit before writing,
and a best-effort local copy lands in `output/` for inspection.

Run it with:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

Requires Node 22.18 or later (TypeScript runs as-is).
