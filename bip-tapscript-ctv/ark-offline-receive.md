# Ark offline receive with tapscript CTV

Dave Lund · companion to the draft BIP [OP_CHECKTEMPLATEVERIFY in tapscript](../bip-tapscript-ctv.mediawiki)

## Summary

With tapscript-only CTV, an Ark user can receive bitcoin while offline, without trusting anyone. Every step from an on-chain output down to the receiver’s VTXO is fixed by a CTV commitment, so nobody needs the receiver’s signature.

A VTXO (virtual UTXO) is a user’s bitcoin balance in an Ark: a chain of off-chain transactions that the user can broadcast to withdraw on their own. This note shows the construction on Bitcoin under the RDTS rules. It follows the original CTV-based Ark design as Steven Roose describes it in [The Ark case for CTV](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528).

Spending and refreshing a VTXO work as in today’s Ark and are not covered here.

## Why offline receive needs CTV

In today’s Ark, a receiver has to be online to sign, or has to trust someone until its next refresh. CTV removes both.

- **Covenant-less Ark (clArk)**, which Ark implementations run today, pre-signs each transaction in a round’s tree with MuSig2. The server and every user below that point have to sign, so a receiver must take part in the round ([Roose](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528)).
- **Out-of-round (arkoor) transfers** let an offline user receive today, but they carry an extra trust assumption until the receiver refreshes in a round ([Roose](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528)).
- **With CTV**, each output in the tree commits to the exact transaction that spends it. Anyone can build the tree, and the receiver signs nothing. The receiver’s VTXO is as safe as one it helped build.

## Building blocks

Two kinds of taproot output make up a VTXO: tree outputs that can only move into the next committed transaction before expiry, and the VTXO output itself. Each spending path is its own tapscript leaf, because RDTS rules out OP\_IF in tapscript.

An Ark publishes three parameters: the server key **S**, the exit delay **delta** (a relative timelock, “something like 24h” in Roose’s description), and each VTXO’s expiry **T** (an absolute time). The owner’s key is **A**.

| Output | Internal key | Leaves (one per spending path) |
| --- | --- | --- |
| Tree output: every output on the way to a VTXO, starting with the on-chain root | Unspendable (BIP 341 NUMS point) | `<H> OP_CHECKTEMPLATEVERIFY`: moves into the committed next transaction, at any time. `<T> OP_CHECKLOCKTIMEVERIFY OP_DROP <S> OP_CHECKSIG`: after expiry, the server sweeps. |
| VTXO output for owner A | MuSig2 of A and S: a cooperative spend by owner and server | `<delta> OP_CHECKSEQUENCEVERIFY OP_DROP <A> OP_CHECKSIG`: the owner exits alone after delta. |

These match Roose’s policies: `ctv OR (pk(S) AND after(T))` for tree outputs, `(pk(A) AND pk(S)) OR (pk(A) AND older(delta))` for the VTXO ([source](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528)). An implementation can put the cooperative path in a leaf (`<A> OP_CHECKSIGVERIFY <S> OP_CHECKSIG`) instead of the key path.

**H** is the BIP 119 template hash of the next transaction. It commits to the version, locktime, input count, sequences, output count, every output, and input index 0; taproot inputs have no scriptSig to commit to. Each tree transaction has exactly one input, so no one can add inputs to it later.

```
                  Root output (on-chain: round or funding transaction)
                                   |
                                  CTV
                   +---------------+---------------+
                   |                               |
              Tree output                     Tree output
                   |                               |
                  CTV                             CTV
             +-----+-----+                   +-----+-----+
             |           |                   |           |
          Alice's     Carol's             Bob's       Dave's
           VTXO        VTXO                VTXO        VTXO
          key A       key C               key B       key D
                                    (offline, signs nothing)
```

Each CTV step is one transaction, fixed by the hash in the output it spends. A tree output moves into the next transaction by CTV; after expiry T, the server key S can sweep it. A VTXO output is spent by owner and server together; after delta, the owner exits alone.

Bob’s branch is two CTV steps from the on-chain root. The same holds for every VTXO in the tree.

## Receiving while offline

Bob, offline, can receive in two ways. In both, the only thing he contributes is his key B, which is in his Ark address.

**A payment in a round.** Alice pays Bob through the server.

1. Alice asks the server to pay Bob in the next round. She gives up her old VTXO (forfeits it) as in today’s Ark.
2. The server builds the round’s tree with a VTXO for Bob’s key B, commits every step with CTV, and confirms the round transaction on-chain. Bob signs nothing.
3. The server, or Alice, keeps Bob’s branch: the transactions from the round output down to his VTXO. Bob fetches it when he is back online.

**Direct issuance.** Alice creates Bob’s VTXO herself, without the server.

