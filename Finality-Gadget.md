**What**: BFT signs periodically PoW block headers, certifying the canonical chain. No other forks can exist after.

**Why urgent**: facilitate post TGE PoW block reward validation at the token layer based on UTB as the trust anchor.

### Process

Each BFT node runs a local/trusted PoW node. Has direct access to it.
1. BFT node thinks it is time to generate a PoW finality certificate (assumption: not every PoW block has to be certified)
2. Moves back some blocks from PoW head until stable enough block
3. includes the block's hash in BFT block proposal, and block number as justification
4. other nodes agree/disagree
5. once final, the UC is persisted WHERE? Options below:

### Implementation 1:

BFT nodes have persistent storage, managed like a blockchain (just like UTB). Finality Gadget certificates are stored there.
  - Option 1. BFT nodes store entire PoW chain, serve it up to the point where gadget certificate is available. BC is served WITH cert. Internally, there can be forest of forks.
  Anyone wanting to spend block rewards must get a chain from block reward to nearest gadget cert from there.
  - Option 2. Just gadget UCs stored there (skipping not certified PoW blocks)
  - Option 3. Certify all PoW block headers
  - Option 4. Full BFT blockchain. Lots of overhead (there are thousands of BFT UCs per 1 PoW block)

### Implementation 2:

PoW nodes are active and try to certify their blocks; does not make much sense as the gadget certificates must be distributed to all PoW nodes, but not with mined blocks, as a 2nd wave of broadcast. BFT validate and certify and return cert to asking PoW node.


### Implementation 3:

Run finality gadget as a BFT Core partition (FP). ~Every BFT node is this partition's node (and has access to trusted PoW node). There must be majority agreement at partition level. All final PoW blocks stored and certified.

Minimal change - storage, signing by BFT nodes comes for free.

### Implementation 4:

Anyone who wants to mint L3 token based on L1 reward must certify the mint tx by itself (dropping the general purpose finality gadget).
- Option 1. Minter can request certification by any BFT node; then we do not need storage by BFT. BFT nodes consult their trusted PoW nodes before certifying. Must be idempotent and spam protected interface.
- Option 2. Using EVM (a (builtin) contract validates PoW etc.)
- Option 3. Using special partition (basically hardcoded functionality of EVM, thus not useful)
