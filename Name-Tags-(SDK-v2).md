# Name Tags

The following provides just enough functionality to replicate the Name Tag experience in the Agentsphere appliation. Full treatment in the paper<sup>[1](#footnote1)</sup>.

> [!NOTE]
> Name Tags is not part of the Token SDK. No interoperability with v1 state-transition-sdk's is needed. This page documents only a specific usage pattern of the "v2" Unicity Token SDKs.

> [!NOTE]
> Name Tags do not require specific changes in Unicity Aggregator.


Name Tags are used for better UX, where instead of entering the entire recipient's address (i.e., a predicate with parameters), a short and memorable name suffices. Every name is reserved to the 1st requestor.  Names belong to a hierarchical namespace system. Every interoperable network should have its own distinct namespace.

## Generating a Name Tag Token

This reserves the name to the requestor.

Name Tag Tokens have specific token type ID. See https://github.com/unicitynetwork/unicity-ids .

Token ID is derived deterministically from a common prefix, namespace separator, and desired name. For example:

```
    TokenID := H('UNICITY_NAME/' || namespace || '/' || name)
```

where `H()` is a cryptographic hash function and `||` is concatenation. Namespace levels are separated by the forward slash symbol (`/`). No name is allowed to contain `/`. The names are UFT-8 encoded in NFC normal form. Before hashing and searching, unicode case folding is applied, making the names functionally case insensitive, but retaining their user-provided case styling for displaying purposes. The TokenID is used for minting the new token as usual.

After minting, or before requesting an incoming transaction, the Name Tag Token is pushed to application specific directory<sup>[2](#footnote2)</sup>.

## Sending a transaction to a Name

1. The sender starts with obtaining the recipient's name, it can be any off-band channel, online or offline.
2. Next, a Name Tag Token is obtained from the directory service (application specific).
3. Sender validates the token and verifies if its TokenID matches the name.
4. Sender obtains the recipient's public key from the token
5. Sender generates a locking predicate (application specific type) for the recipient
6. Sender creates a transaction to the recipient
7. Sender delivers the token to the recipient; application specific channel.

## Receiving

Not specific to Name Tag usage

---

<a name="footnote1">1</a>: Paper (in progress, not yet public, contributions welcome): https://www.overleaf.com/project/696e24106ca11d2686dcf802 , this covers full token lifecycle, revocation, privacy, hoarding prevention etc.

<a name="footnote2">2</a>: e.g., https://github.com/unicitynetwork/sphere/blob/e5752c729da973759cc395c87c60ab168d49a297/src/components/wallet/L3/services/NametagService.ts#L98
