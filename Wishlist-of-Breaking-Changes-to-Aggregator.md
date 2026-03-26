1. No backwards compatibility, minimal payload $h_\mathsf{tx}$ (the value in k-v store) BUT with possible extensions - see atomic swap
2. depth 256 is fine, no need for extra "hash id" layer overhead; also let's assume this is max depth so that more efficient data types can be used
3. change to SMT format, new consistency proof and inclusion proof format, see ndrsmt3o.py
 
       prototype: https://github.com/ristik/ndsmt-experiments/
   
5. (non-breaking change - can be done anytime later) Less user hostile flow. Currently: submit tx certification request in blind, and then later poll for inclusion proof). The goal: fail faster, provide deterministic outcome, and maybe avoid polling overhead with callback or long session.