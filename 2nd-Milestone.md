# Proposal

**Status**: Proposal

**Goal**: Improve MVP and its robustness

**Dates**: November 2023 - January 2024

**Budget**: 12K + 5K optional

## Tasks

_Integrate IPA and multiproofs to commitments (9 days)_

Current implementation rollup commitments recursively leading to different commitment hashes at internal leaves.
It will not be admissible on testnet, as other clients use a different scheme by now.
Therefore, we need to integrate the latest commitment scheme to Besu as well:

  * (3 days) Wrap in the nativelib a new commit function for rolling commitments up the trie using the latest scheme (IPA, multiproofs, ...)
  * (2 days) Wrap/implement sparse versions of commit function to allow for quick updates.
  * (2 days) Wrap ser/des for commitments to communicate with Java.
  * (2 days) Integrate a new HashVisitor with proper logic.


_Implement proofs on Besu client (7 days)_

Major point missing from the MVP. Verkle uses a different commitment than Merkle Tries.
Consensus client sends block data to the execution client. The later must be able to verify
 must be reimplemented in accordance to the commitment scheme used:

  * (4 days) Implement communication on Java side: receiving witness data, passing it to nativelib.
  * (3 days) Wrap in the nativelib a function to open proofs given commitment + witness
  

_Interact with Flat Database (8 days)_  

Having all account data into a single Verkle Trie has implications on the flat database management.
With Verkle Tries, bytecode is spread through the leaves. The way to acquire that data is different.

  * (3 days) Investigate the implications of verkle tries on flat database updates, checks and retrieval.
  * (5 days) Implement required modifications
  
  
_Support for testing on Testnet (6 days, optional)_

Testnets are being mounted for Verkle Tries clients.
Integrating with testnet is the a necessary step toward acceptance.
Testing on testnets can be done in several steps: following the chain, verifying integrity, executing transactions, optionaly even validating blocks and proposing new blocks.
This task will most probably need several iterations.


_Standardize and exhaustive Verkle tests (4 days, optional)_

Each client develop with there own tests. Making a set of good reference tests independent of testnet can help in faster and safer development.

  * (1 day) Format specification for Tries and proofs ser/des
  * (2 days) Specification of exhaustive testcases
  * (1 day) Implementation
