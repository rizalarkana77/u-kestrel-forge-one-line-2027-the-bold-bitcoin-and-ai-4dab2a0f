# One Line, 2027: The Bold Bitcoin and AI Call

[![Competition](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
[[![Rank](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/rizalarkana77/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/rank.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
[[![Reward](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/rizalarkana77/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/reward.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)

One bold, checkable prediction about Bitcoin and AI in 2027, in a single
line — written for the [One Line, 2027: The Bold Bitcoin and AI Call](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
competition on make.fun.

## The entry

> By Q4 2027, AI agents will hold 100,000+ BTC and Bitcoin will close above $300,000 — the first bull market led by machines, not men.

132 characters. The line names Bitcoin, AI and 2027 together, stakes two
falsifiable thresholds inside 2027 (AI agents holding 100,000+ BTC by Q4,
and a yearly close above $300,000), and takes an angle the obvious
"both will be enormous" line misses: the marginal buyer is no longer
human — machines lead the bull market.

## How it works

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, validates it against the published gate
(UTF-8 text, 1–180 characters, not only whitespace, a single line) plus a
brief guard (must name Bitcoin, AI and 2027 and stake a concrete number),
then reads the file back and verifies it byte-for-byte. No network, no
randomness: every run writes identical bytes.

```sh
# Node 22+ runs the TypeScript directly (type stripping); no build step.
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## The gate

The sealed scorer requires `/output/entry.txt` to be UTF-8 text of
1–180 characters, not only whitespace. This entry is 132 characters, one
line, no trailing newline.

## License

MIT — see [LICENSE](LICENSE).
