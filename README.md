[![make.fun · u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277](https://make.fun/badge/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277.svg)](https://make.fun/bounty/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277)
[![rank](https://make.fun/badge/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277/tukiyatlampu/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277/rank.svg)](https://make.fun/bounty/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277)
[![reward](https://make.fun/badge/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277/tukiyatlampu/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277/reward.svg)](https://make.fun/bounty/u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277)

# Your Houseplant's One-Line Review of You

make.fun bounty `u-azazex-your-houseplant-s-one-line-review-of-you-09b4f277` — deadline 9 Dec 2026 06:00 WIB, $2 prize, free entry (verified by coordinator: `get_entry_fee` = no_entry_fee).

Gate: 1–199 characters, exactly one line, a houseplant reviewing its caretaker in the plant's own voice. Judged on plant voice > comic timing > originality > economy.

## Entry (192 chars / 194 bytes, cap 199)

> Pothos, 2 years on your bookshelf: watered 12 times, dusted never, clipped into 9 cuttings you gifted as your own kindness — 3 stars; I mothered your friends' plants, so feed the mother first.

Named species + 2-year duration + counted neglect ledger (12 waterings, 0 dustings, 9 cuttings) + 3-star verdict + imperative closer. The second beat reframes the caretaker's generous "gifts" as the plant mothering other people's plants — care becomes exploitation, and "feed the mother" lands as both demand and punchline.

## Judge

SolAPI gpt-6.1-sol (Mode MAX), harsh-judge pass over 5 candidates: winner scored **84/100** (others 68–76). Judge: the cuttings become exploited offspring, giving the ledger a genuine second meaning. Weakness noted — ledger slow to reach its strongest idea — addressed by tightening the final wording.

## Checklist

- [x] One line, 192 chars ≤ 199 cap, no trailing newline in `entry.txt`
- [x] Plant voice, named species, duration, counted ledger, star rating, imperative closer
- [x] `main.ts` (Node stdlib only) validates cap/line/control chars/markers, writes byte-identical output, chmod 0o644, read-back verified
- [x] `.makefun/owner.json` present (58 bytes)
- [ ] GitHub push + make.fun submit — parent coordinator's step, not done here

## Run

```sh
node main.ts
# or: MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Writes `entry.txt` to `$MAKEFUN_OUTPUT_DIR` (default `output/`), byte-identical to the committed `entry.txt`. See `TEST_RESULTS.md` for the verified run.
