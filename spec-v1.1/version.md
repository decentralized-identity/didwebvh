## `did:webvh` Version Changelog

The following lists the substantive changes in each version of the specification.

- Version 1.1
  - Adds the `did:webvh:1.1` `method` value. Resolvers support both
    `did:webvh:1.0` and `did:webvh:1.1`, and a v1.0 DID can be upgraded, as
    described in [Upgrading from v1.0 to v1.1](#upgrading-from-v10-to-v11).
  - Adds the post-quantum [[ref: Data Integrity]] cryptosuites
    `mldsa44-jcs-2024` and `mldsa65-jcs-2024` [[spec:di-quantum-resistant]],
    for [[ref: ML-DSA]]-44 and ML-DSA-65 keys, alongside `eddsa-jcs-2022` for
    Ed25519 keys, for both log entry proofs and witness proofs. Also adds
    `mldsa87-jcs-2024`, for ML-DSA-87 keys, pending its addition to
    [[spec:di-quantum-resistant]]. Each
    permitted cryptosuite is identified as post-quantum or not, and a proof's
    cryptosuite has to match its key type. See the
    [parameters](#didwebvh-did-method-parameters) and [Key Types and
    Encodings](#key-types-and-encodings).
  - Follows the [[ref: did:key]] specification for the `verificationMethod`
    of proofs signed by ML-DSA keys, `did:key:<multikey>#vm`, which does not
    repeat the large public key in the fragment. The form for Ed25519 keys,
    `did:key:<multikey>#<multikey>`, is unchanged.
  - Allows a proof on a log entry after the first to identify a key revealed
    in an earlier entry's proof by its hash, in a `verificationHash`, which
    resolvers replace with the `verificationMethod` before verifying the
    proof. See [Proof Verification Methods](#proof-verification-methods).
  - Identifies each witness in the `witness` [[ref: parameter]] by the hash of
    its public key, calculated as for `nextKeyHashes`, not by a `did:key`
    DID. A witness list set under v1.0 stays in effect after an upgrade until
    it is replaced. See [The `witness` Parameter](#the-witness-parameter).
  - Requires resolvers to accept a `did.jsonl` file of up to 20 MiB and a
    `did-witness.json` file of up to 1 MiB, measured before compression, in
    place of a suggested 5 MiB cap, to allow for post-quantum proofs.
    [[ref: DID Controllers]] keep within these sizes, and serve the files with
    HTTP compression. See [The DID Log File](#the-did-log-file).
  - Notes that, as [[ref: Data Integrity]] has always permitted, a
    [[ref: log entry]] can have more than one proof, such as one Ed25519 and
    one post-quantum proof. See [The DID Log File](#the-did-log-file).
  - Adds the rule that once a [[ref: log entry]] has a proof that uses a
    post-quantum cryptosuite, every later entry has to have one. See
    [Post-Quantum Proofs](#post-quantum-proofs) and [Post Quantum
    Attacks](#post-quantum-attacks).
  - Removes the `updateKeys` [[ref: parameter]]. Keys that update the DID
    are authorized only by their hashes in `nextKeyHashes`, which is
    required in the first entry and carries forward when omitted, so a key
    can sign several entries while its hash remains in effect. Once a key has
    signed an entry, its hash cannot be committed again. Setting
    `nextKeyHashes` to `[]` now stops further updates, where in v1.0 it
    turned off what v1.0 called key pre-rotation. Committing to keys by hash
    keeps the [[ref: DID Log]] compact with large post-quantum keys. See
    [Authorized Keys](#authorized-keys) and [Next Key Hash Generation and
    Verification](#next-key-hash-generation-and-verification).
  - Binds the keys that sign the first entry into the [[ref: SCID]], by
    using them in place of the `"{SCID}"` placeholder as the `versionId`
    input. See [SCID Generation and
    Verification](#scid-generation-and-verification).

- Version 1.0
  - Adds clarifications about the handling of default values for unspecified parameters when introduced, and defines that `null` should **NOT** be used for parameters, to ensure that the parameter data types are always retained.
  - Removes the `weight` value and clarifies permitted values of `threshold`.
  - Adds the concept of a `watcher` to the specification, including the technical details of deploying and using a `watcher`.
  - Clarifies the [DID-to-HTTPS Transformation](#the-did-to-https-transformation) to include support for domain names using Unicode international languages.

- Version 0.5
  - Remove the `prerotation` parameter. The feature is automatically enforced
    when `nextKeyHashes` is present.
  - Clarify the way the [[ref: Pre-Rotation]] feature works, once a `nextKeyHashes`
    is committed, the next [[ref: DID log entry]] has to be signed by one of the committed keys.
  - Clarify how to stop using [[ref: pre-rotation]], including when deactivating the DID.
  - Change the [[ref: witness]] handling by removing the witness [[ref: Data Integrity]]
    proofs from the [[ref: DID Log]] file and putting them into a separate file
    `did-witness.json`. Adjustments to the witness threshold algorithm were also
    made, such as removing the [[ref: DID Controllers]]' `selfweight` attribute,
    and defining that all witness DIDs must be `did:key` DIDs.
  - Clarify how to stop using witnesses.
  - Clarify the initialization values of [[ref: parameters]] and that array
    [[ref: parameters]] must use `null` and **not** use empty lists (`[]`) when
    not active.
  - Rename the DID Method to `did:webvh` (`did:web` + Verifiable History)
  - Move the DID Method information site to [https://didwebvh.info](https://didwebvh.info).
- Version 0.4
  - Removes large non-normative sections, such as the implementer's guide, as they are now published on the [https://didwebvh.info](https://didwebvh.info) information site.
  - Removes the use of JSON Patch from the specification. The full DIDDoc is included in each [[ref: DID log entry]].
  - Changes the data format of the [[ref: DID log entries]] from an array to an object. The [[ref: DID Log]] remains in the [[ref: JSON Lines]] format.
  - Changes the [[ref: DID log entry]] array to be named JSON objects or properties.
  - Makes each DID version's [[ref: Data Integrity]] proof apply across the JSON
    [[ref: DID log entry]] object, as is typical with [[ref: Data Integrity]] proofs.
    Previously, the [[ref: Data Integrity]] proof was generated across
    the current DIDDoc version, with the `versionId` as the challenge.
  - Specified that the `versionTime` must be recorded as a UTC time zone timestamp.
- Version 0.3
  - Removes the `cryptosuite` [[ref: parameter]], moving it to implied based on the `method` [[ref: parameter]].
  - Replace base32 encoding with [[ref: base58btc]], as it offers a better expansion rate.
  - Remove the step to extract part of the [[ref: base58btc]] result during the generation of the [[ref: SCID]].
  - Use [[ref: multihash]] in the [[ref: SCID]] to differentiate the different hash function outputs.
- Version 0.2
  - Changes the location of the [[ref: SCID]] in the DID to always be the first
    component after the DID Method prefix -- `did:tdw:<scid>:...`.
  - Adds the [[ref: parameter]] `portable` to enable the capability to move a
    `did:tdw` during the creation of the DID.
  - Removes the first two [[ref: Log Entry]] items `entryHash` and `versionId`
    and replaces them with the new `versionId` as the first item in each
    [[ref: log entry]]. The new versionId takes the form `<version number>-<entryHash>`,
    where `<version number>` is the incrementing integer of version of the
    entry: 1, 2, 3, etc.
  - The `<did>/whois` media type is changed to `application/vp` and the file is
    changed to `whois.vp` to match the IANA registration of a [[ref: Verifiable Presentation]].
