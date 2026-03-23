1. No backwards compatibility, minimal payload $h_\mathsf{tx}$ (the value in k-v store) BUT with possible extensions - see atomic swap
2. depth 256 is fine, no need for extra "hash id" layer overhead; also let's assume this is max depth so that more efficient data types can be used
3. extra hashing rule to simplify consistency proofs - get rid of Nx opcode, see https://github.com/ristik/ndsmt-experiments/blob/0754a7a702079b0bddda131bf07ba7b593efd4cd/ndrsmt.py#L62
4. Secure the tree topology **by leaves**:
   - for leaves, we hash in entire key instead of just path segment till the next parent internal node,
   - for internal nodes we do not hash in its 'address' or path segment till parent, it is just h(left, right))

  The result: 
   - non-deletion proof opcodes BL, BNS will go away
   - simpler cleaner security-critical code
   - no CBOR encoding for internal node hash calculation

       Caveat: inclusion/non-inclusion proofs need to encode node positions. 256-bit bitfield is best; alternatively a 8-bit level can be added to every sibling (simpler, less efficient) 
       prototype: https://github.com/ristik/ndsmt-experiments/blob/main/ndrsmt2.py
   
5. (non-breaking change - can be done anytime later) Less user hostile flow. Currently: submit tx certification request in blind, and then later poll for inclusion proof). The goal: fail faster, provide deterministic outcome, and maybe avoid polling overhead with callback or long session.