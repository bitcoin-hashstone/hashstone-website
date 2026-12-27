---
subtitle: A proposal to safeguard Bitcoin from an ECC break with minimal risk.
updated: Dec 27 2026
---

An important step for Bitcoin is generalizing its security beyond the lifetime of a
single crypto system. While we are not aware of any substantiated evidence for an ECC
break, caution and planning are still reasonable.

**Hashstone** is a proposal that prepares Bitcoin for the possibility of an ECC weakness
in the least invasive way.  It is an alternative to [the Waystone
proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) by
other Bitcoin developers.

Our view is that Bitcoin would be better served by a smaller, simpler proposal that
gives users more flexibility to manage a potential migration to new crypto systems.

A chief goal is to retain the existing security guarantees and
functionality of Bitcoin in a new context where hash-based signature schemes can be
used in an opt-in manner for **additive security**.

**Note:** Hashstone is [hashcover.org](https://hashcover.org) with the addition of the
521r curve. The addition comes after significant community demand for additional
ECC options.

## Philosophy

1. The right approach is the most minimal change that solves for a possible secp256k1 failure.
2. secp256k1 could still be very useful even under weakened security.
3. P2MR is a useful concept in its own right.
4. Making use of a hash-based signature scheme or a larger ECC system should not
   require users to adopt new, unrelated assumptions or rules.

## Details

Hashstone is a simple proposal that implements three changes in Bitcoin:

1. Pay-to-merkle-root (`P2MR`): a way to
   efficiently hide script trees under a hash
   ([BIP-360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)).
2. [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md)
   signature verification: a compact hash-based signature
   scheme that is quantum-resistant.
3. P-521 curve verification will be added to
   `CHECKSIG` et al. in tapscript leaf version `0xc2` using a Schnorr-based secp521r1
   signature scheme (66-byte public keys and 132-byte signatures).

There will be no other major changes included in the proposal.

## Roadmap

- Review the initial implementation and accompanying BIPs
    - BIPs: [`bitcoin-hashstone/bips`](https://github.com/bitcoin-hashstone/bips/pull/4)
    - Implementation: [`bitcoin-hashstone/bitcoin`](https://github.com/bitcoin-hashstone/bitcoin/pulls),
      [`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin)
- Test comprehensively
- Wait for more information / community consensus

## Differences from Waystone {#whats-wrong}

[The Waystone
proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789),
is an alternate soft-fork design that also attempts to prepare for a possible secp256k1
weakness.

There are a number of philosophical differences between the two proposals that are
important to highlight.

### Standalone secp256k1

Hashstone allows standalone secp256k1 usage in P2MR. 

Waystone on the other hand requires every P2MR key to include secp521r1, SHRINCS, or a
hybrid of those. Its changes effectively retire standalone secp256k1 in new output types, despite
the fact that there are currently no known weaknesses with Bitcoin's existing ECC
scheme.

We believe it's important to give users full, unconstrained access to the existing
crypto primitives (libsecp256k1) for a few reasons.

The most utilitarian is that one highly economical mode of both (i) protecting from a
libsecp break and (ii) making efficient chain use is to have a P2MR output with a
secp-alone leaf and then an alternate leaf that is some combination of 521r and/or
SHRINCS.

Provided the user is not reusing addresses, this allows them to spend bitcoin as they do
today -- with a highly efficient signature scheme -- while having fallbacks to
different crypto systems which are allegedly harder to attack but have larger witness
sizes.

Preserving secp256k1 in the new output types also allows existing L2s and wallets to
easily port into the new output type, while adding defensive crypto leaves.

Bringing k1 along also ensures that future consensus participants can't incidentally
retire Bitcoin's original crypto system by, for example, freezing "old, unsafe"
output types.

We believe that if users want to make use of k1, it should remain their choice to do
so. There is no strong technical benefit or complexity argument for removing it from
the new scripting environment.

### Familiar verification opcodes

Hashstone extends signature check verification semantics in a way that is cohesive with
existing script design and usage. In [leaf version `0xc2`](https://github.com/bitcoin-hashstone/bips/blob/hashstone/bip-tapscript-c2.md),
we simply "overload" `CHECKSIG`, `CHECKSIGVERIFY` and `CHECKSIGADD` to differentiate
verification behavior based on public key size. A 32-byte key is a secp256k1 key,
a 48-byte key is a SHRINCS key and a 66-byte key is a P-521 key.

This leaf version works in both P2TR and P2MR and allows stack elements of up to
6,000 bytes to accommodate SHRINCS signatures. We leave `0xc0` unchanged and add
no new opcodes.

Waystone, on the other hand, defines "blessed" combined key and signature types for
P-521 + SHRINCS and for variants that add secp256k1. We find this to be needlessly
[complicated and constrained](https://x.com/reardencode/status/2134317495909769548).

### Why not just stay on existing output types?

One response from advocates from the original proposal is "if you don't like the new
proposal, why not just continue to use existing output types?"

There are real penalties in "staying behind," especially if a given user is concerned
about the potential for weakened ECC, but doesn't agree with the original proposal's
philosophy.

Staying on segwit v0 means staying on ECDSA, and losing all Taproot's benefits for
Arks, security vaults, inheritance, and so on. ECDSA also has much weaker security
proofs than Schnorr.

Staying on taproot while others move to the new output type splits the anonymity set in
two, worsening privacy for everybody. It also means being more exposed to
steady-state ECC weaknesses, since the top-level key is not covered by a hash.

Bitcoin development discussion has also historically favored only adding new
script capabilities to the latest output types. It is possible that segwit v0 and v1
will be considered "legacy" after a proposal like this merges, which would force users
onto highly constrained usage semantics if they want to benefit from future
improvements.

### A simpler path

We believe that simply giving users an additional ECC option and SHRINCS
verification in the familiar Bitcoin script context has a number of benefits: it
simplifies this change, wallet implementors retain optionality, and any number of
existing scripting capabilities can make use of P2MR.


## Implementation philosophy {#implementation}

We have prepared an implementation of the proposal based upon the Bitcoin Core
repository, and have implementations in
[`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin) and
[Libbitcoin](https://github.com/libbitcoin/libbitcoin-system) as well.

## Links

Code and documentation artifacts are currently in flux as they are being transitioned
over from Hashcover.

- [`bitcoin-hashstone/bitcoin`](https://github.com/bitcoin-hashstone/bitcoin/pulls):
  the implementation, a branch of Bitcoin Core
- [`bitcoin-hashstone/bips`](https://github.com/bitcoin-hashstone/bips/pull/4):
  draft BIPs
- [`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin): a second implementation
- [`libsecp521r1`](https://github.com/rbitcoin-org/libsecp521r1): P-521 curve
  implementation
- [`libbitcoin-system#2278`](https://github.com/libbitcoin/libbitcoin-system/pull/2278):
  Hashstone support in Libbitcoin
- [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md): the
  signature scheme specification
- [Hashstone discussion](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835):
  the Delving Bitcoin thread for this proposal
- [Waystone proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789):
  the Delving Bitcoin thread this work responds to
- [hashcover.space](https://hashcover.space): block explorer for SHRINCSnet, the
  Hashstone signet
- [GitHub](https://github.com/bitcoin-hashcover): everything else

## Get involved

If you are an engineer with strong PoW on (or near) a Bitcoin implementation,
we'd love your help editing BIPs, testing implementations, and building
infrastructure.  Get in touch.

::: sigs
- [@reardencode](https://github.com/ReardenCode)
- [@jamesob](https://github.com/jamesob)
- [@jonatack](https://github.com/jonatack)
- [Francis Pouliot](https://x.com/francispouliot_) (for [BULL](https://bullbitcoin.com))
- [@benthecarman](https://x.com/benthecarman)
- [@evankaloudis](https://x.com/evankaloudis)
- [@portlandhodl](https://github.com/portlandhodl)
- [@darioAnongba](https://github.com/darioAnongba)
- [Hugo](https://x.com/hugomofn) (for [nunchuk_io](https://x.com/nunchuk_io))
:::
