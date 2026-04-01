# EEZ AMMs: Bundling the Efficiencies of L1 and L2 for AMMs

The Ethereum Economic Zone (EEZ) introduces synchronous composability between L1 and L2 -- transactions on L1 can atomically interact with L2 state and vice versa. This unlocks a new design spectrum for AMMs that combines the two greatest strengths of L1 and L2: the deep order flow of Ethereum mainnet with the MEV-capturing efficiencies pioneered on L2s.

This post sketches the optimal AMM architecture for an EEZ-enabled rollup and explains why it may deliver the best of both worlds.

## The Two Advantages, Separated Today

Today, AMM designers face a trade-off:

**L1: Biggest order flow.** Ethereum mainnet is where the most traders are. Despite the proliferation of L2s, Ethereum L1 consistently leads in DEX volume -- as the [DeFiLlama DEX volume by chain overview](https://defillama.com/dexs/chains) shows, L1 remains the dominant venue for on-chain trading. An AMM sitting on L1 sees the largest volume of swaps, which translates to more fee revenue for liquidity providers. Deeper order flow attracts deeper liquidity, and deeper liquidity attracts more order flow -- a flywheel that is hard to replicate elsewhere.

**L2: MEV-capturing capabilities.** L2s with trusted or semi-trusted sequencers can enforce *priority ordering*, benefiting MEV-recapture mechanisms significantly:

- **[Priority Is All You Need](https://www.paradigm.xyz/2024/06/priority-is-all-you-need) (MEV taxes)** outlined the idea that, given priority ordering, any application can charge a fee that is a function of the transaction's priority fee, capturing up to 98% of the MEV that would otherwise leak to the proposer.

These mechanisms require a sequencer that follows *competitive priority ordering* -- sorting transactions by priority fee without censoring, front-running, or last-looking. L2 sequencers can credibly commit to these rules today. L1 block building, dominated by competitive MEV-Boost auctions that maximize proposer revenue, cannot.

The result: L1 has the order flow, L2 has the MEV capture. Pick one.

Until now.

## EEZ: Combining Both

The Ethereum Economic Zone, built on real-time ZK proving and proxy smart contracts, enables synchronous composability between L1 and L2. A single transaction can start on L1, call into an AMM on the L2 via a proxy contract, and receive the result back -- all atomically. If any part reverts, everything reverts.

This means an AMM deployed on an EEZ-enabled L2 can:

1. **Receive order flow from L1** -- traders on mainnet interact with the AMM through a proxy contract, just as if the AMM lived on L1 itself.
2. **Enforce priority ordering on L2** -- the L2 sequencer controls transaction ordering and can implement MEV taxes, McAMM-style auctions, or SPA mechanisms.

The AMM gets L1's order flow *and* L2's MEV capture. No trade-off.

## Optimal Block Production

To understand how this works in practice, consider an L2 designed to maximize AMM efficiency within the EEZ framework. The L2 has the following properties:

- **A non-censoring sequencer** that enforces competitive priority ordering.
- **Short block times** -- say 250ms, similar to Base's Flashblock architecture.
- **Synchronous composability with L1** via the EEZ mechanism described in Vitalik's [based sequencing with synchronous composability](https://ethresear.ch/t/based-rollups-synchronous-composability/22288) design.

The block production cycle works as follows:

### During the Ethereum Slot (~12 seconds)

The L2 sequencer produces rapid sub-blocks (every 250ms), each ordered by priority. Traders on the L2 can swap against the AMM throughout this period. Because the block time is so short, price movements between consecutive L2 blocks are tiny. Any MEV that arises -- from CEX-DEX arbitrage, for example -- gets captured by the AMM via priority ordering (MEV taxes). The arbitrageur who trades first pays a fee proportional to their priority, and that fee flows to the AMM's liquidity providers.

Over the course of a 12-second Ethereum slot, the L2 might produce ~48 sub-blocks. In each one, virtually all the MEV is captured by the AMM. The only MEV that escapes is the sliver created in the brief window between the *last* L2 sub-block and the synchronized L1 block -- a window of at most 250ms.

### The Synchronized Block

Shortly before the Ethereum block is finalized, the L2 sequencer issues a *slot-ending sequenced block* -- a signal that a based block can now be built on top of the L2 chain and included in the L1 block. This is the moment where L1 and L2 compose synchronously.

At this point, all order flow from L1 -- traders, aggregators, intent protocols like UniswapX -- can hit the AMM on the L2 through proxy contracts. The trade executes atomically: the L1 transaction calls the proxy, the proxy resolves against the L2's AMM state, and the result is returned within the same L1 transaction.

**Gas costs are reasonable.** Yes, there is overhead from the proxy mechanism and cross-chain execution table. But the L2 execution itself is cheap -- far cheaper than running the same AMM logic on L1. In aggregate, the gas cost of an L1-to-L2 AMM trade through the EEZ should be roughly comparable to a direct L1 AMM interaction.

### After the Synchronized Block

Once the synchronized block is included in the L1 block, the L2 does not yet have full finality -- it depends on the L1 block being finalized. If the L1 reorgs, the L2 must reorg as well. This is the main trade-off of EEZ participation, and it has direct consequences for MEV auction efficiency.

**The impact on MEV bidding.** On a conventional L2 with a trusted sequencer, transactions are final once the sequencer confirms them. Market makers bidding in priority auctions on such chains face no reorg risk and can bid aggressively -- approaching the full theoretical MEV value. On an EEZ-enabled L2, this is not the case. Because the L2 must reorg whenever the L1 reorgs, every priority auction bid carries an implicit risk that the transaction may revert or execute against a different state. Market makers will price this risk into their bids, meaning they will bid *less* than they would on a chain with instant finality.

How much less? That depends on the reorg rate. Currently, Ethereum L1 experiences roughly [12 reorgs per day](https://etherscan.io/blocks_forked) out of ~7,200 blocks -- a low but non-zero probability. Market makers can further reduce their uncertainty by observing attestations in real time: as attestations accumulate for a given block, the probability of reorg drops rapidly. Crucially, even in a reorg scenario, the L2 sequencer would not *reorder* transactions -- some transactions might revert or execute differently due to changed L1 state, but the ordering remains intact. This limits the downside: a market maker whose arbitrage trade reverts loses gas costs, not inventory.

Still, the reduction in bidding aggressiveness is real and should not be understated. The MEV capture rate on an EEZ L2 will likely be somewhat lower than on an equivalent L2 with a finality-providing sequencer. The exact discount is an empirical question that depends on reorg frequency, attestation timing, and market makers' individual risk models. Over time, as market makers gain experience with the reorg profile and as L1 finality mechanisms improve, this gap may narrow -- but it will likely never fully close as long as the EEZ reorg coupling exists.

## Capturing MEV from L1 Atomic Transactions

There is a subtlety worth addressing. When L1 traders interact with the L2 AMM through the synchronized block, they are executing atomic cross-chain transactions. These transactions are risk-free for the trader -- either the whole thing succeeds or it reverts entirely. Since capturing this arbitrage is lower risk and without own inventory(via flash-loans), compared to settling arbitrage with two different transactions, there are likely further arbitrage opportunity between L1 and L2 prices.

We want the AMM to capture this MEV too.

The solution is to extend the priority ordering into the synchronized block itself. Here is the design:

1. **The first transactions in the synchronized block are L2-native transactions that can interact with the L1, ordered by priority.** These are the transactions the L2 sequencer has collected from its own chain. They include the MEV tax-paying arbitrageurs who compete to trade first against the AMM.

2. **Only after these L2-native priority transactions have executed does the AMM unlock for L1 transactions.** The L2 sequencer enforces this by bundling all L2-native transactions first, with the final transaction in the bundle being an operator transaction that unlocks the chain's amm for external callers.

3. **L1 transactions that want to atomically arbitrage between L1 and L2 must wait until the pool is unlocked.** By this point, the L2's priority auction has already captured the MEV -- the AMM's price has been moved to the true market price by the winning priority bidder.

This ordering can be enforced because the L2 sequencer controls the bundle of transactions it submits to the based block builder. The sequencer first collects all L2 transactions, orders them by priority, appends the unlock transaction, and submits the whole bundle. The based block builder includes this bundle as a single unit in the L1 block, followed by any L1-originated transactions.

The result: MEV from L2-native arbitrage is captured via priority ordering, and MEV from L1 atomic arbitrage is also captured -- because by the time L1 transactions can touch the pool, the price has already been corrected by the priority auction.

## Putting It All Together

The EEZ AMM architecture combines:

| Property | Source | Mechanism |
|---|---|---|
| Deep order flow | L1 | Synchronous composability via proxy contracts |
| MEV capture (intra-block) | L2 | Priority ordering with MEV taxes across rapid sub-blocks |
| MEV capture (cross-block) | L2 | Priority auction in the synchronized block, with pool unlocking after L2 transactions |
| Atomic cross-chain trading | EEZ | Execution tables + real-time ZK proofs, no bridging required |
| Low execution cost | L2 | Cheap L2 computation offsets proxy overhead |

For liquidity providers, this is a significant improvement. They get:

- **More fee revenue** from L1's large order flow.
- **Less adverse selection** because MEV is captured by the AMM and returned to LPs, rather than extracted by arbitrageurs.
- **Sub-second price updates** from the rapid L2 block times, minimizing loss-versus-rebalancing (LVR).

For traders on L1, the experience is seamless -- they interact with a proxy contract that behaves like a native L1 AMM, but is backed by deeper liquidity and tighter spreads thanks to the L2's MEV-capture mechanisms.

## The Evolving Design Spectrum

The EEZ doesn't prescribe a single AMM design. It opens a *spectrum* of possibilities, depending on how aggressively the L2 wants to capture MEV:

- **Basic priority ordering**: The simplest approach. The L2 sequencer orders by priority; AMMs charge MEV taxes as described in "Priority Is All You Need." This captures single-application MEV effectively.

- **McAMM-style auctions**: The AMM explicitly auctions off the first trade right per block via a smart contract auction. The lead searcher pays no swap fee but pays through the auction; the price is reflected in deeper liquidity for everyone else.

- **Synchronized Priority Auctions (SPA)**: Multiple AMMs and intent protocols (e.g., UniswapX) synchronize their priority auctions within the same block. A three-range auction structure -- baseline bids, multi-app bids, and baseline execution -- allows atomic settlement of cross-application MEV, capturing synergies that sequential transactions would miss.

All of these mechanisms can be layered on top of the EEZ's synchronous composability. The L2 AMM captures MEV through whichever mechanism it implements, while still receiving order flow from L1 through the synchronized block.

## Conclusion

The Ethereum Economic Zone dissolves the barrier between L1 order flow and L2 execution efficiency. For AMMs, this is transformative: liquidity providers no longer have to choose between sitting on L1 (where the traders are) and sitting on L2 (where MEV can be recaptured).

An EEZ-enabled L2 with fast block times, priority ordering, and synchronous composability can host AMMs that enjoy the best of both worlds -- deep order flow from Ethereum mainnet, combined with state-of-the-art MEV capture mechanisms that return value to liquidity providers instead of leaking it to block builders.

The design space is wide open. Whether through simple MEV taxes or other mechanism, the EEZ provides the infrastructure for the next generation of AMMs -- ones that are both the most liquid and the most efficient in the Ethereum ecosystem.
