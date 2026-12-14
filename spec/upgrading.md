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
   `entryHash`, and [[ref: Data Integrity]] proof, and, if
   [[ref: witnesses]] are active, its witness proofs.
3. Before upgrading, the [[ref: DID Controller]] **MUST** ensure that the
   keys authorized to sign the upgrading entry (see [Authorized
   Keys](#authorized-keys)) and, if [[ref: witnesses]] are active, the
   witness keys, are permitted by the target version. Where they are not,
   the [[ref: DID Controller]] **MUST** first rotate to permitted keys in
   one or more [[ref: log entries]] under the currently active version.
4. Any [[ref: parameter]] introduced by the target version and not set in the
   upgrading entry takes the default value defined by the target version.
5. The [[ref: DIDDoc]] in the upgrading entry **MUST** include any changes
   that the target version requires of a [[ref: DIDDoc]], and **SHOULD**
   include any changes needed to keep the behaviour the
   [[ref: DID Controller]] wants, as listed for that upgrade below.
6. A [[ref: DID Controller]] **MAY** upgrade directly to any later version
   that this specification defines. When doing so, the upgrading entry
   **MUST** account for the changes of each intervening upgrade.

**Resolving an upgraded DID.** A resolver processes each [[ref: log entry]]
according to the version identified by the `method` [[ref: parameter]]
active for that entry, as described in [Read (Resolve)](#read-resolve).
[[ref: Log entries]] published before the upgrading entry continue to be
processed under the earlier version. When a resolution request selects a
[[ref: DIDDoc]] version published before the upgrading entry (for example,
using the `versionId`, `versionTime` or `versionNumber` resolution options),
the resolver **MUST** produce that [[ref: DIDDoc]] according to the rules of
the version active for that [[ref: log entry]]. Because every
[[ref: log entry]] has to be verified, a resolver that does not support the
version active for any [[ref: log entry]] in a [[ref: DID Log]] cannot
verify the log, and **MUST** terminate resolution of the DID.

### Upgrading from v1.0 to v2.0

This section lists the changes from v1.0 [[spec:didwebvh-v1.0]] to v2.0 of this
specification that affect a DID being upgraded, and what a
[[ref: DID Controller]] needs to do about each. The changes that an
implementation of v1.0 needs to make to support v2.0 are summarized in
[Changes from v1.0 to v2.0 for
Implementers](#changes-from-v10-to-v20-for-implementers).

**DIDs that cannot be upgraded.** A v1.0 DID cannot be upgraded to v2.0, and
remains a v1.0 DID, if any of the following applies:

- Its domain name contains U-labels and `portable` is not `true`. See item 5
  (Internationalized domain names) below.
- Updates have been stopped: the `updateKeys` in effect is `[]` and the
  `nextKeyHashes` in effect is empty, so no key can sign the upgrading
  entry. See item 2 (Key authorization) below.
- It has been deactivated, so no entry can follow the deactivating entry. See
  [Deactivate (Revoke)](#deactivate-revoke).

1. **`method` value.** The upgrading entry **MUST** set the `method`
   [[ref: parameter]] to `did:webvh:2.0`. v2.0 keeps the v1.0 hash algorithm
   (SHA-256) and cryptosuite (`eddsa-jcs-2022`) and adds post-quantum
   cryptosuites for [[ref: ML-DSA]] keys, so the Ed25519 keys of
   a v1.0 DID remain permitted, and no key rotation is needed to meet the
   algorithm requirements of rule 3 above. Which keys can sign the upgrading
   entry is defined in the next item. An ML-DSA key can sign the
   upgrading entry only if the v1.0 `nextKeyHashes` in effect before it
   commits to that key. Otherwise, a [[ref: DID Controller]] moving to
   ML-DSA keys commits to them in the upgrading entry's `nextKeyHashes`
   and uses them from the next entry on. v1.0 entries are always signed
   with Ed25519 keys, as v1.0 requires.

2. **Key authorization.** In v1.0, the keys authorized to sign entries are
   listed in `updateKeys`, which can appear in any entry, and committing to
   the next keys in `nextKeyHashes` is optional. In v2.0, `updateKeys` is
   not used (the keys that sign the first entry are bound into the
   [[ref: SCID]] instead), and every later entry is signed by keys whose
   hashes are in the active `nextKeyHashes`, which carries forward when an
   entry omits it, as defined in [Authorized Keys](#authorized-keys).
   `nextKeyHashes` is therefore no longer an optional feature. Because the
   entry before the upgrading entry is a v1.0 entry, the keys authorized to
   sign the upgrading entry are determined from the v1.0
   [[ref: parameters]] in effect before it, as follows.
   - The upgrading entry **MUST NOT** include `updateKeys`.
   - **Empty `nextKeyHashes` has a different meaning.** In v1.0, setting
     `nextKeyHashes` to `[]` turns off the commitment to next keys, and the
     DID continues to be updated with the keys in `updateKeys`. In v2.0,
     `nextKeyHashes: []` stops all further updates, permanently. A
     [[ref: DID Controller]] **MUST NOT** set `nextKeyHashes` to `[]` in the
     upgrading entry, or in any later entry, unless it intends to stop
     updates to the DID.
   - **`nextKeyHashes` empty under v1.0.** If the `nextKeyHashes` in
     effect before the upgrading entry is empty, every proof on the
     upgrading entry **MUST** be signed by a key in the `updateKeys` in
     effect before it — the keys that could sign the entry under v1.0. For the upgrading entry, that
     `updateKeys` plays the role that the keys bound into the [[ref: SCID]]
     play for the first entry of a v2.0 DID. If it is `[]`, no entry can
     follow it, and the DID cannot be upgraded. The upgrading entry **MUST**
     set `nextKeyHashes` to a non-empty value; otherwise no key is
     authorized to sign a later entry.
   - **`nextKeyHashes` non-empty under v1.0.** If the `nextKeyHashes` in
     effect before the upgrading entry is non-empty, every proof on the
     upgrading entry **MUST** be signed by a key whose hash, calculated as
     defined in [Next Key Hash Generation and
     Verification](#next-key-hash-generation-and-verification), is in it.
     Under v1.0, such a key would be listed in the entry's `updateKeys`;
     under v2.0, it is not listed, and is identified only by the proof's
     `verificationMethod`. The upgrading entry **MAY** omit
     `nextKeyHashes`, in which case the v1.0 value remains in effect.
   - **Used keys.** Every key in the `updateKeys` of any v1.0 entry is a
     [[ref: used key]], as is every key that signs the upgrading entry. Their
     hashes **MUST NOT** appear in a `nextKeyHashes` set in the upgrading
     entry or any later entry.
   - Every entry after the upgrading entry is signed as defined in
     [Authorized Keys](#authorized-keys).
   - The [[ref: SCID]] of an upgraded DID does not change. Its first entry
     is a v1.0 entry, so the [[ref: SCID]] continues to be verified as
     defined in v1.0, with `"{SCID}"` as the `versionId` input (see [SCID
     Generation and Verification](#scid-generation-and-verification)).

3. **Implicit services removed.** Under v1.0, resolvers add two implicit
   services, `#files` and `#whois`, to every resolved [[ref: DIDDoc]] that
   does not define them, so that `<did>/path/to/file` and `<did>/whois` DID
   URLs are dereferenced to locations relative to the [[ref: DID Log]]. In
   v2.0, resolvers add no services: the resolved [[ref: DIDDoc]] contains
   exactly the services in the `state` of the [[ref: log entry]].
   - After the upgrade, `<did>/whois` and other DID URL paths resolve only
     if the [[ref: DIDDoc]] includes explicit services for them. A
     [[ref: DID Controller]] that relies on those paths needs to add the
     services in the upgrading entry. The
     [Common DID URL Path Services](#common-did-url-path-services) section
     describes services equivalent to the v1.0 implicit services.
   - A [[ref: DID Controller]] that publishes a [parallel `did:web`
     DID](#publishing-a-parallel-didweb-did) no longer adds the implicit
     services to the `did:web` [[ref: DIDDoc]]; it contains the same
     services as the `did:webvh` [[ref: DIDDoc]].
   - Resolving a [[ref: DIDDoc]] version published before the upgrading
     entry still returns the v1.0 implicit services, as required in
     [Resolving an upgraded DID](#upgrading-a-did) above.

4. **DID URL path handling.** The implicit services defined in v1.0 were based
   on DID URL path handling that is not aligned with the latest DID URL
   dereferencing algorithm, and in particular the `PathHandler` part of that
   algorithm in the current DID Resolution specification
   [[spec:DID-RESOLUTION]]. [[ref: DID Controllers]] that defined explicit
   services matching the implicit service definitions in order to change the
   location of the DID URL resources are advised to review the
   [Common DID URL Path Services](#common-did-url-path-services) section and update their
   services accordingly.

5. **Internationalized domain names.** v1.0 permits a domain name in the DID
   to contain Unicode characters (percent-encoded U-labels), which resolvers
   convert during the DID-to-HTTPS transformation. v2.0 requires the domain
   name to be ASCII, with non-ASCII labels written as A-labels, as defined in
   [International Domain Names](#international-domain-names) and [Case
   Sensitivity and Normalization](#case-sensitivity-and-normalization).
   - A DID whose domain name is ASCII is not affected.
   - A DID whose domain name contains U-labels cannot keep that DID string
     under v2.0, because the `state.id` of the upgrading entry has to conform
     to v2.0. If the DID has `portable` set to `true`, the
     [[ref: DID Controller]] **MAY** upgrade it by also renaming the DID in
     the upgrading entry to the equivalent A-label form, following [DID
     Portability](#did-portability) (including adding the prior DID to
     `alsoKnownAs`). Both forms transform to the same HTTPS URL, so the
     [[ref: DID Log]] does not move. If the DID is not portable, it cannot be
     upgraded to v2.0 and remains a v1.0 DID.
   - A resolver that supports v1.0 **SHOULD** accept a DID that conforms to
     the v1.0 method-specific identifier rules but not to those of v2.0,
     applying the v1.0 DID-to-HTTPS transformation to retrieve its
     [[ref: DID Log]]. Every [[ref: log entry]] whose `state.id` is such a
     DID **MUST** have a v1.0 `method` active.

6. **Log entry schema.** [[ref: Log entries]] from the upgrading entry
   onward can be validated against the v2.0 [log entry
   schema](https://raw.githubusercontent.com/decentralized-identity/didwebvh/refs/heads/main/schemas/v2.0/log_entry.json).

7. **Witnesses.** In v1.0, each witness `id` in the `witness`
   [[ref: parameter]] is a `did:key` DID, and witness proofs identify their
   key with a `did:key` DID URL. In v2.0, each witness `id` is the hash of
   the witness's public key, and the `verificationMethod` of each witness
   proof remains the key's [[ref: did:key]] verification method (see [The
   `witness` Parameter](#the-witness-parameter) and [Proof Verification
   Methods](#proof-verification-methods)).
   - A [[ref: DID Controller]] does not have to change its witnesses to
     upgrade. A `witness` [[ref: parameter]] set in a v1.0 entry remains in
     effect after the upgrade, with its `did:key` `id` values, until a later
     entry replaces it. Witness proofs on the upgrading entry and later
     entries are verified under v2.0, and a proof is attributed to a witness in
     such a list when its key equals the [[ref: multikey]] in the body of the
     witness's `did:key` DID.
   - A `witness` [[ref: parameter]] set in the upgrading entry or any later
     entry **MUST** use key hashes. A [[ref: DID Controller]] that wants its
     witness list in the v2.0 form can set it in the upgrading entry, and,
     as for any change to the witness list, the new list takes effect after
     that entry is published.
   - Witness proofs on v1.0 entries keep the v1.0 form and are verified as
     defined in [[spec:didwebvh-v1.0]]. A witness proof on a v2.0 entry implies
     approval of the earlier entries, including v1.0 entries, as in v1.0.

### Changes from v1.0 to v2.0 for Implementers

This section is non-normative. It is written for the developers of a
v1.0 [[spec:didwebvh-v1.0]] implementation, such as a DID Controller library or a
resolver, that is adding support for v2.0. It lists what is different in
v2.0 and links to the sections that define each change. A resolver that also
keeps v1.0 support processes each [[ref: log entry]] under the version
active for it, so the v1.0 behaviour remains in use for v1.0 entries, as
described in [Upgrading a DID](#upgrading-a-did).

**DID string and the DID-to-HTTPS transformation**

1. **Internationalized domain names.** The domain name in a v2.0 DID is
   ASCII only: any label with non-ASCII characters is carried as an IDNA2008
   A-label, converted by the [[ref: DID Controller]] before the DID is
   created. Resolvers no longer apply Unicode normalization or IDNA
   processing in the transformation, and percent-decode each component
   exactly once. See [International Domain
   Names](#international-domain-names) and [The DID to HTTPS
   Transformation](#the-did-to-https-transformation).
2. **Stricter method-specific identifier.** The ABNF and its validation rules
   are tightened: no percent-encoding in the domain other than a `%3A` port
   separator, LDH labels, a 253-octet limit, no domain that is or can be
   read as an IP address, and checks on `xn--` labels. The case sensitivity
   and normalization of the identifier are now defined. See
   [Method-Specific Identifier](#method-specific-identifier) and [Case
   Sensitivity and Normalization](#case-sensitivity-and-normalization).

**Parameters**

3. **`method` value.** v2.0 entries use `did:webvh:2.0`. Resolvers process
   each entry under the version identified by its active `method`, and
   reject a change to a lower version. See [`did:webvh` DID Method
   Parameters](#didwebvh-did-method-parameters).
4. **`updateKeys` removed.** `updateKeys` **MUST NOT** appear in any v2.0
   entry. The keys that sign the first entry are bound into the
   [[ref: SCID]] instead (item 6), and every later entry is authorized by
   `nextKeyHashes` (item 7).
5. **`nextKeyHashes` authorizes keys, and `[]` now stops updates.** The
   name and the hash calculation are unchanged, but:
   - `nextKeyHashes` is required in the first entry, and a later entry may
     omit it, in which case the active value carries forward. In v1.0 it is
     optional, but once set to a non-empty value it has to be repeated in
     every later entry, until it is set to `[]`.
   - It holds the hashes of the keys that can sign later entries, and a key
     whose hash is in the active value can sign any number of entries. In
     v1.0, it holds the hashes of the keys in the next entry's
     `updateKeys`.
   - A value set in an entry cannot contain the hash of a
     [[ref: used key]]: a key that has signed an entry, or a key in the
     `updateKeys` of a v1.0 entry.
   - Setting a new value in each entry with no post-quantum proof is
     recommended, so that the key that signed it cannot sign again (see the
     `nextKeyHashes` [[ref: parameter]]).
   - **`nextKeyHashes: []` has the opposite effect.** In v1.0 it turns off
     the commitment to next keys, and updates continue with `updateKeys`.
     In v2.0 it permanently stops all further updates. An implementation
     that sets `[]` to "turn off" the commitment, as it could under v1.0,
     would freeze the DID.
   - Deactivation no longer involves setting `updateKeys` to `[]`.

   See [`did:webvh` DID Method Parameters](#didwebvh-did-method-parameters)
   and [Update (Rotate)](#update-rotate).

**SCID, entry hash and proofs**

6. **SCID calculation.** In v1.0, the `versionId` in the input to the
   [[ref: SCID]] hash is the literal `"{SCID}"`. In v2.0 it is the *signing
   key string*: the [[ref: multikeys]] of every key that signs a proof on
   the first entry, sorted by Unicode code point and joined with single
   spaces. To verify, a resolver builds that string from the first entry's
   proofs, then replaces the `scid` value with `{SCID}` and sets `versionId`
   to the string, in that order. When creating a DID, `versionId` is set to
   the [[ref: SCID]] before the [[ref: entry hash]] is calculated. The
   [[ref: SCID]] of a DID created under v1.0 is still verified with the v1.0
   process, even after the DID is upgraded. See [SCID Generation and
   Verification](#scid-generation-and-verification) and [Create
   (Register)](#create-register).
7. **Authorized keys.** v1.0 authorizes an entry with a key in the active
   `updateKeys`, and checks it against the previous `nextKeyHashes` only if
   that is non-empty. In v2.0:
   - The first entry has exactly one proof from each key bound into the
     [[ref: SCID]], and all of them must be valid.
   - Every proof on a later entry is signed by a key whose hash is in the
     active `nextKeyHashes`, which carries forward when an entry omits it.
     An entry can have several proofs, each from a different key, and all
     of them must be valid. Resolvers track [[ref: used keys]] across the
     whole log, including the keys in the `updateKeys` of v1.0 entries of an
     upgraded DID, and reject an entry that sets `nextKeyHashes` to a list
     containing the hash of one.
   - The proofs on an entry that upgrades a DID from v1.0 are signed by keys
     determined from the v1.0 [[ref: parameters]] before it, as defined in
     [Upgrading from v1.0 to v2.0](#upgrading-from-v10-to-v20).

   See [Authorized Keys](#authorized-keys) and [Next Key Hash Generation
   and Verification](#next-key-hash-generation-and-verification).
8. **Proof `verificationMethod` and `verificationHash`.** The
   `verificationMethod` of a log entry proof, and of a witness proof, is
   still the signing key's [[ref: did:key]] verification method, but it
   **MUST** be exactly the identifier that the current [[ref: did:key]]
   specification defines for the key type: `did:key:<multikey>#<multikey>`
   for Ed25519 keys, and `did:key:<multikey>#vm` for key types, such as
   ML-DSA, for which that specification defines the `vm` fragment. The
   resolver takes the key from the `did:key` DID and never obtains it from
   another source. In addition, a proof on a log entry after the first can
   replace its `verificationMethod` with a `verificationHash`, the hash of a
   key revealed in an earlier entry's proof. Resolvers keep the revealed
   keys and their hashes while processing the log, and restore the
   `verificationMethod` before verifying such a proof. Witness proofs do not
   use `verificationHash`. See [Proof Verification
   Methods](#proof-verification-methods) and [Authorized
   Keys](#authorized-keys).
9. **Witness `id` values.** Each witness `id` in a `witness`
   [[ref: parameter]] set in a v2.0 entry is the hash of the witness's
   public key, calculated as for `nextKeyHashes`, not a `did:key` DID. A
   witness proof counts for a witness when the hash of its key equals the
   witness's `id`. A witness list set in a v1.0 entry stays in effect after
   an upgrade until it is replaced, so resolvers also match a v2.0 witness
   proof's key against the body of a `did:key` `id`. See [The `witness`
   Parameter](#the-witness-parameter) and item 7 of [Upgrading from v1.0 to
   v2.0](#upgrading-from-v10-to-v20).
10. **ML-DSA cryptosuites.** v2.0 permits the post-quantum
    `mldsa44-jcs-2024` and `mldsa65-jcs-2024` cryptosuites
    [[spec:di-quantum-resistant]] for log entry proofs and witness proofs,
    in addition to `eddsa-jcs-2022`, and resolvers **MUST** support all
    three. `mldsa87-jcs-2024` is listed as pending: it is not yet defined,
    and resolvers **MUST** reject it. The parameters table marks each
    cryptosuite as post-quantum or not. Each proof's `cryptosuite` must match
    the type of its signing key. An ML-DSA [[ref: multikey]] is encoded
    as base64url with the `u` [[ref: multibase]] prefix, not as
    [[ref: base58btc]], and its `did:key` verification method uses the `#vm`
    fragment (`did:key:u...#vm`), as the [[ref: did:key]] specification
    defines. The [[ref: multikey]] string, as it appears in that `did:key`
    DID, is what is hashed for `nextKeyHashes` and witness
    `id` values and used in the [[ref: SCID]] signing key string. A
    [[ref: DID Controller]] can use any of the permitted key types, or
    several, but once an entry has a post-quantum proof, every later entry must have one, so
    resolvers track whether one has appeared. See [Post-Quantum
    Proofs](#post-quantum-proofs), the
    [parameters](#didwebvh-did-method-parameters), [Proof Verification
    Methods](#proof-verification-methods) and [Post Quantum
    Attacks](#post-quantum-attacks).
11. **Log entry schema.** v2.0 entries can be validated against the [v2.0 log
   entry
   schema](https://raw.githubusercontent.com/decentralized-identity/didwebvh/refs/heads/main/schemas/v2.0/log_entry.json).

**Resolution and DID URLs**

12. **No implicit services.** v1.0 resolvers add `#files` and `#whois`
    services to the resolved [[ref: DIDDoc]], and resolve `/whois` and other
    DID URL paths themselves. v2.0 resolvers **MUST NOT** add services. DID
    URL paths are dereferenced only through `PathHandler`-typed services in
    the [[ref: DIDDoc]], as defined in DID Resolution. When a resolution
    request selects a version from before an upgrade, that version is still
    produced under the v1.0 rules, including the implicit services. See
    [Read (Resolve)](#read-resolve) and [Common DID URL Path
    Services](#common-did-url-path-services).
13. **Parallel `did:web` DIDs.** The implicit services are no longer added
    when publishing a parallel `did:web` [[ref: DIDDoc]]. See [Publishing a
    Parallel `did:web` DID](#publishing-a-parallel-didweb-did).

**Unchanged.** The permitted hash algorithm (SHA-256), the `eddsa-jcs-2022`
cryptosuite, the [[ref: entry hash]] calculation and `versionId`
format, `versionTime` rules, the [[ref: witness]] threshold and the
`did-witness.json` file, [[ref: watchers]], [[ref: DID portability]], deactivation with
`deactivated: true`, and the `versionId`, `versionTime` and `versionNumber`
resolution options are the same as in v1.0.
