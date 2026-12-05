# Beta-read: vAPI Router guide (https://docs.vapinetwork.ai/router/)

I read this as someone new to vAPI. I had linked an agent, but the account had no Router balance and nothing staked.

## Three places I got lost
1. **"In the console": "The 100 cells show used amounts in grey, remaining Compute in orange and remaining balance in blue."** I had no idea which "cells" this meant until I opened the app. There is no screenshot, and nothing says that 100 cells = 100% of today's budget.
2. **"Owner keys offer Compute, Router balance, or Compute, then Router balance … Owner hybrid keys … Switching is asynchronous … a replica that missed cache eviction can take another 60 seconds."** Within a few lines, a newcomer runs into owner keys, hybrid keys, reassignment, replicas and cache eviction. I couldn't tell which key type I should create first.
3. **"Buy prepaid Router balance to start without waiting for a stake snapshot, or use the daily Compute limit from staking vAPI."** "Stake snapshot" isn't explained here. The page also never says how much daily Compute a given stake gives you, so I couldn't compare staking with a $1 top-up.

## One thing I would cut
The **"Signed-out visitors see public pool metrics … missing figures are not shown as zero"** paragraph, plus the replica and cache timing sentence. Both are UI and operations details that don't help someone make a first call. Move them to "Usage and limits".

## One question the guide did not answer
**What does a brand-new account get with zero balance and no stake?** My first request returned `429 ExceededBudget … Spend=0.0, Budget=0.0`. The guide should say up front that there is no free allowance, and that you need at least a $1 top-up or a stake before "Call your first model" will work.
