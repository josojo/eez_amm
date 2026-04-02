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

However, not all 12 seconds of the Ethereum slot are available for MEV capture. As discussed in Phase 2, current proving technology requires approximately 3 seconds to generate the validity proof for the L2 state transition. This means the L2 sequencer must issue its slot-ending block ~3 seconds before the Ethereum block deadline, so that the proof can be generated in time for the L1 builder to include it. The L2 therefore produces priority-ordered sub-blocks for only the first ~9 seconds of the slot -- roughly 36 sub-blocks. In each one, the AMM captures a large share of the MEV through priority ordering.

The effectiveness depends on how competitive the priority auction is at these speeds -- at 250ms block times, latency between searchers and the sequencer starts to matter, and searchers with lower latency may have an edge. This means the priority auction may not be perfectly competitive in every sub-block, but the sheer number of auction rounds (36 per slot) still provides substantial MEV capture in aggregate.

The remaining ~3 seconds -- the proving window -- represent a gap during which the L2 is not producing new blocks and therefore cannot capture MEV via priority ordering. Any price movements during this window create arbitrage opportunities that will be captured by L1 searchers in the synchronized block, not by the AMM. This is a meaningful limitation: 3 seconds is a quarter of the Ethereum slot, and asset prices can move significantly in that time, especially during volatile markets. The MEV generated in this window is effectively leaked.

### Phase 2: The Synchronized Block

Shortly before the Ethereum block is finalized, the L2 sequencer issues a *slot-ending sequenced block* -- signaling that a based block can now be built on top of the L2 chain and included in the L1 block. This is the moment when L1 and L2 compose synchronously.

All order flow from L1 -- traders, aggregators, intent protocols like UniswapX -- can now reach the AMM on the L2 through proxy contracts. Each trade executes atomically: the L1 transaction calls the proxy, the proxy resolves against the L2's AMM state, and the result is returned within the same L1 transaction.

**On gas costs:** the proxy mechanism, cross-chain execution table, and on-chain verification of the ZK validity proof all add overhead to L1-to-L2 trades. The proof verification cost in particular is non-trivial. The L2 execution itself is cheap, which partially offsets the proof overhead, but the net cost will likely be higher than a pure L1 interaction. Quantifying the exact overhead is an open question that depends on proving technology and the complexity of the L2 state transition.

**On proving speed -- a key constraint.** The entire EEZ AMM concept depends on real-time ZK proving: the L2 sequencer must prove the state root transition of its chain (including all deposits, withdrawals, and AMM interactions) fast enough for the proof to be included in the same Ethereum block.

Consider the timeline. The L2 sequencer issues its slot-ending block at some point before the Ethereum block deadline. The prover then generates the validity proof for the L2 state transition. Once the proof is ready, the L1 block builder can construct a block that includes the proof and any L1 transactions that interact with the L2 via proxies, and submit it to the MEV-Boost auction before the deadline.

The critical question is: how early must the sequencer stop producing L2 blocks to leave enough time for proving? The leading proving teams currently report proving times of approximately **3 seconds** for a state root transition. This means the L2 sequencer must issue its slot-ending block roughly 3 seconds before the Ethereum block deadline -- leaving the remaining time for proof generation and block building.

This 3-second proving window has a direct impact on MEV capture. During Phase 1, the L2 captures MEV through priority-ordered sub-blocks. But the sequencer must stop producing these sub-blocks 3 seconds early to allow for proving. That means MEV capture via priority ordering only covers the first ~9 seconds of the 12-second slot. The MEV generated during the final 3 seconds -- from price movements that occur while the prover is working -- cannot be captured by the L2's priority auction. It will instead be captured by L1 searchers in the synchronized block.

Three seconds is a quarter of the Ethereum slot. Asset prices can move meaningfully in that window, especially during volatile markets. This represents a structural inefficiency: roughly 25% of the slot's MEV generation is outside the L2's capture window.

Faster proving would directly improve this ratio. If provers reach 1 second, the L2 captures ~11 out of 12 seconds. If sub-500ms proving becomes achievable, the gap becomes negligible. There is active research and hardware development (GPU-accelerated provers, specialized ASICs, proof composition techniques) pushing in this direction, and the EEZ initiative with ZisK is explicitly targeting real-time proving. But at today's 3-second proving speeds, the MEV capture window is materially reduced -- a limitation that should be weighed when evaluating the proposal's overall efficiency.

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
| MEV capture (intra-slot) | L2 | Priority ordering with MEV taxes across ~9s of the 12s slot (limited by proving time) |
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

---

## Appendix: Comparison with Sorella's Angstrom