1. Alice takes the Ark’s S and delta and picks an expiry T.
2. She builds the tree herself, with one VTXO for Bob or many for many users, and funds its root with an ordinary on-chain transaction.
3. She sends Bob his branch. Once the funding transaction confirms, Bob holds a VTXO like any other.

Roose describes this as how onboarding into an Ark works with CTV, and suggests exchanges or DCA services could pay many users from one funded tree ([source](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528)).

## What the receiver checks

Back online, Bob trusts his VTXO only after checking every step of his branch himself. He confirms that:

1. The root output is on-chain, with enough confirmations.
2. Each transaction in the branch matches the CTV hash H committed in the output it spends.
3. Each tree output’s key is the NUMS internal key with exactly the two leaves above, using the Ark’s S and an expiry T he accepts. No other spending path exists.
4. His VTXO output uses his key B, the Ark’s S and delta, and the amount he expects.
5. T leaves him enough time to refresh or exit.

After that he has the same two choices as any Ark user: refresh with the server before T, or exit alone by broadcasting his branch and waiting delta.

## Fees and relay

Tree transactions are fixed in advance, and H commits to every output, so nobody can add a fee input or change an amount later. Each tree transaction therefore pays a small fee itself and carries an anchor for raising it:

- its own fee, at least the minimum relay fee, so it is accepted on its own;
- one pay-to-anchor (P2A) output of 240 sats, the P2A dust threshold under default settings. Whoever broadcasts the transaction spends the anchor in a child transaction that adds fee if needed (CPFP), and keeps the 240 sats.

Tested on regtest under Knots’ default relay policy: such a tree transaction was accepted on its own, its fee-paying child was accepted, and both relayed to a peer, as version 2 or version 3 transactions. A zero-fee tree transaction with a zero-value anchor, the design used with Core’s relay policy, was rejected under default Knots policy. It relayed only with `-mempooltruc=enforce` or Core’s policy.

An exit costs one transaction per tree level, each with its fee child. Deeper trees cost more to exit, and each level’s fee comes out of the tree’s value.

## Limits and trust

CTV removes the need for the receiver’s signature. It does not change expiry, liquidity or data availability.

- **Expiry still applies.** Bob must come online before T to refresh or exit, or the server can sweep his VTXO. Refreshing for an owner who stays offline is out of scope.
- **Bob needs his branch.** Without the transactions down to his VTXO he cannot exit. The server and the sender can both hand them over, and a careful sender does.
- **The server cannot take Bob’s VTXO before T.** Before expiry, a tree output can only move into its committed next transaction.
- **Paying in a round works as today.** Forfeits, connectors and the server’s liquidity are unchanged; CTV only replaces the receivers’ signatures in the tree.
- **Nothing before activation.** Until CTV is active, `<H> OP_CHECKTEMPLATEVERIFY` is a NOP that anyone can satisfy. Fund real trees only after activation; test on regtest or a custom signet.

## Fit with the RDTS rules

The construction stays within every RDTS rule that touches it.

| RDTS rule | In this construction |
| --- | --- |
| No OP\_IF in tapscript | Each spending path is its own leaf. |
| Script tree at most 7 levels deep | Two leaves per tree output, one per VTXO output. |
| Pushed elements at most 256 bytes | Hashes and keys are 32 bytes, signatures 64. |
| Taproot annex invalid | No annex is used. |
| New outputs at most 34 bytes | P2TR outputs are 34 bytes, P2A outputs 4. |
| No new witness versions (P2A exempt) | Only P2TR and P2A outputs. |
| No OP\_SUCCESS opcodes | CTV redefines OP\_NOP4, not an OP\_SUCCESS opcode. |

## Design choices

| Choice | In this design |
| --- | --- |
| Where CTV is used | Only in tapscript leaves. Nothing here needs CTV in legacy or segwit v0 script. |
| Tree transaction format | Version 2 or 3, nLockTime 0, nSequence 0 on its one input, all committed in H. |
| Fees | Each tree transaction pays at least the minimum relay fee and carries a 240-sat P2A anchor. |
| Cooperative path | Key path: MuSig2 of the owner’s key and S. |
| Exit delay (delta) | Set by each Ark server; about a day, as in Roose’s example. |
| Expiry (T) | Set by each Ark server; weeks, long enough for users to come back and refresh. |
| Getting the branch to an offline receiver | The sender sends it with the payment; the server also keeps a copy the receiver can fetch. |

## Sources

- Steven Roose, [The Ark case for CTV](https://delvingbitcoin.org/t/the-ark-case-for-ctv/1528), Delving Bitcoin, March 2025
- [BIP 119: OP\_CHECKTEMPLATEVERIFY](https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki)
- `doc/ctv.md` in the `29.x-knots-ctv` branch: CTV rules on this chain and how they fit RDTS
