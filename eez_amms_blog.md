# EEZ AMMs: Bundling the Efficiencies of L1 and L2 for AMMs

The [Ethereum Economic Zone](https://ethresear.ch) (EEZ) introduces synchronous composability between L1 and L2 -- transactions on L1 can atomically interact with L2 state and vice versa. This unlocks a new design spectrum for AMMs that combines the two greatest strengths of L1 and L2: the deep order flow of Ethereum mainnet with the MEV-capturing efficiencies pioneered on L2s.

This post sketches the optimal AMM architecture for an EEZ-enabled rollup and explains why it may deliver the best of both worlds.

---

## The Two Advantages, Separated Today

Today, AMM designers face a fundamental trade-off.

### L1: Biggest order flow

Ethereum mainnet is where the most traders are. Despite the proliferation of L2s, Ethereum L1 consistently leads in DEX volume -- as the [DeFiLlama DEX volume by chain overview](https://defillama.com/dexs/chains) shows, L1 remains the dominant venue for on-chain trading.

An AMM sitting on L1 sees the largest volume of swaps, which translates to more fee revenue for liquidity providers. Deeper order flow attracts deeper liquidity, and deeper liquidity attracts more order flow -- a flywheel that is hard to replicate elsewhere.

### L2: MEV-capturing capabilities

L2s with trusted or semi-trusted sequencers can enforce *priority ordering*, which significantly benefits MEV-recapture mechanisms. [Priority Is All You Need](https://www.paradigm.xyz/2024/06/priority-is-all-you-need) (Robinson & White, 2024) introduced the idea that, given priority ordering, any application can charge a fee as a function of the transaction's priority fee -- capturing up to 98% of the MEV that would otherwise leak to the proposer.

These so-called *MEV taxes* require a sequencer that follows *competitive priority ordering*: sorting transactions by priority fee without censoring, front-running, or last-looking. L2 sequencers can credibly commit to these rules today. L1 block building, dominated by competitive MEV-Boost auctions that maximize proposer revenue, cannot.

> **The result:** L1 has the order flow. L2 has the MEV capture. Pick one.
>
> Until now.

---

## EEZ: Combining Both

The Ethereum Economic Zone, built on real-time ZK proving and proxy smart contracts, enables synchronous composability between L1 and L2. A single transaction can start on L1, call into an AMM on the L2 via a proxy contract, and receive the result back -- all atomically. If any part reverts, everything reverts.

This means an AMM deployed on an EEZ-enabled L2 can:

1. **Receive order flow from L1** -- traders on mainnet interact with the AMM through a proxy contract, just as if the AMM lived on L1 itself.
2. **Enforce priority ordering on L2** -- the L2 sequencer controls transaction ordering and can implement MEV taxes or other MEV-capture mechanisms.

The AMM gets L1's order flow *and* L2's MEV capture for most blocks. No trade-off.

---

## Optimal Block Production

To understand how this works in practice, consider an L2 designed to maximize AMM efficiency within the EEZ framework. We assume:

- **A non-censoring sequencer** that enforces competitive priority ordering.
- **Short block times** -- say 250ms, similar to Base's Flashblock architecture.
- **Synchronous composability with L1** via the mechanism described in Vitalik's [based sequencing with synchronous composability](https://ethresear.ch/t/based-rollups-synchronous-composability/22288) design.

The block production cycle has three phases:

### Phase 1: During the Ethereum Slot (~12 seconds)

The L2 sequencer produces rapid sub-blocks (every 250ms), each ordered by priority. Traders on the L2 can swap against the AMM throughout this period.

Because the block time is so short, price movements between consecutive L2 blocks are small. Any MEV that arises -- from CEX-DEX arbitrage, for example -- gets captured by the AMM via MEV taxes. The arbitrageur who trades first pays a fee proportional to their priority, and that fee flows to the AMM's liquidity providers.

Over a 12-second Ethereum slot, the L2 produces ~48 sub-blocks. In each one, the AMM captures a large share of the MEV through priority ordering. The effectiveness depends on how competitive the priority auction is at these speeds -- at 250ms block times, latency between searchers and the sequencer starts to matter, and searchers with lower latency may have an edge. This means the priority auction may not be perfectly competitive in every sub-block, but the sheer number of auction rounds (48 per slot) still provides substantial MEV capture in aggregate. The only MEV that is structurally uncapturable is the sliver created during the brief window between the *last* L2 sub-block and the synchronized L1 block -- a gap of at most 250ms.

### Phase 2: The Synchronized Block

Shortly before the Ethereum block is finalized, the L2 sequencer issues a *slot-ending sequenced block* -- signaling that a based block can now be built on top of the L2 chain and included in the L1 block. This is the moment when L1 and L2 compose synchronously.

All order flow from L1 -- traders, aggregators, intent protocols like UniswapX -- can now reach the AMM on the L2 through proxy contracts. Each trade executes atomically: the L1 transaction calls the proxy, the proxy resolves against the L2's AMM state, and the result is returned within the same L1 transaction.

**On gas costs:** the proxy mechanism, cross-chain execution table, and on-chain verification of the ZK validity proof all add overhead to L1-to-L2 trades. The proof verification cost in particular is non-trivial. Additionally, block building for these synchronized transactions is significantly slower than for normal L1 transactions, because the builder must generate (or wait for) the validity proof before including the L2 state transition. This means the synchronized block adds both gas overhead and latency compared to a native L1 AMM swap. The L2 execution itself is cheap, which partially offsets the proof overhead, but the net cost will likely be higher than a pure L1 interaction. Quantifying the exact overhead is an open question that depends on proving technology and the complexity of the L2 state transition.

### Phase 3: After the Synchronized Block

Once the synchronized block is included in the L1 block, the L2 does not yet have full finality -- it depends on the L1 block being finalized. If the L1 reorgs, the L2 must reorg as well. This is the main trade-off of EEZ participation, and it has direct consequences for MEV auction efficiency.

#### The impact on MEV bidding

On a conventional L2 with a trusted sequencer, transactions are final once the sequencer confirms them. Market makers bidding in priority auctions on such chains face no reorg risk and can bid aggressively -- approaching the full theoretical MEV value.

On an EEZ-enabled L2, this is not the case. Because the L2 must reorg whenever the L1 reorgs, every priority auction bid carries an implicit risk that the transaction may revert or execute against a different state. Market makers will price this risk into their bids, meaning they will bid *less* than they would on a chain with instant finality.

**How much less?** That depends on the reorg rate. Currently, Ethereum L1 experiences roughly [12 reorgs per day](https://etherscan.io/blocks_forked) out of ~7,200 blocks -- a low but non-zero probability. Market makers can further reduce their uncertainty by observing attestations in real time: as attestations accumulate for a given block, the probability of reorg drops rapidly.

However, there is an important adverse correlation to consider: reorgs are more likely precisely when blocks are most valuable, because proposers have greater incentive to attempt them. This means the moments when MEV is highest -- and when the priority auction matters most -- may also be the moments when reorg risk peaks. Market makers are aware of this correlation and will discount their bids accordingly, potentially by more than a naive probability estimate would suggest.

Two properties limit the downside:

- The L2 sequencer does not *reorder* transactions during a reorg. Some transactions may revert or execute differently due to changed L1 state, but their ordering remains intact.
- A market maker whose arbitrage trade reverts loses only gas costs, not inventory.

Still, the reduction in bidding aggressiveness is real and should not be understated. The MEV capture rate on an EEZ L2 will likely be somewhat lower than on an equivalent L2 with a finality-providing sequencer. The exact discount is an empirical question that depends on reorg frequency, attestation timing, and market makers' individual risk models. Over time, as market makers gain experience with the reorg profile and as L1 finality mechanisms improve, this gap may narrow -- but it will likely never fully close as long as the EEZ reorg coupling exists.

---

## Putting It All Together

The EEZ AMM architecture combines:

| Property | Source | Mechanism |
|---|---|---|
| Deep order flow | L1 | Synchronous composability via proxy contracts |
| MEV capture (intra-slot) | L2 | Priority ordering with MEV taxes across rapid sub-blocks |
| Atomic cross-chain trading | EEZ | Execution tables + real-time ZK proofs, no bridging |
| Low execution cost | L2 | Cheap L2 computation (partially offset by proof overhead on L1) |

### For liquidity providers

- **More fee revenue** from L1's large order flow.
- **Less adverse selection** -- MEV is captured by the AMM and returned to LPs rather than extracted by arbitrageurs.
- **Sub-second price updates** from rapid L2 block times, minimizing loss-versus-rebalancing (LVR).

### For L1 traders

The experience is seamless. Traders interact with a proxy contract that behaves like a native L1 AMM but is backed by deeper liquidity and tighter spreads, thanks to the L2's MEV-capture mechanisms.

---

## The Evolving Design Spectrum

The EEZ doesn't prescribe a single AMM design. It opens a *spectrum* of possibilities, depending on how aggressively the L2 wants to capture MEV:

- **Basic priority ordering** -- The simplest approach. The L2 sequencer orders by priority; AMMs charge MEV taxes as described in [Priority Is All You Need](https://www.paradigm.xyz/2024/06/priority-is-all-you-need). This captures single-application MEV effectively.

- **McAMM-style auctions** -- The AMM explicitly auctions off the right to trade first in each block via a smart contract. The lead searcher pays no swap fee but instead pays through the auction. The proceeds flow to LPs as deeper liquidity.

- **Synchronized Priority Auctions (SPA)** -- Multiple AMMs and intent protocols (e.g., UniswapX) synchronize their priority auctions within the same block. A three-range auction structure -- baseline bids, multi-app bids, and baseline execution -- allows atomic settlement of cross-application MEV, capturing synergies that sequential transactions would miss.

All of these mechanisms can be layered on top of the EEZ's synchronous composability. The L2 AMM captures MEV through whichever mechanism it implements, while still receiving order flow from L1 through the synchronized block.

---

## Conclusion

The Ethereum Economic Zone dissolves the barrier between L1 order flow and L2 execution efficiency. For AMMs, this is transformative: liquidity providers no longer have to choose between sitting on L1 (where the traders are) and sitting on L2 (where MEV can be recaptured).

An EEZ-enabled L2 with fast block times, priority ordering, and synchronous composability can host AMMs that enjoy the best of both worlds -- deep order flow from Ethereum mainnet, combined with state-of-the-art MEV capture mechanisms that return value to liquidity providers instead of leaking it to block builders.

The design space is wide open. Whether through simple MEV taxes or more advanced mechanisms, the EEZ provides the infrastructure for the next generation of AMMs -- ones that are both the most liquid and the most efficient in the Ethereum ecosystem.

---

## Appendix: MEV Capture in the Synchronized Block via Pool Locking

*The mechanism described below is a possible future extension. It is not part of the core proposal because it introduces integration complexity and composability trade-offs that warrant further research. Without it, the synchronized block operates with full L1 composability -- any L1 transaction can interact with the AMM through the proxy without restrictions. The core proposal already captures most MEV through Phase 1's rapid priority-ordered sub-blocks; this appendix explores how to capture the remaining sliver.*

### The problem

During the synchronized block, L1 traders can execute atomic cross-chain transactions against the L2 AMM -- the whole thing either succeeds or reverts entirely. Because these trades are risk-free and require no upfront inventory (they can use flash loans), they are strictly easier to execute than arbitrage settled across two separate transactions. This means atomic L1-to-L2 arbitrage will attract additional searcher activity, creating MEV that does not exist in a non-composable setup.

Without additional protection, this MEV is captured by L1 searchers rather than by the AMM's liquidity providers.

### A possible design: priority-ordered pool locking

The idea is to extend priority ordering into the synchronized block itself:

1. **L2-native transactions go first, ordered by priority.** The L2 sequencer places its collected transactions at the top of the synchronized block. These include MEV tax-paying arbitrageurs competing to trade first against the AMM.

2. **The AMM then unlocks for L1 callers.** The final transaction in the L2 bundle is an operator transaction that unlocks the AMM for external callers. Until this point, L1 transactions cannot interact with the pool.

3. **L1 transactions execute after the unlock.** By this point, the L2's priority auction has already captured the MEV -- the AMM's price has been moved to the true market price by the winning priority bidder.

**Why this is enforceable:** the L2 sequencer controls the bundle it submits to the based block builder. It collects all L2 transactions, orders them by priority, appends the unlock transaction, and submits everything as a single bundle. The based block builder includes this bundle as an atomic unit in the L1 block, with L1-originated transactions placed after it.

### The composability trade-off

This mechanism is structurally similar to [Sorella's Angstrom](https://sorellalabs.xyz), a Uniswap V4 hook that locks pools by default and unlocks them after its own validator network settles a top-of-block auction. Angstrom is live on Ethereum mainnet but has faced adoption challenges, in large part because the locking mechanism breaks composability with the rest of L1 DeFi: aggregators, liquidation bots, and other protocols that try to interact with the pool before the unlock get reverts.

The EEZ version would face the same issue. L1 transactions landing before the L2 bundle in the block would fail. Aggregators would need to specifically account for the locking/unlocking timing, adding integration complexity. This is why pool locking is not included in the core proposal -- the composability cost may outweigh the MEV capture benefit, particularly since the core design already captures most MEV during Phase 1.

Whether to adopt this extension depends on empirical data: how much residual MEV exists in the synchronized block, and whether that value justifies the composability friction. This remains an open question for future research.
