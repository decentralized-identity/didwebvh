## Upgrading a DID

A `did:webvh` DID is created under one version of this specification and can
be upgraded to later versions over its lifetime, without changing its
[[ref: SCID]] or losing its verifiable history. This section defines the
general process for upgrading a DID, followed by a subsection for each
supported upgrade that lists what changes between the two versions.

**Upgrading.** To upgrade a DID, the [[ref: DID Controller]] carries out the
[Update](#update-rotate) process to publish a new [[ref: log entry]] (the
*upgrading entry*) whose `parameters` set the `method` [[ref: parameter]] to
the value for the target version. The following rules apply:

1. The target version **MUST** be later than the currently active version.
   A [[ref: log entry]] that sets `method` to a lower version than the
   currently active version **MUST NOT** be published by the
   [[ref: DID Controller]], and **MUST** be rejected by resolvers.
2. The upgrading entry, and every subsequent [[ref: log entry]], **MUST**
   conform to the target version, and **MUST** be generated and verified
   using the rules of the target version. This includes the upgrading entry's
   [[ref: parameters]], [[ref: DIDDoc]] (`state`), `versionId` and
   `entryHash`, and [[ref: Data Integrity]] proofs, and, if
   [[ref: witnesses]] are active, its witness proofs.
3. Before upgrading, the [[ref: DID Controller]] **MUST** ensure that the
   keys authorized to sign the upgrading entry (see [Authorized
   Keys](#authorized-keys)) and, if [[ref: witnesses]] are active, the
   witness keys, are permitted by the target version. Where they are not,
   the [[ref: DID Controller]] **MUST** first rotate to permitted keys in
   one or more [[ref: log entries]] under the currently active version.
4. Any [[ref: parameter]] introduced by the target version and not set in the
   upgrading entry takes the default value defined by the target version.

**Resolving an upgraded DID.** A resolver processes each [[ref: log entry]]
according to the version identified by the `method` [[ref: parameter]]
active for that entry, as described in [Read (Resolve)](#read-resolve).
[[ref: Log entries]] published before the upgrading entry continue to be
processed under the earlier version. Because every [[ref: log entry]] has to
be verified, a resolver that does not support the version active for any
[[ref: log entry]] in a [[ref: DID Log]] cannot verify the log, and **MUST**
terminate resolution of the DID.

### Upgrading from v1.0 to v1.1

This section lists the changes from [v1.0](../v1.0) to v1.1 of this
specification that affect a DID being upgraded, and what a
[[ref: DID Controller]] needs to do about each. All changes made in v1.1
are listed in the [Version Changelog](#didwebvh-version-changelog).

1. **`method` value.** The upgrading entry **MUST** set the `method`
   [[ref: parameter]] to `did:webvh:1.1`. The permitted hash algorithm is
   unchanged, and the v1.0 cryptosuite, `eddsa-jcs-2022`, remains permitted,
   so no key rotation is needed before upgrading.

2. **Switching to post-quantum keys.** v1.1 adds the post-quantum
   [[ref: ML-DSA]] cryptosuites listed in the
   [parameters](#didwebvh-did-method-parameters). Under v1.0, the keys that
   authorize an entry, and the keys committed in `nextKeyHashes`, can only be
   Ed25519 keys, so the upgrading entry is signed with Ed25519 keys. Signing
   with an ML-DSA key therefore takes two entries:
   1. The upgrading entry sets `method` to `did:webvh:1.1`, is signed by an
      authorized Ed25519 key, and introduces the ML-DSA key(s):
      - If [[ref: pre-rotation]] is not active, by adding the ML-DSA
        [[ref: multikey]](s) to `updateKeys`. They authorize the next entry.
      - If [[ref: pre-rotation]] is active, by including the hash of the
        ML-DSA [[ref: multikey]](s) in `nextKeyHashes`.
   2. The next entry is signed with the ML-DSA key(s), alone or together
      with an Ed25519 key.

   From the first entry that has a post-quantum proof, every later entry
   **MUST** have one, as defined in [Post-Quantum
   Proofs](#post-quantum-proofs). Before signing that entry, the
   [[ref: DID Controller]] needs to be ready to keep signing with
   post-quantum keys. A [[ref: DID Controller]] that upgrades to v1.1 and
   continues to use only Ed25519 keys is not affected by this rule.

3. **More than one proof.** v1.1 notes that an entry can have more than one
   proof, such as an Ed25519 proof and an ML-DSA proof. This was always
   permitted by [[ref: Data Integrity]], so nothing changes for existing
   DIDs.

4. **Keys in proofs.** In v1.1, as in v1.0, the `verificationMethod` of a
   proof is the signing key's [[ref: did:key]] verification method, so
   nothing changes for Ed25519 keys. For ML-DSA keys, the fragment is `vm`
   (`did:key:<multikey>#vm`), as defined by the [[ref: did:key]]
   specification. See [Proof Verification
   Methods](#proof-verification-methods).

5. **Witnesses.** A `witness` [[ref: parameter]] set under v1.0 remains
   valid after the upgrade. Under v1.1, a [[ref: witness]] `id` can be the
   [[ref: did:key]] DID of an ML-DSA key, and a witness proof can use an
   ML-DSA cryptosuite. To have [[ref: witnesses]] use ML-DSA keys, the
   [[ref: DID Controller]] sets a new `witness` [[ref: parameter]] listing
   them, in the upgrading entry or a later one. The rules for witness lists,
   thresholds and the witness proofs file are unchanged.

6. **Log entry schema.** [[ref: Log entries]] from the upgrading entry
   onward can be validated against the v1.1 [log entry
   schema](https://raw.githubusercontent.com/decentralized-identity/didwebvh/refs/heads/main/schemas/v1.1/log_entry.json).

#### Changes for Implementers

A v1.1 resolver supports both `did:webvh:1.0` and `did:webvh:1.1`. In
addition to the v1.0 processing rules, it:

1. Accepts the `did:webvh:1.1` `method` value, and rejects a change from it
   back to `did:webvh:1.0`.
2. Applies the proof requirements to each proof when a [[ref: log entry]]
   has more than one, as defined in [Authorized Keys](#authorized-keys).
3. For entries under `did:webvh:1.1`, accepts the cryptosuites listed in the
   [parameters](#didwebvh-did-method-parameters), on both log entry proofs
   and witness proofs, and checks that each proof's `cryptosuite` matches
   the type of its signing key.
4. Decodes base64url (`u` prefix) [[ref: multikeys]] for ML-DSA keys,
   including in [[ref: did:key]] DIDs used as witness `id`s and in proof
   `verificationMethod`s, as defined in [Key Types and
   Encodings](#key-types-and-encodings), and checks that the fragment of
   each `verificationMethod` is the one defined for the key type: `vm` for
   ML-DSA keys, and the repeated [[ref: multikey]] for Ed25519 keys. See
   [Proof Verification Methods](#proof-verification-methods).
5. Tracks whether any entry has had a post-quantum proof, and from then on
   rejects an entry without one, as defined in [Post-Quantum
   Proofs](#post-quantum-proofs).
