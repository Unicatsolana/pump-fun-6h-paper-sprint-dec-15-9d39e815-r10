# Test results — entry 10 (e10)

Cutoff being fought: live dev leaderboard, paid 10, rank 10 cutoff
**+91.82 SOL**. Entry 9 graded +85.68 on dev (gap -6.14, rolling 6h
median +10.91, top quartile +16.72, worst window -1.74, guardrails
7/7). The final is a fresh 6h window, so e10 was scored the e9 way:
seven rolling 6h windows (3h step, fresh 10 SOL, mints created
inside the window) with the pilot local engine port, median and top
quartile (6th of 7 sorted) as targets, guardrail pass count as a
constraint, dev sim means plus official grade-local as the dev
check. A variant only shipped if its rolling median was at or above
e9's +10.91 with dev at or above e9's +85.68. Roughly 160 variants
over axes e9 had not swept: bank and skim internals, guardrail and
sniper lane internals, the regime switch, later seed waves, tier
marks, add-velocity gates, and dust-exit thresholds.

## What the data said

Most of the surface is inert or harmful. Skim percentage, guardrail
slots, guardrail promotion, breadth reserve cap, max positions,
mint-age caps, tier fractions, rotation and the extreme-return gate
reproduced e9 byte for byte — the lanes they govern never bind at
the shipped point. Bank fraction above 0.4 raises the dev sim mean
(0.5 prints +87.54) and cuts the rolling median to +9.49, so it
fails the ship rule. Bank marks, skim arm and tier marks all trade
median for top quartile at a dev cost. Regime equity, regime slots,
early breadth target and early seed fraction are at a local peak:
every move cost median or dev. Sniper-lane internals move dev only
(sniper equity floor 60 SOL never binds inside a 6h window);
snipBankMult 1.08 lifts the dev sim mean to +86.39 with rolling
unchanged.

The one real rolling gain is in the guardrail clock and the bank
ladder. Guardrail time stop 80 → 90 slots lets slow guardrail
coins reach the 1.06x bank instead of timing out flat, and turning
repeat banking off stops the ladder re-selling a rung the skim is
already trimming. Together the rolling median rises or ties on all
four failed-tx keys and the top quartile rises on three. A longer
clock (120) pushes the median higher on three keys (+10.97/+9.27/
+10.21) but drops the fourth (6.80 against e9's 6.99) and lowers
the 8-key dev mean, so 90 is the shipped point.

Two stronger-looking dev variants were measured and rejected. A
second seed wave at 45 SOL equity (+5 coins) lifts the 2-key dev
sim mean to +86.50 and, stacked with snipBankMult 1.08, the guard
clock and repeat-off, to +86.48 with median +10.97 — then the
4-key and 8-key dev means collapse to +76.72/+73.07 against e9's
+79.01/+74.81, worst key +52.50 against +62.03. The wave never
binds inside the rolling windows (equity stays under 45 SOL), so
it is dev-draw cosmetics with a fatter left tail, not a final
improvement. A third wave at 60–70 SOL is worse again (dev sim
+82.75 to +84.69).

## What moved (rolling 6h, fail key 11; dev sim mean, 2 keys)

| Change | Roll med | Roll q3 | Pass | Dev sim |
|---|---|---|---|---|
| Entry 9 as shipped | +10.91 | +16.72 | 7/7 | +86.21 |
| bankRepeat off alone | +10.91 | +16.92 | 7/7 | +86.19 |
| guardTimeStop 90 alone | +10.93 | +16.43 | 7/7 | +86.21 |
| both (shipped) | +10.93 | +17.01 | 7/7 | +86.19 |
| guardTimeStop 120 + repeat off | +10.97 | +17.06 | 7/7 | +86.14 |
| + wave2 45/+5, snipBank 1.08 (rejected) | +10.97 | +17.06 | 7/7 | +86.48 |

Shipped point across failed-tx keys, rolling: key 11 med +10.93
q3 +17.01, key 22 med +9.24 q3 +18.16, key 33 med +9.40 q3
+13.94, key 44 med +6.99 q3 +19.16, guardrails 7/7 on every key,
window PnLs (key 11) +14.0, +0.3, -0.9, -1.7, +10.9, +18.1,
+17.0, trips 22–27, DD 0.10–0.38. Entry 9 on the same keys: med
+10.91 / +9.22 / +9.06 / +6.99, q3 +16.72 / +17.54 / +13.93 /
+18.51 — the median beats or ties e9 on all four keys, the top
quartile beats it on three. Dev sim shipped: 4-key mean +79.10
(worst +62.44, ex-top3 +38.66), 8-key mean +74.94 (worst +54.18)
against e9's 4-key +79.01 / 8-key +74.81.

## Official grade-local (kit CLI, process driver, worktree)

```
net PnL   85.683628376 SOL  (return 8.568362837, 90% interval 42.109767508 .. 139.609559671 SOL)
top coins 3 coins made 47% of the gains; without them net PnL is 43.30 SOL
trading   2602 fills over 111 coins, 113 round trips, win rate 0.327433628, max drawdown 0.134492401, 427 rejected, 60 failed
fees      6.452449329 SOL curve + 0.280140000 SOL tx; at 2x fees net PnL 69.506814783 SOL
guardrails met (coins ok: 111 hold a round trip of at least 0.010000000 SOL, over 113 such round trips, drawdown ok)
action_log_sha256 284f928c2fa61eb5f6a0aacc9adff040520566cafe9e0977881477e4b0638139
L1 regrade reproduced byte for byte
```

## Distance to cutoff, honestly

Dev: +85.68 SOL is **6.14 SOL under the +91.82 paid-10 cutoff**,
unchanged from e9 (grade +0.003 SOL), still outside the paid
places on dev numbers alone, roughly rank 11–13. The gap did not
close; no variant in this tournament closed it without breaking
the rolling median or the multi-key dev means, and the axes that
remain unmoved are now mostly inert at the shipped point. What
improved is the final-window proxy: rolling median +10.93 against
e9's +10.91, top quartile +17.01 against +16.72, worst rolling
window -1.74 unchanged, guardrails 7/7 on four failed-tx keys,
median at or above e9 on every key. Predicted final outcome:
paid places if the fresh 6h window holds a runner the 36% seed
lane catches, since top-quartile windows here print +17.0 to
+19.2 SOL from 10; a quiet window lands near the +10.93 median.
Closing the dev gap from here needs a mechanism change, not
another parameter point: every allocation, exit and lane axis in
the current design has now been swept at least once across
e7–e10.