[Sorella's Angstrom](https://sorellalabs.xyz) is the most prominent existing attempt to recapture MEV for AMM liquidity providers. It is live on Ethereum mainnet as a Uniswap V4 hook since July 2025. Both Angstrom and the EEZ AMM proposal share the same goal -- redirect MEV from block builders back to LPs -- but take fundamentally different architectural paths to get there. This appendix compares the two approaches honestly, including where Angstrom has advantages.

### How Angstrom works

Angstrom manages Uniswap V4 pools that are **locked by default** at the start of each Ethereum block. Any regular swap that hits an Angstrom pool before the Angstrom settlement transaction will revert. Within each block, Angstrom runs two mechanisms:

1. **Top-of-block auction.** CEX-DEX arbitrageurs bid for the right to trade first against the pool. The winning bid is paid pro rata to in-range LPs. The winner trades at zero swap fees but pays through the auction.
2. **Batch auction.** Users submit limit orders to Angstrom's private mempool. An off-chain validator network (staked via EigenLayer) runs consensus, matches orders against each other and against the AMM liquidity at a single uniform clearing price, and submits the result on-chain.

After the settlement transaction executes, the pool unlocks and regular Uniswap swaps work normally for the remainder of the block.

### Structural comparison

| | Angstrom | EEZ AMM (core proposal) |
|---|---|---|
| **Where the AMM lives** | L1 (Uniswap V4 hook) | L2 (EEZ-enabled rollup) |
| **MEV capture mechanism** | Top-of-block auction + batch auction via off-chain validators | Priority ordering / MEV taxes on L2, across rapid 250ms sub-blocks |
| **Pool locking** | Yes -- locked every block until Angstrom settles | No -- fully open at all times (locking is an optional extension, see Appendix A) |
| **L1 composability** | Broken until unlock; non-Angstrom transactions revert | Preserved -- L1 transactions reach the AMM through a proxy with no restrictions |
| **Trust model** | Off-chain validator network with EigenLayer staking | L2 sequencer (centralized or semi-trusted) |
| **Additional infrastructure** | Separate validator consensus, private mempool, EigenLayer integration | Standard L2 sequencer + EEZ synchronous composability (no new infrastructure) |
| **Order flow source** | L1-native; users submit to Angstrom's mempool or wait for unlock | L2-native + L1 via proxy contracts |
| **Reorg risk for LPs** | None (settles on L1 with L1 finality) | Yes -- L2 must reorg if L1 reorgs |
| **Gas overhead** | Minimal beyond normal Uniswap V4 swap costs | Proxy + execution table + ZK proof verification |

### Where Angstrom has advantages

**No reorg risk.** Angstrom settles directly on L1. Once a transaction is included in an Ethereum block, LPs and traders have the same finality guarantees as any other L1 transaction. The EEZ AMM, by contrast, couples the L2's finality to L1's -- meaning L2 transactions can revert if L1 reorgs. As discussed in Phase 3, this causes market makers to bid less aggressively in priority auctions, reducing MEV capture efficiency.

**No proof overhead.** Angstrom transactions are normal L1 transactions. There is no ZK proof to generate or verify. The EEZ AMM requires real-time proof generation for every synchronized block, which adds gas costs on L1 and constrains block building speed.

**Battle-tested L1 settlement.** Angstrom settles on Uniswap V4 -- the most widely used and audited DEX infrastructure. The EEZ AMM relies on synchronous composability via proxy contracts and execution tables, which is newer and less proven infrastructure.

**Direct MEV auction, not indirect MEV taxes.** Angstrom runs an explicit auction with a private mempool and validator consensus. This gives it fine-grained control over order matching (e.g., the batch auction can match opposing orders at a uniform clearing price, eliminating sandwich attacks entirely). The EEZ AMM's priority ordering is simpler but less expressive -- it cannot batch-match orders or enforce uniform pricing.

### Where the EEZ AMM has advantages

**No composability breakage.** This is the most important difference. Angstrom's pool locking breaks composability with the rest of L1 DeFi. Aggregators, liquidation bots, and other protocols that try to interact with Angstrom pools before the settlement transaction get reverts. This has been a significant adoption barrier -- Angstrom has ~$9.2M TVL after a year, compared to billions on vanilla Uniswap pools. The EEZ AMM (in its core proposal without pool locking) has no such restriction. L1 transactions can reach the AMM through the proxy at any time.

**No cold-start problem on three fronts.** Angstrom requires simultaneous adoption by searchers (for the top-of-block auction), LPs (for liquidity), and users (for the batch auction limit orders). All three must reach critical mass together. The EEZ AMM has a simpler bootstrapping challenge: it needs LPs and traders on the L2, and separately, aggregator integrations on L1. The L2 can function as a standalone AMM before any L1 integration happens.

**No additional trust layer.** Angstrom introduces an off-chain validator network with its own consensus and staking. This is a new trust assumption on top of Ethereum's. The EEZ AMM relies on the L2 sequencer, which is also a trust assumption -- but it is the *same* trust assumption that every L2 user already makes. No additional infrastructure is needed.

**Continuous MEV capture, not once-per-block.** Angstrom captures MEV once per Ethereum block (~12 seconds) through its top-of-block auction. The EEZ AMM captures MEV across ~48 sub-blocks per slot (every 250ms). This means the EEZ AMM's price tracks the true market price much more closely throughout the slot, reducing LVR for liquidity providers. Angstrom's LPs are exposed to the full 12-second price drift between blocks.

**L2 execution costs.** For L2-native traders, the EEZ AMM offers cheap execution since all swap logic runs on the L2. Angstrom's execution costs are L1 gas prices, which are substantially higher.

### The key trade-off

The two approaches represent different points on a design spectrum:

- **Angstrom** maximizes MEV capture precision (explicit auction, batch matching, no leakage) at the cost of composability and adoption friction.
- **The EEZ AMM** maximizes composability and simplicity (no locking, standard priority ordering, L1 access via proxy) at the cost of less precise MEV capture and additional infrastructure dependencies (ZK proving, reorg coupling).

Neither dominates the other. Angstrom is the better choice if composability is not a concern and the validator network can attract sufficient participation. The EEZ AMM is the better choice if preserving seamless L1 access matters and the L2 can attract enough native activity to make the priority auction competitive.

It is also worth noting that the two approaches are not mutually exclusive. An EEZ-enabled L2 could adopt Angstrom-style batch auctions within its own block production (during Phase 1), combining the best of both mechanisms. Whether the added complexity is justified remains an open question.
