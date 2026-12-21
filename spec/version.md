## `did:webvh` Version Changelog

The following lists the substantive changes in each version of the specification.

- Version 2.0 (Editors Draft)
  - Adds the `method` [[ref: parameter]] value `did:webvh:2.0`. New DIDs
    **SHOULD** use it, and resolvers **SHOULD** continue to support
    [[ref: DID Logs]] that use v1.0. See [Upgrading a DID](#upgrading-a-did).
  - Adds the [Upgrading a DID](#upgrading-a-did) section, defining the
    general process for upgrading a DID to a later version of this
    specification and the specific changes for upgrading from v1.0 to v2.0.
    [Changes from v1.0 to v2.0 for
    Implementers](#changes-from-v10-to-v20-for-implementers) summarizes what
    a v1.0 implementation needs to change to support v2.0.
  - Removes the implicit `#files` and `#whois` services. Resolvers no longer
    add services to the resolved [[ref: DIDDoc]], and DID URL paths are
    dereferenced only through `PathHandler`-typed services in the
    [[ref: DIDDoc]]. The `/whois` and `#files` services are described in a
    non-normative section, [Common DID URL Path Services](#common-did-url-path-services).
  - Specifies that internationalized domain names are carried in the DID as
    IDNA2008 A-labels converted by the [[ref: DID Controller]], removes Unicode
    normalization and IDNA processing from the
    [DID-to-HTTPS Transformation](#the-did-to-https-transformation), and defines
    the [case sensitivity and normalization](#case-sensitivity-and-normalization)
    of the method-specific identifier as required by DID Core Section 8.1.
  - Changes key authorization. `updateKeys` is no longer used. The keys
    that sign the first entry are instead bound into the [[ref: SCID]]: the
    `versionId` input to the [[ref: SCID]] is their [[ref: multikeys]],
    sorted and separated by spaces, and the first entry has one proof from
    each of them. `nextKeyHashes` is required in the first entry and
    carries forward when a later entry omits it: every proof on a later
    entry is signed by a key whose hash is in the active `nextKeyHashes`,
    and such a key can sign any number of entries. Once a key has signed an
    entry, its hash cannot appear in a `nextKeyHashes` set afterwards, so
    setting a new list retires the keys that have signed. An entry with no
    post-quantum proof **SHOULD** set a new `nextKeyHashes`. An entry can
    have more than one proof, each signed by a different key.
    Setting `nextKeyHashes` to `[]` now stops further
    updates, where in v1.0 it turned off the commitment to next keys.
    [Upgrading from v1.0 to v2.0](#upgrading-from-v10-to-v20) defines which
    keys sign the entry that upgrades a DID, with and without
    `nextKeyHashes` in use under v1.0.
  - Changes how proofs identify their signing key and how witnesses are
    identified. The `verificationMethod` of log entry proofs and
    [[ref: witness]] proofs is the signing key's [[ref: did:key]]
    verification method, exactly as the [[ref: did:key]] specification
    defines it for the key type, such as `did:key:<multikey>#vm` for
    ML-DSA keys, rather than repeating a large post-quantum key in the
    fragment. Each witness `id` is the
    hash of the witness's public key, calculated as for `nextKeyHashes`,
    not a `did:key` DID. A witness list set under v1.0 stays in effect after
    an upgrade until it is replaced. See [Proof Verification
    Methods](#proof-verification-methods) and [The `witness`
    Parameter](#the-witness-parameter).
  - Requires the `proof` of a log entry to be an array, even when it has only
    one proof. v1.0 describes `proof` as an array, but its schema also accepts
    a single proof object.
  - Requires resolvers to accept a `did.jsonl` file of up to 20 MiB and a
    `did-witness.json` file of up to 1 MiB, measured before compression, in
    place of a suggested 5 MiB cap, to allow for post-quantum proofs.
    [[ref: DID Controllers]] keep within these sizes, and serve the files with
    HTTP compression. See [The DID Log File](#the-did-log-file).
  - Adds the post-quantum `mldsa44-jcs-2024` and `mldsa65-jcs-2024`
    [[ref: Data Integrity]] cryptosuites [[spec:di-quantum-resistant]], for
    [[ref: ML-DSA]]-44 and ML-DSA-65 keys, alongside `eddsa-jcs-2022` for
    Ed25519 keys, for both log entry proofs and witness proofs.
    `mldsa87-jcs-2024`, for ML-DSA-87 keys, is reserved as pending until it
    is defined. The permitted cryptosuites are listed in a table that marks
    each as post-quantum or not. Resolvers support all the cryptosuites
    that are not pending, and a [[ref: DID Controller]] can use any of the
    permitted key types, or several. Once an entry has a proof using a
    post-quantum cryptosuite, every later entry must have one. See the
    [parameters](#didwebvh-did-method-parameters), [Post-Quantum
    Proofs](#post-quantum-proofs), [Proof Verification
    Methods](#proof-verification-methods) and [Post Quantum
    Attacks](#post-quantum-attacks).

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
