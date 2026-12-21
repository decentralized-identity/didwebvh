## Security Considerations

This section follows the guidelines in [[spec:RFC3552]] and addresses the security requirements for all DID operations defined in the `did:webvh` method specification. It draws on the method-specific characteristics of `did:webvh` while aligning with the [[spec:DID-CORE]] requirements in [DID Core 7.3](https://www.w3.org/TR/did-core/#security-requirements).

### Threats and Attacks

Implementations of `did:webvh` **MUST** mitigate the following classes of attack for all DID operations:

- **Eavesdropping** — All network communication (e.g., retrieval of `did.jsonl`, `witness.json` files, or other DID-associated resources) **SHOULD** be performed over TLS (HTTPS). Plaintext HTTP **MUST NOT** be used except for testing or non-production deployments where confidentiality is not required. This requirement is not unique to the `did:webvh` method; its application here is as with general web traffic. The verifiability of `did:webvh` ensures that tampering with the contents of individual log entries is detectable; TLS protects against passive observation and other network-based risks.

- **Replay attacks** — Implementations **MUST** verify the DID Log (including monotonic progression and referenced hashes) and reject logs that do not verify as outlined in the [Read](#read-resolve) section of this specification.

- **Message insertion, deletion, and modification** — Each DID Log entry and witness file is integrity-protected using cryptographic signatures. Implementations **MUST** verify the DID Log and reject any log that fails verification as outlined in the [Read](#read-resolve) section of this specification.

- **Truncation or withholding of log entries** — An attacker (or misconfigured intermediary) could serve an older-but-valid prefix of the DID Log, truncating newer entries and presenting a stale DID state.
  - **Mitigations (non-exhaustive):**
    - **Resolver cache-and-compare:** Resolvers **SHOULD** remember the latest `versionId` previously observed for a DID and **SHOULD** warn or fail resolution when presented with a truncated log.
    - **Witness verification:** Where DID Controllers utilize witnesses, resolvers **MUST** verify that all entries are properly witnessed according to the [Witness Verification](#did-witnesses) section of this specification. Notably, witness proofs of unpublished or truncated entries **MUST** be ignored.
    - **Multi-source resolution:** Resolvers **MAY** attempt retrieval from multiple [`did:webvh` Watchers](#did-watchers) and detect divergence in latest entries.
    - **End-to-end TLS:** While signatures detect per-entry tampering, use of TLS **SHOULD** be enforced to reduce opportunities for active truncation in transit.

- **Denial of Service (DoS) and amplification** — A malicious or compromised DID
  Log server could attempt to exhaust resolver resources by serving
  pathologically large log files, or by holding a connection open and streaming
  log entries indefinitely. This risk is most acute for resolvers that encounter
  previously-unseen DIDs on behalf of their clients — for example, a service
  that performs DID resolution in onboarding new users. In such cases an
  attacker need only find a service that will pass their DID through to a
  resolver on their behalf.

  - The one second `versionTime` monotonicity requirement provides a natural constraint on log length — a log file with implausibly rapid `versionTime` progression is likely malformed and resolvers are advised to reject it. However this does not fully prevent the attack, as a patient attacker can pace log entry generation to match valid `versionTime` increments.

  - Resolvers are advised to require a `Content-Length` header in HTTP responses before processing begins, allowing them to determine file size upfront and reject oversized logs before expending processing resources. The presence of HTTP range request support (`Accept-Ranges: bytes`) is a useful positive signal that a server is serving a static resource rather than dynamically generated content. Regardless of server behavior, since a declared `Content-Length` cannot itself be relied upon as a security guarantee, resolvers are advised to apply the following defensive practices:

    - Apply a maximum byte limit on log file retrieval, terminating the connection if exceeded regardless of declared `Content-Length`; treat absence of `Content-Length` as grounds for a more conservative limit or outright rejection
    - Apply a hard timeout on the entire fetch-and-process operation for a single resolution request
    - Apply rate limiting on resolution requests, particularly for previously-unseen DIDs
    - Apply concurrency limits to bound the number of simultaneous resolution operations

  - The subjective elements of these limits (e.g., what constitutes "excessively large" or "repeated") are best established through community or ecosystem governance. These mitigations are standard HTTP service hardening practices and are not unique to `did:webvh`.

- **Man-in-the-middle (MitM)** — HTTPS and signature verification of DID Log entries and witness proofs protect against undetected modification of individual entries. Risks specific to withholding or truncation are addressed in **Truncation or withholding of log entries** above. Use of TLS further ensures server authenticity and reduces opportunities for active interference.

- **Conflicting parallel updates / split view** — Multiple authorized updates from the same parent entry can produce divergent logs. Publication components **MUST** enforce monotonic extension of the current tip; witnesses **MUST NOT** sign more than one child of the same parent; consolidation of `witness.json` **MUST** fail on conflicting branches. Resolvers **SHOULD** cache the highest observed version/hash and **SHOULD** detect/warn on older branches; Watchers **SHOULD** detect and report divergence across sources.

- **Other attacks** — The required `did:webvh` verification process mitigates downgrade attacks on cryptographic algorithms and prevents poisoning of log or witness files, since unauthorized changes fail signature verification. Verification does not, however, address availability risks; implementers **SHOULD** consider operational measures (e.g., [watchers](#did-watchers) and well-known web techniques) to improve resilience.

- **Misleading prior-domain association** — A DID may be ported from a domain it never actually used, creating a false impression of association with that domain. Mitigation: resolvers and clients **MUST** ignore prior domain components when evaluating the DID, as described in [Unique Assignment of DIDs](#unique-assignment-of-dids).

The use of DNSSEC [[spec:RFC4033]], [[spec:RFC4034]], [[spec:RFC4035]] is essential to prevent spoofing and ensure authenticity of DNS records.

### Residual Risks

Residual risks include:

- Compromise of the web hosting infrastructure serving the DID resources.
  - While this can impact access to the DID Log and associated files, it does not compromise the integrity of the log entries themselves, nor the verifiability of the DID.
- Compromise of controller private keys.
  - [Committed next keys](#next-key-hash-generation-and-verification) limit this risk: a key committed in `nextKeyHashes` but not yet used is not revealed, and a key that has signed can sign again only until the [[ref: DID Controller]] sets a new `nextKeyHashes` that does not list it. While a key that has signed remains authorized, an attacker that steals its private key can sign an entry that sets a `nextKeyHashes` of the attacker's own, and so take control of the DID. Setting a new `nextKeyHashes` in every entry leaves a key that has signed an entry with no further use, so that the theft of its private key does not put the DID at risk.
  - Additional good security practices **SHOULD** also be followed, such as using hardware security modules (HSMs) or secure enclaves for key storage, enforcing strong access controls, maintaining secure backups of critical keys, and performing regular key rotations.
- Weaknesses in underlying cryptographic algorithms after deployment.
- Misconfiguration of cache control or TTL values.
- Implementation errors in DID resolvers or controllers.
- Resolvers operating in contexts where they may encounter large numbers of previously-unseen DIDs — such as open verification services — face elevated resource exhaustion risk and are advised to implement rate limiting and monitoring for abusive resolution patterns, with the ability to block offending sources.

### Integrity Protection and Update Authentication

All DID operations (create, update, deactivate) are integrity-protected by the cryptographic verification of [[ref: DID Log entries]]. Update authentication is provided by verifying the [[ref: DID Controller]]'s proof(s) against the keys authorized for the entry: the keys bound into the [[ref: SCID]] for the first entry, or a key whose hash is in the active `nextKeyHashes` (see [Authorized Keys](#authorized-keys)).

Because a `did:webvh` DID document and its associated log entries are self-certifying, they can be verified and trusted regardless of how they are retrieved — whether directly from the host, via a cache, through a CDN, from a [DID Watcher](#did-watchers), or via a trusted resolver service. The verification process ensures authenticity and integrity independent of the transport channel.

### Authentication Characteristics

The authentication of DID updates is based on possession of the private keys associated with the keys that sign the first entry, which are bound into the [[ref: SCID]], and the keys committed in `nextKeyHashes`. The security of the DID therefore depends on the strength of these keys, their secure storage, and the cryptographic algorithms used.

### Unique Assignment of DIDs

In `did:webvh`, uniqueness of a DID is based on the [[ref: self-certifying identifier]] (SCID) generated at the inception of the DID. The SCID is cryptographically bound to the DID Controller’s keys and ensures that no two independently created DIDs can have the same identifier.

The DNS portion of the DID is used solely for discovery of the DID Log and associated files; it is not used for verification of DID control. Further, the DNS name does not need to be owned or directly controlled by the DID Controller. For example, a DID can be published within a namespace provided by a hosting platform (e.g., a GitHub repository or pages site) that serves static files over HTTPS. In such cases, platform policies and HTTPS server authentication are relied upon for access and integrity at the transport layer, while DID verification is provided entirely by the SCID and verifiable history of the DID.

A `did:webvh` identifier may include a domain component that was never actually used to host its DID Log, before being moved — via the [did:webvh portability](#did-portability) capability — to a different domain under the [[ref: DID Controller]]’s control. This creates a potential for misleading claims of association with the original domain. To prevent this, resolvers and clients of resolvers **MUST** ignore any prior domain components when evaluating the history or trustworthiness of a `did:webvh` DID; only the current hosting location and its associated verifiable history are relevant. In addition, where the [[ref: DID Controller]] publishes a [`/whois`](#common-did-url-path-services) DID URL service, it **SHOULD** be used to obtain attestations about the DID and [[ref: DID Controller]] from relevant authorities.

### Endpoint Authentication

DID resource retrieval endpoints **MUST** be authenticated using TLS server authentication. Self-signed certificates **SHOULD NOT** be used in production. This requirement is not unique to the `did:webvh` method; it applies to all web traffic. While the verifiability of `did:webvh` ensures that any tampering with the contents of individual log entries is detectable, TLS provides additional protection against active network attacks (including truncation or withholding) and ensures the authenticity of the server providing the DID resources.

### Resolver Transport Hardening (SSRF and Network Boundary)

A `did:webvh` resolver acts as an HTTP client on behalf of an untrusted DID string — a Server-Side Request Forgery vector without explicit safeguards. Resolvers **MUST**:

1. **No automatic redirects.** Do not auto-follow HTTP 3xx responses when fetching `did.jsonl` or `did-witness.json`. If redirect-following is an opt-in, re-apply every check below at each target.
2. **IP-literal rejection.** Reject IPv4/IPv6 literal hosts (a) by validating the unencoded ASCII domain and excluding numeric final labels as specified in [Method-Specific Identifier](#method-specific-identifier), and (b) after DNS resolution. Default deny: loopback (`127.0.0.0/8`, `::1`), private (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`), link-local (`169.254.0.0/16`, `fe80::/10`). Dev opt-ins permitted but off by default.
3. **Case-insensitive port separator.** Per [[spec:rfc3986]] §2.1, both `%3A` and `%3a` **MUST** be recognized as a port separator.
4. **Domain percent-encoding.** No other percent-encoding is permitted in the domain name.
5. **Re-validate paths after decoding.** All path checks apply to decoded values. Percent-encoded traversal sequences (`%2E%2E`, `%2e%2e`) **MUST** be rejected after decoding.
6. **Response size cap.** Enforce a max size for both files, no smaller than the sizes in [Size limits](#the-did-log-file) (20 MiB for `did.jsonl`, 1 MiB for `did-witness.json`), terminating the transfer if it is exceeded regardless of any declared `Content-Length`. For a compressed response, the cap applies to the decompressed size, and decompression **MUST** stop as soon as it is exceeded. Check `Content-Length` first (for a compressed response, it is the compressed size); treat its absence as grounds for checking the size more strictly as the body is read.
7. **Operation timeout.** Enforce a wall-clock timeout on the complete resolution. Suggested default: 30 s.
8. **HTTPS only.** Reject any non-`https` scheme, including after a redirect.
9. **No localhost in production.** Do not issue requests to `localhost`, `127.0.0.0/8`, `::1`, or names resolving to them. Test opt-ins off by default.

These are standard SSRF defences; stated normatively here because all four reviewed implementations were vulnerable to at least one of (1)–(4).

### Network Topology

Unlike DLT-based DID methods, `did:webvh` relies on web infrastructure and does not require peer-to-peer networking. However, implementations relying on CDN caching or load balancers **MUST** ensure these intermediaries do not serve stale or tampered DID data.

### Cryptographic Protection

The following data is protected:

- **DID Log entries** — Signed by the DID controller's keys.
- **Witness proofs** — Signed by witness nodes’ keys.

These signatures provide integrity and update authentication but not confidentiality; DID Log entries are public.

Secret data (e.g., controller private keys, witness private keys, random seeds) **MUST** be protected in secure storage and never exposed in the DID Log.

### Signature Implementation

`did:webvh` uses standard [[ref: Data Integrity]] proof mechanisms for signing DID Log entries and witness proofs, as defined in the cryptographic suite used. Implementations **MUST** follow the suite’s signature generation and verification requirements.

### International Domain Names

`did:webvh` supports internationalized domain names by carrying them in the
DID as IDNA2008 A-labels, as specified in
[International Domain Names](#international-domain-names). Conversion from
U-labels takes place once, when the [[ref: DID Controller]] creates the DID.
Resolvers treat the domain as opaque ASCII and apply no IDNA processing.
This removes any dependence of resolution on the IDNA implementation of the
resolver's platform, so every conforming resolver retrieves the
[[ref: DID Log]] from the same HTTPS URL.

Internationalized domain names make homograph attacks possible: visually
confusable domain names that differ in their A-labels. Two such DIDs are
different DIDs with different [[ref: SCIDs]], and resolution cannot confuse
one with the other. A person shown the Unicode display form, however, might.
Software that displays U-labels **SHOULD** apply the confusable and
mixed-script detection in [[spec:UTS39]], **SHOULD** follow the guidance on
IDN display in [[spec:RFC5890]], and **SHOULD** make the A-label form
available for inspection.

[[ref: DID Controllers]] **SHOULD** confirm, before creating a DID on an
internationalized domain, that the A-label host name they derived is the one
registered in the DNS and named in the TLS certificate of the publishing
server. A host name derived with a different UTS #46 profile can be a
different domain.

### Cross-Origin Resource Sharing (CORS) Policy Considerations

To support scenarios where DID resolution is performed by client applications running in a web browser, the file served for the [[ref: DID Log]] needs to be accessible by any origin. To enable this, the [[ref: DID Log]] HTTP response MUST include the following header:

`Access-Control-Allow-Origin: *`

### Publishing parallel `did:web`

`did:webvh` implementers that consider [publishing parallel `did:web` DID](#publishing-a-parallel-didweb-did) **SHOULD** evaluate
security impact from losing added security properties of `did:webvh`
and refer to [did:web Security and Privacy Considerations](https://w3c-ccg.github.io/did-method-web/#dns-considerations) for additional guidance.

### Post Quantum Attacks

A sufficiently capable quantum computer is expected to be able to calculate
the private key of an elliptic curve key pair, such as an Ed25519 key used with
the `eddsa-jcs-2022` cryptosuite, from its public key. An attacker able to do
so could use any public key it sees to sign an update to the DID.
[[ref: ML-DSA]] keys, used with the post-quantum cryptosuites permitted by
v2.0, are designed to resist such attacks. The exposure described in this section
applies to Ed25519 keys.

`did:webvh` commits, by hash in `nextKeyHashes`, to the keys that can sign
later entries. This technique, known as [[ref: key pre-rotation]], limits
this threat for the keys that authorize updates, when the
[[ref: DID Controller]] sets a new `nextKeyHashes` in every entry signed
with such a key, as this specification recommends:

- A key that can sign the next [[ref: log entry]] is published only as a hash,
  in the active `nextKeyHashes`. Calculating a public key from
  its hash is not expected to become feasible with a quantum computer, so the
  attack cannot start until the key is revealed.
- A key is revealed only when it signs an entry. If that entry sets a new
  `nextKeyHashes`, the key is no longer authorized, and, as a
  [[ref: used key]], it can never be committed to again. Calculating its
  private key therefore does not let the attacker extend the
  genuine [[ref: DID Log]].

A [[ref: DID Controller]] that omits `nextKeyHashes` from an entry signed
with such a key leaves the revealed key authorized to sign the next entry,
so an attacker that calculates its private key could extend the genuine
[[ref: DID Log]]. A post-quantum key is not exposed to this attack, so it
can sign many entries, which is why this specification recommends a new
`nextKeyHashes` only for entries that have no post-quantum proof. This
addresses only the quantum attack: while a key that has signed remains
authorized, theft of its private key still lets an attacker take control
of the DID, as described in [Residual Risks](#residual-risks).

Some exposure remains:

- **Alternative entries signed with revealed keys.** Each published entry
  reveals the key that signed it. An attacker that calculates that private key
  can sign a *different* entry in the same position, starting an alternative
  log that replaces the genuine entry and every entry after it. In the
  alternative log the key is still authorized, so the entry verifies, and
  committing to the next keys does not prevent this. The same applies to an entry
  that has been shared, such as with [[ref: witnesses]], but not yet
  published. For resolvers to use the alternative log, the attacker would
  also have to:
  - obtain write access to the web location of the [[ref: DID Log]] and
    replace the published log, and
  - if [[ref: witnesses]] are active, provide the threshold of witness proofs
    for the alternative entries, which an attacker able to calculate private
    keys can do by calculating the witnesses' private keys as well (see
    below).

  A replaced log can be detected by [[ref: watchers]] and others holding a
  copy of the earlier log, whose entries diverge from it.
- **Keys in the DIDDoc.** Committing to the next keys protects only the keys
  that authorize updates. Verification methods in the [[ref: DIDDoc]] are public, so a
  [[ref: DID Controller]] **SHOULD NOT** also use a key that authorizes updates
  as a verification method in the [[ref: DIDDoc]].
- **Witness keys.** The `witness` [[ref: parameter]] lists only the hashes
  of [[ref: witness]] public keys, but each witness's public key is published
  with its first witness proof and is reused for its later proofs, so an
  attacker able to calculate the private key from a published public key
  could forge that witness's proofs. Witness lists set under v1.0 publish
  the keys themselves, as `did:key` DIDs. Witnesses alone do not allow an attacker to
  extend the genuine log, because each entry also has to be signed by an
  authorized key, but they do not stop the alternative entries described
  above.
- **DIDs not yet upgraded.** A v1.0 DID that does not use `nextKeyHashes` has its
  update keys published in `updateKeys` and can use them repeatedly, so it does
  not have this protection until it is upgraded to v2.0. v1.0 also permits
  only Ed25519 keys, so a DID has to be upgraded to v2.0 to use
  ML-DSA keys.

The defence against an attacker able to calculate private keys is to stop
relying on Ed25519 keys before such an attack is possible. v2.0 permits
post-quantum cryptosuites, so a DID using v2.0 needs no
`method` upgrade to do so (see [Cryptographic
Agility](#cryptographic-agility)):

- **Keys that sign entries.** The [[ref: DID Controller]] signs an entry
  with an ML-DSA key, alone or together with an Ed25519 key, committed in
  the active `nextKeyHashes`. From then on, every entry has to
  have a post-quantum proof (see [Post-Quantum
  Proofs](#post-quantum-proofs)), signed by an ML-DSA key committed in the
  active `nextKeyHashes`, so an attacker able to calculate Ed25519 private
  keys cannot sign an alternative to any later entry, whether those entries
  are signed with ML-DSA keys alone or with both key types. Without that rule, an
  attacker could replace an entry signed with both key types with one
  signed by its Ed25519 key alone, because `nextKeyHashes` does not fix how
  many proofs, or which of the committed keys, an entry has.
- **Entries that remain exposed.** The entries up to and including the
  first entry with a post-quantum proof remain exposed to the alternative entries
  described above, because each reveals the Ed25519 key that signed it. No
  rule can protect them: an attacker that cannot replace one of them can
  replace an earlier one instead. The exception is the DID's first entry,
  which cannot be replaced because its content and signing keys are bound
  into the [[ref: SCID]]. A DID whose first entry has an ML-DSA proof
  therefore has no exposed entries, and a [[ref: DID Controller]] creating
  a DID that is to be protected from such attacks includes one.
- **Witness keys.** [[ref: Witnesses]] use ML-DSA keys, and the
  [[ref: DID Controller]] sets a `witness` [[ref: parameter]] that lists the
  hashes of those keys. Witnesses alone do not allow an attacker to extend
  the genuine log, because each entry also has to be signed by an
  authorized key, but witnesses using Ed25519 keys do not stop the
  alternative entries described above. If the `witness` list includes both
  Ed25519 and ML-DSA witnesses, this protection holds only if the
  `threshold` cannot be met by the Ed25519 witnesses alone, since an
  attacker able to calculate their private keys can provide their proofs.
- **Keys in the DIDDoc.** The [[ref: DID Controller]] uses post-quantum
  verification methods in the [[ref: DIDDoc]]. Which key types the
  [[ref: DIDDoc]] can contain is not limited by this specification.

For more guidance on mitigating post-quantum attacks, implementers are
advised to consult the [corresponding Implementation Guide
section](https://didwebvh.info/latest/implementers-guide/prerotation-keys/#post-quantum-attacks).

### Resolver Validation Checklist (informative)

The following checklist maps normative resolver requirements to concrete
validation points, and is intended to assist conformance test suite authors and
implementers auditing their own resolver implementations. An entry appearing
here does not restate or replace the normative requirements defined in the
verification algorithm in this specification.

**Transport:** HTTPS only; no auto 3xx; reject IP literals before & after percent-decoding; reject private/loopback/link-local DNS resolutions in production; normalize percent-encoding case; validate path segments after decoding (`.`, `..`, `/`, `\`, NUL, leading/trailing whitespace); enforce max response size (accepting at least 20 MiB for `did.jsonl` and 1 MiB for `did-witness.json`, measured after decompression) with `Content-Length` first; enforce a wall-clock timeout.

**Log structure:** unbroken `1, 2, 3, ...` version sequence; strictly increasing UTC ISO8601 `versionTime`; every `versionTime` ≤ now (bounded skew); `entryHash` chain verified for every entry; `method` is an explicitly supported value (never silently downgraded).

**SCID & identity:** first entry's `parameters.scid` is the genesis self-hash; every entry's `state.id` parses as a `did:webvh` DID; every entry's `state.id` [[ref: SCID]] equals first entry's `parameters.scid` and [[ref: SCID]] in the DID; requested DID matches at least one entry's `state.id`; `portable: true` only in first entry; [[ref: SCID]] never changes.

**Keys & proofs:** every proof has `type: DataIntegrityProof`, a `cryptosuite`
permitted by the active `method` that matches the signing key's type
(`eddsa-jcs-2022` for Ed25519, `mldsa44-jcs-2024` for ML-DSA-44,
`mldsa65-jcs-2024` for ML-DSA-65), the
`proofPurpose` required by the active `method`, and a
`verificationMethod` that is the signing key's [[ref: did:key]] verification
method, with the [[ref: multikey]] encoding and fragment the
[[ref: did:key]] specification defines for the key type; no `updateKeys` in any
v2.0 entry; the first entry's proof keys, sorted and space-separated as the
`versionId`, reproduce the [[ref: SCID]], with no duplicate or extra proofs;
`nextKeyHashes` explicit in the first entry; every proof on a later entry
signed by a distinct key that hashes to a value in the active
`nextKeyHashes` (or, for an upgrading entry, as defined in [Upgrading from
v1.0 to v2.0](#upgrading-from-v10-to-v20)); no `nextKeyHashes` set with the
hash of a key that has signed an entry; once an entry has a proof using a
post-quantum cryptosuite, every later entry has one.

**Witnesses:** `threshold` is positive integer ≤ count of distinct `witnesses[].id`; all `witnesses[].id` distinct; threshold met by counting verified proofs from distinct witness identifiers, not total proof count; each accepted proof's `versionId` corresponds to an entry in the `did.jsonl` being verified; every `witnesses[].id` in a list set under v2.0 is a key hash; proofs verified using only the [[ref: multikey]] in the `did:key` DID of the `verificationMethod`; a proof counts for a witness only if the hash of that key equals the witness's `id` (or, for a list set under v1.0, the key equals the body of the `did:key` `id`).

**Failure modes:** unknown parameter values, malformed `witness`, hash algorithm mismatch, and cryptosuite mismatch all **MUST** fail resolution — never silently coerced.

## Privacy Considerations

This section addresses the privacy considerations in alignment with [[spec:RFC6973]] Section 5 and the [[spec:DID-CORE]] requirements in [DID Core 7.4](https://www.w3.org/TR/did-core/#privacy-requirements).

### Surveillance

The `did:webvh` method publishes DID logs to publicly accessible HTTPS endpoints. While the contents of the DID Log are generally intended to be public, the timing, frequency, and correlation of updates can be observed and may reveal operational patterns or associations.

Resolution of a `did:webvh` identifier also exposes the resolver’s network activity to DNS providers and web servers, which could be used for tracking. Controllers and resolvers **MAY** use privacy-enhancing technologies such as VPNs, TOR, or trusted universal resolver services, and **MAY** adopt emerging approaches such as [Oblivious DNS over HTTPS (ODoH)](https://datatracker.ietf.org/doc/html/draft-pauly-dprive-oblivious-doh-03) to reduce this risk.

### Stored Data Compromise

DID data is stored on web servers. A compromise of the hosting infrastructure could allow tampering with DID resources. HTTPS and cryptographic signatures protect integrity, but confidentiality is not provided.

### Implementation Hygiene (informative)

The following practices are not unique to `did:webvh` but represent recurring
failure points observed across `did:webvh` DID Method implementations.
Implementers should treat these as baseline hygiene.

- **Dependency currency.** Keep cryptographic and HTTP dependencies on supported, patched versions. Run a vulnerability scanner (`cargo audit`, `pip-audit`, `npm audit`, OWASP Dependency-Check) on every build.
- **Filesystem permissions.** Private keys and secret-bearing configuration files **SHOULD** be created with owner-only permissions (e.g., `0600` on POSIX). **SHOULD NOT** read secret material from the current working directory or other untrusted locations by default.
- **CLI tools.** **MUST NOT** print private keys, mnemonics, or other long-lived secrets to stdout/stderr or shell history. Where display is necessary, prompt before printing and offer a file-output alternative with restrictive permissions.
- **HTTPS certificate validation.** **MUST NOT** disable certificate validation by default. Certificate pinning is not required (and incompatible with platform hosting), but ecosystems with appropriate trust models **MAY** opt in.
- **Error messages.** Resolvers **SHOULD NOT** include internal stack traces, file paths, or library versions in `problemDetails` returned to clients.

### Unsolicited Traffic

Publishing a DID Log does not inherently solicit inbound traffic beyond normal DID resolution. However, public exposure of service endpoints in the DID Document may increase unsolicited interactions. [[ref: DID Controllers]] SHOULD avoid publishing unnecessary endpoints.

### Misattribution

Because the DNS portion of the DID is used for discovery, a misattribution risk arises if that DNS name is reassigned without the associated DID resources being updated or removed. Controllers **SHOULD** ensure DID deactivation before relinquishing a DNS name or namespace.

Where possible, Controllers **SHOULD** use the [DID Portability](#did-portability) mechanism defined in this specification to move the DID to a new location under their control. When portability is used, an HTTP redirect from the old location to the new one is the preferred approach, even in cases where DID ownership is transferred, as it enables seamless resolution while preserving the DID’s verifiable history.

### Correlation

The use of a static DID and public DID Log entries can enable correlation of activities over time. Controllers SHOULD avoid embedding personal identifiers or unnecessary service endpoints in DID documents.

### Identification

DIDs are public identifiers and can be linked to real-world identities through their domain ownership. Entities that require anonymity SHOULD consider DID methods designed for pseudonymity.

### Right to Erasure ([GDPR Art. 17](https://gdpr-info.eu/art-17-gdpr/))

While it's possible for a [[ref: DID Controller]] to delete published data as described in [Deactivate (Revoke) operation](#deactivate-revoke),
it's **RECOMMENDED** for monitoring [[ref: watchers]] to cache last known state indefinitely.
This means that the ability and specific process of complete data erasure depends on [[ref: watchers]]' behavior
and **SHOULD** be defined by ecosystem governance.

### Secondary Use

Information published in the DID Log may be repurposed by third parties. Controllers SHOULD minimize the publication of data that could be used for purposes beyond the intended use.

### Disclosure

All data in the DID Log is publicly accessible. Sensitive data MUST NOT be included.

### Exclusion

`did:webvh` uses DNS for discovery, and while the DID Controller may control the web server on which a `did:webvh` DID is published, the DID Method does **not** require controller ownership of a DNS domain. Controllers **MAY** publish the DID Log and associated resources under a namespace they control on a web‑hosting platform that serves static files over HTTPS (for example, a GitHub repository or pages space). This reduces barriers to participation.

Residual exclusion risks remain: access to such platforms typically requires an account and compliance with provider terms of service; platforms might impose geoblocking, payment requirements, or content restrictions; and accounts can be suspended. Controllers **SHOULD** maintain the ability to republish or mirror DID resources under alternative hosts (including using `did:webvh` [Watchers](#did-watchers)) and **SHOULD** document a transition plan so that participants are not locked out if a hosting provider becomes unavailable. The verifiable history of the DID ensures that the DID can be verified regardless of the source of the [[ref: DID Log]] and related files.

### No Phone Home Mitigations

A privacy concern in decentralized identity ecosystems is the possibility of an issuer of identity information (such as Verifiable Credentials) being notified when and where individuals present those credentials. This “phone home” surveillance problem (such as described by [nophonehome.com](https://nophonehome.com)) can occur if the presentation of a credential requires contacting the issuer’s infrastructure, either directly or indirectly, in a way that can be linked to the credential holder. As `did:webvh` issuer DIDs may be self-hosted, this is particularly relevant.

While this concern is generally associated with the use of verifiable credentials rather than about the resolution of DIDs, a `did:webvh` server operated by an issuer might host related resources that are retrieved at credential presentation time — for example, revocation registries or status lists. If these resources are implemented in a way that enables linking access patterns to individual credential holders, the [[ref: DID Controller]] could use that information for surveillance.

Privacy-respecting credential issuers, credential holders, and verifiers all have a role in preventing “phone home” surveillance. The following practices can help:

- **Privacy-respecting Issuers (including DID Controllers hosting VC-related resources)**
  - **SHOULD NOT** design or deploy credential-related resources (such as revocation registries) in a way that enables the identification of individual holders at presentation time.
  - Use privacy-preserving designs — such as compact status lists, batching, and/or large revocation registries that provide “lost in a crowd” anonymity — to prevent correlation of access patterns to specific credential holders.
  - Use HTTP caching headers (e.g., `Cache-Control`, `ETag`) to enable CDNs, browsers, and resolvers to cache DID resources efficiently, reducing repeated origin requests that could enable tracking and improving performance.

- **Holders**
  - Use privacy-preserving techniques such as using [DID Watchers](#did-watchers), trusted intermediaries, or privacy-enhancing network tools (e.g., TOR, VPN) to retrieve revocation status data without revealing the holder's location or identity to the issuer.
  - Separate in time interactions with the issuer (e.g., retrieving revocation status) from credential presentations to verifiers, and structure retrievals to avoid creating identifiable access patterns that could enable correlation or surveillance.

- **Verifiers**
  - Be flexible in the timeliness of credential status checks, and consider omitting them entirely when risk is low, reducing or eliminating the need for the retrieval of status data.
  - Separate the retrieval of status or issuer data from the verification process by caching issuer-provided information where possible, so holders are not required to contact the issuer in real time.
  - Use privacy-enhancing network tools (e.g., TOR, VPN) or trusted intermediary resolvers to retrieve DID resources in a way that avoids revealing verifier identity or network location to the issuer or hosting provider.
  - Where possible, support privacy-preserving resolution protocols or intermediaries offered by the hosting party.

A related risk is that an issuer may deliberately or inadvertently create **holder-specific identifiers** for data elements that are expected to be common across all holders — for example, by issuing personalized revocation list URLs or unique resource paths. This enables tracking of specific holders even if the underlying credential is otherwise privacy-preserving. Preventing this requires shared responsibility: issuers **MUST NOT** generate such holder-specific identifiers; holders and verifiers **SHOULD** reject credentials or status mechanisms that contain them; and independent third parties, including [DID Watchers](#did-watchers), **SHOULD** monitor issuer implementations to detect and report violations of this principle.
