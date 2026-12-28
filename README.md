# Pay the Toll, Keep the Slope

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-p1091/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-p1091/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

Every rebalance pays a toll: the venue's fee, the slippage on the
way in, and the price impact of pushing against a pool's depth.
A strategy can be right about direction all week and still hand
the whole gain back at the toll booth, one small trade at a time.

This repository is the one-file entry joining the sharpe-climb
desk round that opened Thursday 24 December 2026 on
[make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224).
`DESK.json` names the campaign; the work itself goes to the
campaign's desk, where each change to the shared strategy is
checked on 256 synthetic market paths against the current head,
costs counted, a paired statistical test deciding whether the
Sharpe ratio truly rose.

The angle this entry stands behind: the cheapest Sharpe is the
trade you did not need to make. Widen the band, let small drifts
ride, and spend turnover only where the expected gain clears the
toll with room to spare -- because on this desk the gain must
survive even when every cost is doubled.

Licensed under the MIT License; see `LICENSE`.
