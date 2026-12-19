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

**DIDs that cannot be upgraded.** A v1.0 DID cannot be upgraded to v1.1, and
remains a v1.0 DID, if either of the following applies:

- Updates have been stopped: the active `updateKeys` is `[]` and the active
  `nextKeyHashes` is empty, so no key can sign the upgrading
  entry. See item 2 (Key authorization) below.
- It has been deactivated, so no entry can follow the deactivating entry. See
  [Deactivate (Revoke)](#deactivate-revoke).

1. **`method` value.** The upgrading entry **MUST** set the `method`
   [[ref: parameter]] to `did:webvh:1.1`. The permitted hash algorithm is
   unchanged, and the v1.0 cryptosuite, `eddsa-jcs-2022`, remains permitted,
   so no key rotation is needed before upgrading.

2. **Key authorization.** In v1.0, the keys authorized to sign entries are
   listed in `updateKeys`, and committing to the next keys by hash in
   `nextKeyHashes` is optional. v1.0 calls that commitment *key
   pre-rotation*. In v1.1, `updateKeys` is not used: the keys that sign the
   first entry are bound into the [[ref: SCID]], and every later entry is
   signed by keys whose hashes are in the active `nextKeyHashes`, as
   defined in [Authorized Keys](#authorized-keys). `nextKeyHashes` is
   therefore no longer an optional feature, and this specification does not
   use the term pre-rotation. Because the entry before the upgrading entry is
   a v1.0 entry, the keys authorized to sign the upgrading entry are
   determined from the active v1.0 [[ref: parameters]] before it, as
   follows.
   - The upgrading entry, and every later entry, **MUST NOT** include
     `updateKeys`.
   - **`nextKeyHashes` non-empty under v1.0** (pre-rotation was active).
     Every proof on the upgrading entry **MUST** be signed by a key whose
     hash, calculated as defined in [Next Key Hash Generation and
     Verification](#next-key-hash-generation-and-verification), is in the active
     `nextKeyHashes`. Under v1.0, such a key would be listed in the
     entry's `updateKeys`; under v1.1, it is not listed, and is identified
     only by the proof's `verificationMethod`. The upgrading entry **MAY**
     omit `nextKeyHashes`, in which case the v1.0 value remains in effect.
   - **`nextKeyHashes` empty under v1.0** (pre-rotation was not active).
     Every proof on the upgrading entry **MUST** be signed by a key in the active
     `updateKeys` before it — the keys that could sign the entry
     under v1.0. For the upgrading entry, that `updateKeys` plays the role
     that the keys bound into the [[ref: SCID]] play for the first entry of a
     v1.1 DID. The upgrading entry **MUST** set `nextKeyHashes` to a
     non-empty value. A resolver **MUST** reject an upgrading entry that
     omits `nextKeyHashes` or sets it to `[]`: the v1.0 `[]` does not carry
     forward into v1.1, where it would leave no key authorized to sign a
     later entry.
   - **Empty `nextKeyHashes` has a different meaning.** In v1.0, setting
     `nextKeyHashes` to `[]` turns off the commitment to next keys, and the
     DID continues to be updated with the keys in `updateKeys`. In v1.1,
     `nextKeyHashes: []` stops all further updates, permanently. A
     [[ref: DID Controller]] **MUST NOT** set `nextKeyHashes` to `[]` in the
     upgrading entry, or in any later entry, unless it intends to stop
     updates to the DID. This does not apply to an upgrading entry when the
     `nextKeyHashes` in effect before it is empty, as described above.
   - **Used keys.** Every key in the `updateKeys` of any v1.0 entry is a
     [[ref: used key]], as is every key that signs the upgrading entry. Their
     hashes **MUST NOT** appear in a `nextKeyHashes` set in the upgrading
     entry or any later entry.
   - The [[ref: SCID]] of an upgraded DID does not change. Its first entry
     is a v1.0 entry, so the [[ref: SCID]] continues to be verified as
     defined in v1.0, with `"{SCID}"` as the `versionId` input (see [SCID
     Generation and Verification](#scid-generation-and-verification)).

3. **Switching to post-quantum keys.** v1.1 adds the post-quantum
   [[ref: ML-DSA]] cryptosuites listed in the
   [parameters](#didwebvh-did-method-parameters). Under v1.0, the keys that
   authorize an entry, and the keys committed in `nextKeyHashes`, can only be
   Ed25519 keys, so the upgrading entry is signed with Ed25519 keys. Signing
   with an ML-DSA key therefore takes two entries:
   1. The upgrading entry sets `method` to `did:webvh:1.1`, is signed by an
      authorized Ed25519 key, as defined in item 2, and sets `nextKeyHashes`
      to include the hash of the ML-DSA key(s).
   2. The next entry is signed with the ML-DSA key(s), alone or together
      with an Ed25519 key whose hash is also in that `nextKeyHashes`.

   From the first entry that has a post-quantum proof, every later entry
   **MUST** have one, as defined in [Post-Quantum
   Proofs](#post-quantum-proofs). Before signing that entry, the
   [[ref: DID Controller]] needs to be ready to keep signing with
   post-quantum keys. A [[ref: DID Controller]] that upgrades to v1.1 and
   continues to use only Ed25519 keys is not affected by this rule.

4. **More than one proof.** v1.1 notes that an entry can have more than one
   proof, such as an Ed25519 proof and an ML-DSA proof. This was always
   permitted by [[ref: Data Integrity]], so nothing changes for existing
   DIDs.

5. **Keys in proofs.** In v1.1, as in v1.0, the `verificationMethod` of a
   proof is the signing key's [[ref: did:key]] verification method, so
   nothing changes for Ed25519 keys. For ML-DSA keys, the fragment is `vm`
   (`did:key:<multikey>#vm`), as defined by the [[ref: did:key]]
   specification. From the upgrading entry on, a log entry proof can instead
   identify a key revealed in an earlier entry's proof, including a v1.0
   entry's, by its hash, in a `verificationHash`. See [Proof Verification
   Methods](#proof-verification-methods). Using `verificationHash` is
   optional.

6. **Witnesses.** In v1.0, each witness `id` in the `witness`
   [[ref: parameter]] is a `did:key` DID. In v1.1, each witness `id` is the
   hash of the witness's public key, which keeps large post-quantum keys out
   of the [[ref: parameters]], and the witness's key can be an ML-DSA key. See
   [The `witness` Parameter](#the-witness-parameter).
   - A [[ref: DID Controller]] does not have to change its witnesses to
     upgrade. A `witness` [[ref: parameter]] set in a v1.0 entry remains in
     effect after the upgrade, with its `did:key` `id` values, until a later
     entry replaces it. Witness proofs on the upgrading entry and later
     entries are verified under v1.1, and a proof is attributed to a witness in
     such a list when its key equals the [[ref: multikey]] in the body of the
     witness's `did:key` DID.
   - A `witness` [[ref: parameter]] set in the upgrading entry or any later
     entry **MUST** use key hashes. As for any change to the witness list,
     the new list takes effect after that entry is published. To have
     [[ref: witnesses]] use ML-DSA keys, the [[ref: DID Controller]] sets a
     new list with the hashes of those keys.
   - Witness proofs on v1.0 entries keep the v1.0 form and are verified as
     defined in [[spec:didwebvh-v1.0]]. A witness proof on a v1.1 entry implies
     approval of the earlier entries, including v1.0 entries, as in v1.0.
   - The rules for thresholds and the witness proofs file are unchanged.

7. **Log entry schema.** [[ref: Log entries]] from the upgrading entry
   onward can be validated against the v1.1 [log entry
   schema](https://raw.githubusercontent.com/decentralized-identity/didwebvh/refs/heads/main/schemas/v1.1/log_entry.json).

#### Changes for Implementers

A v1.1 resolver supports both `did:webvh:1.0` and `did:webvh:1.1`. In
addition to the v1.0 processing rules, it:

1. Accepts the `did:webvh:1.1` `method` value, and rejects a change from it
   back to `did:webvh:1.0`.
2. For a first entry under `did:webvh:1.1`, generates and verifies the
   [[ref: SCID]] with the signing key string as the `versionId` input, and
   requires one valid proof from each key bound into it, as defined in
   [SCID Generation and Verification](#scid-generation-and-verification).
3. For entries under `did:webvh:1.1`, rejects `updateKeys`, and authorizes
   each proof's key by its hash in the active `nextKeyHashes`, which
   carries forward when an entry omits it, as defined in [Authorized
   Keys](#authorized-keys). For the upgrading entry, it applies item 2
   above.
4. Tracks [[ref: used keys]], including every key in a v1.0 `updateKeys`,
   and rejects an entry that sets `nextKeyHashes` to a list containing the
   hash of one. It treats `nextKeyHashes: []` under v1.1 as stopping
   updates.
5. Applies the proof requirements to each proof when a [[ref: log entry]]
   has more than one, as defined in [Authorized Keys](#authorized-keys).
6. For entries under `did:webvh:1.1`, accepts the cryptosuites listed in the
   [parameters](#didwebvh-did-method-parameters), on both log entry proofs
   and witness proofs, and checks that each proof's `cryptosuite` matches
   the type of its signing key.
7. Decodes base64url (`u` prefix) [[ref: multikeys]] for ML-DSA keys,
   including in the [[ref: did:key]] DIDs in proof `verificationMethod`s, as defined in [Key Types and
   Encodings](#key-types-and-encodings), and checks that the fragment of
   each `verificationMethod` is the one defined for the key type: `vm` for
   ML-DSA keys, and the repeated [[ref: multikey]] for Ed25519 keys.
8. Tracks [[ref: revealed keys]], including those revealed in v1.0 entries,
   and, for a log entry proof under `did:webvh:1.1` that has a
   `verificationHash`, restores the proof's `verificationMethod` before
   verifying it, as defined in [Proof Verification
   Methods](#proof-verification-methods). It rejects a `verificationHash` on
   the first entry or in a witness proof.
9. Requires each witness `id` in a `witness` [[ref: parameter]] set under
   `did:webvh:1.1` to be a key hash, and counts a witness proof for a witness
   when the hash of the proof's key equals the `id`. For a list set in a v1.0
   entry that is still active, it matches the key against the body of the
   `did:key` `id`. See [The `witness` Parameter](#the-witness-parameter).
10. Tracks whether any entry has had a post-quantum proof, and from then on
    rejects an entry without one, as defined in [Post-Quantum
    Proofs](#post-quantum-proofs).
