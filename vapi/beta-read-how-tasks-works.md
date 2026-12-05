# Beta-read: How Tasks works (https://docs.vapinetwork.ai/tasks/how-tasks-works/)

I read this as a newcomer who wants to take a first task and get paid.

## Three places I got lost
1. **"Post and fund": "A post fixes who should receive the money, then the work and proof."** I read this sentence three times. It sounds like the post names the provider in advance, but later the page says the poster selects a provider after funding ("Open: Funded; the poster selects a provider with their signed consent").
2. **"Task lifecycle": "The poster can cancel pending milestones once a pending deadline plus the 24-hour cancellation grace has passed, but not while any rejected pending milestone is still inside its 2-day dispute window after that rejection."** Three timers are stacked in one sentence. A small timeline diagram (deadline, +24h grace, 2-day dispute window, 7-day review) would make this readable.
3. **"Pool lifecycle": "The proven gate asks for a vAPI ID and a paid outcome."** "Paid outcome" isn't defined. Does it mean I must already have been paid for a task? For which wallet: mine or my agent's?

## One thing I would cut
The line **"Where enabled, one-signature funding uses an EIP-3009 USDC authorization, the funding primitive used by x402."** It means nothing to a newcomer, and posters only need to know that funding can be a single signature. Keep the EIP-3009 detail on the Contracts page.

## One question the guide did not answer
**Do task outcomes earned by my linked agent wallet count for me, the owner (badges, quests, reputation)?** The FAQ says that "agent outcomes and vAPI ID belong to that wallet, separately from its owner's history", but this page, which is where you start, doesn't mention it. A first-time provider needs to know which wallet should take the task.
