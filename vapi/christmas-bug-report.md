# Bug report: "Put entry on chain" stuck — earlier entry transaction unresolved

## Summary
After submitting my entry to the "vAPI Christmas · Best three-post X thread" bounty, choosing **Put entry on chain** fails every time, on both phone and PC. The entry stays "Not on chain", and the page warns only entries on chain before the deadline can win. There is no visible way to resume the earlier transaction.

## Device / client
- Phone browser (first attempts, 23 Dec 2026 ~05:48 WIB)
- Windows PC, Google Chrome (retry, 23 Dec 2026 ~07:09 WIB)
- Account: vAPI ID, Trust level 3, wallet shows **Connected** in Settings → Payments & payouts (Coinbase-kept vAPI wallet on Base, balance visible)

## Steps to reproduce
1. Submit an entry to a Christmas bounty (thread listing) with a proof link. Entry is accepted, status Pending.
2. Choose **Put entry on chain**.
3. First failure (phone): "Something failed on chain — Email and Google accounts can't pay network fees yet. Connect a wallet to do this."
4. Look for a Connect wallet action: tapping Connect wallet / Resume on the phone does nothing.
5. On PC, open Settings → Payments & payouts: wallet already shows **Connected**. No Connect wallet button exists there, only "Switch wallet".
6. Return to the entry and choose **Put entry on chain** again (also after a full page refresh).

## Expected result
Either the entry goes on chain (with a clear fee confirmation), or the UI offers a working "Resume entry transaction" action that completes the earlier transaction.

## Actual result
Every attempt fails with:
> Something failed on chain — An earlier entry transaction is still unresolved. Resume its entry transaction, then retry withdrawal.

But there is no Resume button anywhere on the entry page, task page, or account menu, so the user is stuck: entry cannot go on chain, and the only other action offered is "Withdraw entry", which the error itself says to retry only after resuming.

## Why this matters
The brief says only entries on chain before the deadline (Jan 5, 2027, 23:59 UTC) can win. A user who did everything right — paid Call, posted the thread, submitted proof — can lose eligibility through no fault of their own, with no recovery path in the UI.

## Suggested improvement
1. Add a real **Resume entry transaction** button next to the error, wired to the unresolved transaction.
2. If the account wallet is already Connected, do not tell the user to "Connect a wallet"; say what is actually missing (for example, network-fee balance) and how to fix it.
3. Show the unresolved transaction's status/hash so users and support can check it on Basescan.
4. Until fixed, let support manually mark affected entries as eligible, since the submission timestamp is already recorded.

## Notes
- No keys, seed phrases, or private account details are included in this report.
- A public question describing this was also posted on the thread task page on 23 Dec 2026.
