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

This section lists the changes from [v1.0](../v1.0) to v2.0 of this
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

A v1.0 DID whose `nextKeyHashes` commits only to keys already revealed in
`updateKeys` can be upgraded, but only after an additional v1.0 entry, as
described in item 2.

1. **`method` value.** The upgrading entry **MUST** set the `method`
   [[ref: parameter]] to `did:webvh:2.0`. No change to the permitted hash
   algorithm or [[ref: Data Integrity]] cryptosuite is made in v2.0, so no
   key rotation is needed to meet the algorithm requirements of rule 3
   above. Which keys can sign the upgrading entry is defined in the next
   item.

2. **Key authorization.** In v1.0, the keys authorized to sign entries are
   listed in `updateKeys`, which can appear in any entry, and committing to
   the next keys in `nextKeyHashes` is optional. In v2.0, `updateKeys` is
   not used (the keys that sign the first entry are bound into the
   [[ref: SCID]] instead), and `nextKeyHashes` is required in every entry:
   every proof on an entry is signed by a key whose hash is in the previous
   entry's `nextKeyHashes`, and a key can sign only one entry, as defined in
   [Authorized Keys](#authorized-keys). Because the entry before the
   upgrading entry is a v1.0 entry, the keys authorized to sign the
   upgrading entry are determined from the v1.0 [[ref: parameters]] in
   effect before it, as follows.
   - The upgrading entry **MUST** include `nextKeyHashes`, committing to
     the keys that can sign the next entry, and **MUST NOT** include
     `updateKeys`.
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
     follow it, and the DID cannot be upgraded.
   - **`nextKeyHashes` non-empty under v1.0.** If the `nextKeyHashes` in
     effect before the upgrading entry is non-empty, every proof on the
     upgrading entry **MUST** be signed by a key whose hash, calculated as
     defined in [Next Key Hash Generation and
     Verification](#next-key-hash-generation-and-verification), is in it.
     Under v1.0, such a key would be listed in the entry's `updateKeys`;
     under v2.0, it is not listed, and is identified only by the proof's
     `verificationMethod`.
   - **Used keys.** Every key in the `updateKeys` of any v1.0 entry is a
     [[ref: used key]], and cannot sign the upgrading entry or any later
     entry, with one exception: when the `nextKeyHashes` in effect under
     v1.0 is empty, a key in the `updateKeys` in effect before the upgrading
     entry can sign the upgrading entry, even if it signed earlier v1.0
     entries, as v1.0 permits. The keys that sign the upgrading entry are
     then used keys as well, and cannot sign any later entry.
   - v1.0 permits, but discourages, committing in `nextKeyHashes` to a key
     that has already been revealed in `updateKeys`. A
     [[ref: DID Controller]] whose `nextKeyHashes` commits only to such keys
     **MUST**, before upgrading, publish a v1.0 entry whose `nextKeyHashes`
     commits to keys not yet revealed.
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
   exactly the services in the [[ref: DIDDoc]] of the [[ref: log entry]].
   - The upgrading entry **MUST** include `state`, even if the
     [[ref: DIDDoc]] is otherwise unchanged. In v2.0, a later entry can
     leave out `state` to keep the currently active [[ref: DIDDoc]], but the
     resolved [[ref: DIDDoc]] changes at the upgrade because the implicit
     services are no longer added, so the upgrading entry states the
     [[ref: DIDDoc]] explicitly.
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

### Changes from v1.0 to v2.0 for Implementers

This section is non-normative. It is written for the developers of a
[v1.0](../v1.0) implementation, such as a DID Controller library or a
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
5. **`nextKeyHashes` required, and `[]` now stops updates.** The name and
   the hash calculation are unchanged, but:
   - `nextKeyHashes` is required in **every** entry and is never
     inherited, so an update entry's `parameters` can no longer be `{}`.
   - It holds the hashes of the keys that can sign the next entry. In
     v1.0, it holds the hashes of the keys in the next entry's
     `updateKeys`.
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
     previous entry's `nextKeyHashes`, and that is not a [[ref: used key]]:
     a key can sign only one entry. An entry can have several proofs, each
     from a different key, and all of them must be valid. Resolvers track
     used keys across the whole log, including the keys in the `updateKeys`
     of v1.0 entries of an upgraded DID, with one exception for the
     upgrading entry (item 2 of [Upgrading from v1.0 to
     v2.0](#upgrading-from-v10-to-v20)).
   - The proofs on an entry that upgrades a DID from v1.0 are signed by keys
     determined from the v1.0 [[ref: parameters]] before it, as defined in
     [Upgrading from v1.0 to v2.0](#upgrading-from-v10-to-v20).

   See [Authorized Keys](#authorized-keys) and [Next Key Hash Generation
   and Verification](#next-key-hash-generation-and-verification).
8. **Proof `verificationMethod`.** A log entry proof's `verificationMethod`
   is a `did:key:<multikey>#<multikey>` DID URL, from which the signing key
   is taken. v1.0 requires only that it resolve to a key in `updateKeys`.
   See [Authorized Keys](#authorized-keys).
9. **Log entry schema.** v2.0 entries can be validated against the [v2.0 log
   entry
   schema](https://raw.githubusercontent.com/decentralized-identity/didwebvh/refs/heads/main/schemas/v2.0/log_entry.json).

**Resolution and DID URLs**

10. **No implicit services.** v1.0 resolvers add `#files` and `#whois`
    services to the resolved [[ref: DIDDoc]], and resolve `/whois` and other
    DID URL paths themselves. v2.0 resolvers **MUST NOT** add services. DID
    URL paths are dereferenced only through `PathHandler`-typed services in
    the [[ref: DIDDoc]], as defined in DID Resolution. When a resolution
    request selects a version from before an upgrade, that version is still
    produced under the v1.0 rules, including the implicit services. See
    [Read (Resolve)](#read-resolve) and [Common DID URL Path
    Services](#common-did-url-path-services).
11. **Parallel `did:web` DIDs.** The implicit services are no longer added
    when publishing a parallel `did:web` [[ref: DIDDoc]]. See [Publishing a
    Parallel `did:web` DID](#publishing-a-parallel-didweb-did).
12. **Heartbeat.** The new, optional `heartbeat` [[ref: parameter]] (an
    [[spec:ISO8601]] [duration](https://www.rfc-editor.org/rfc/rfc3339#appendix-A)) can be set in any v2.0 entry, and cannot then
    be changed or removed. Resolvers check the time between entries, and
    between the last entry and the current time. If an entry is late, the
    DID is deactivated: processing stops at the last on-time entry, and
    `"deactivated": true` is returned instead of the current
    [[ref: DIDDoc]]. Cached results are not served after the heartbeat
    deadline, whatever the `ttl`. Resolution metadata includes `heartbeat`
    when it is set. See [Heartbeat](#heartbeat).
13. **`state` optional after the first entry.** A v2.0 entry other than the
    first, or an entry that upgrades a DID from v1.0, can leave out `state`.
    The currently active [[ref: DIDDoc]] then remains in effect, and
    resolving that entry's `versionId`, `versionNumber` or `versionTime`
    returns it, with the entry's own `versionId` and `versionTime` in the
    metadata. A `state` of `{}` or `null` is invalid. The [[ref: entry hash]]
    and proofs are calculated across the entry as published, without adding the currently active [[ref: DIDDoc]]. The `updated` metadata is the time of the last
    entry, whether or not it changed the [[ref: DIDDoc]]. See [The DID Log
    File](#the-did-log-file) and [Read (Resolve)](#read-resolve).

**Unchanged.** The permitted hash algorithm (SHA-256) and cryptosuite
(`eddsa-jcs-2022`), the [[ref: entry hash]] calculation and `versionId`
format, `versionTime` rules, [[ref: witnesses]] and the `did-witness.json`
file, [[ref: watchers]], [[ref: DID portability]], deactivation with
`deactivated: true`, and the `versionId`, `versionTime` and `versionNumber`
resolution options are the same as in v1.0.
