# GovGear: Infuse or Upgrade

Enter your satin, threads, visions and governor gear pieces. The page proposes
what to infuse and what to upgrade for the most attack and defense. A quick
reference table shows the tipping point for each Gold and Red star.

## Running it

Live at **https://somebodyelsegaming.github.io/ks-infuse-v-gear-calc/**

One file, `index.html`, with no build step and no backend. Opening it straight
from disk works.

## The math

```
piece stat      = gear stat × (1 + 1.5% × infusion level)
infusion cost   = level × (1,000 satin, 10 threads, 2 visions)
tipping point   = infuse while the next level gives more stat per satin
                  than the next star
```

The planner repeatedly picks the purchase with the most stat for its cost, then
reworks each piece to use what is left. Against a brute-force search on 250
random one- and two-piece cases it found the best plan in 198, and was 0.3%
short of the best gain on average (7.7% at worst).

Set bonuses and deployment capacity do not affect what it picks. The deployment
capacity shown is multiplied by infusion too (checked against battle reports: a
Red T1 piece shows 300 at infusion 0 and 318 at infusion 4).

## Credits

Costs and stats come from Kingshot Optimizer, referenced 2026-12-11:

- [Governor gear upgrade costs and stats](https://kingshotoptimizer.com/governor-gear/references/)
- [Infusion costs and stat bonuses](https://kingshotoptimizer.com/governor-gear/references/infusion/)

Much love to them for all the work they do. The MIT license here covers this
page's code, not their data.

Page and calculations by [Somebody Else, the gnome you know](https://somebodyelsegaming.github.io/).
