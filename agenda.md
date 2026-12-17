# did:webvh DID Method Work Item Rolling Agenda<!-- omit in toc -->

**Zoom Link**: [https://us02web.zoom.us/j/83119969275?pwd=IZTuXgGLtdLPjPLuB6q8zHXazxHSsU.1](https://us02web.zoom.us/j/83119969275?pwd=IZTuXgGLtdLPjPLuB6q8zHXazxHSsU.1)

**Agenda**: [did:webvh Info Site](https://didwebvh.info/latest/agenda/), [HackMD](https://hackmd.io/k4cIK9vQSlaeg2pdHE51IQ), [did:webvh Repository](https://github.com/decentralized-identity/didwebvh/blob/main/agenda.md) (synchronized after each meeting).

[**WG projects**](https://github.com/decentralized-identity?q=wg-cc&type=&language=) | [DIF page](https://identity.foundation/working-groups/claims-credentials.html) | [Mailing list and Wiki](https://lists.identity.foundation/g/cc-wg) | [Meeting recordings](https://docs.google.com/spreadsheets/d/1wgccmMvIImx30qVE9GhRKWWv3vmL2ZyUauuKx3IfRmA/edit?gid=111226877#gid=111226877)

## Table of Contents<!-- omit in toc -->

- [Meeting Information](#meeting-information)
- [Future Topics](#future-topics)
- [Meeting - 10 Dec 2026](#Meeting---10-Dec-2026)
- Meeting - 03 Dec 2026 -- Meeting Cancelled due to Conference
- [Meeting - 26 Nov 2026](#Meeting---26-Nov-2026)
- [Meeting - 19 Nov 2026](#Meeting---19-Nov-2026)
- [Meeting - 12 Nov 2026](#Meeting---12-Nov-2026)
- [Meeting - 05 Nov 2026](#Meeting---05-Nov-2026)
- [Meeting - 22 Oct 2026](#Meeting---22-Oct-2026)
- [Meeting - 08 Oct 2026](#Meeting---08-Oct-2026)
- [Meeting - 10 Sep 2026](#Meeting---10-Sep-2026)
- [Meeting - 27 Aug 2026](#Meeting---27-Aug-2026)
- [Meeting - 13 Aug 2026](#Meeting---13-Aug-2026)
- [Meeting - 30 Jul 2026](#Meeting---30-Jul-2026)
- [Meeting - 16 Jul 2026](#Meeting---16-Jul-2026)
- [Meeting - 02 Jul 2026](#Meeting---02-Jul-2026)
- [Prior Meetings](#Prior-Meetings)

## Meeting Information

- Before you contribute - **[join DIF]** and [sign the WG charter] (both are required!)
- Meeting Time: Every second Thursday at 9:00 Pacific (~=18:00 Central Europe)
- [Calendar entry]
- [ID WG participation tracking]
- [Zoom room]
- Links and Repositories:
    - [Specification], [Spec Repo], [Information Site]
    - Implementations: [TS], [Python], [Go], [Rust], [Server-Py]
    - Test Suite: [Test Suite]

_Participants are encouraged to turn your video on. This is a good way to build rapport across the contributor community._

_This document is live-edited DURING each call, and stable/authoritative copies live on our github repo under `/agenda.md`, link: [Agenda]._

[join DIF]: https://identity.foundation/join
[sign the WG charter]: https://bit.ly/DIF-WG-select1
[Calendar entry]: https://calendar.google.com/event?action=TEMPLATE&tmeid=NG5jYWowbmZsdWNzM21tYjBsbDIzdG50ZzFfMjAyNDA5MTJUMTYwMDAwWiBkZWNlbnRyYWxpemVkLmlkZW50aXR5QG0&tmsrc=decentralized.identity%40gmail.com&scp=ALL
[Zoom Room]: https://us02web.zoom.us/j/83119969275?pwd=IZTuXgGLtdLPjPLuB6q8zHXazxHSsU.1
[DIF Code of Conduct]: https://github.com/decentralized-identity/org/blob/master/code-of-conduct.md
[ID WG participation tracking]: https://docs.google.com/spreadsheets/d/12hFa574v5PRrKfzIKMgDTjxuU6lvtBhrmLspfKkN4oE/edit#gid=0
[operations@identity.foundation]: mailto:operations@identity.foundation
[did:webvh Specification license]: https://github.com/decentralized-identity/didwebvh/blob/main/LICENSE.md
[Agenda]: https://github.com/decentralized-identity/trustdidweb/blob/main/agenda.md
[Specification]: https://identity.foundation/didwevbvh
[Spec Repo]: https://github.com/decentralized-identity/didwebvh
[did:webvh AnonCreds Method]: https://identity.foundation/didwebvh/anoncreds-method/
[Information Site]: https://didwebvh.info
[Python]: https://github.com/decentralized-identity/didwebvh-py
[TS]: https://github.com/decentralized-identity/didwebvh-ts
[Go]: https://pkg.go.dev/github.com/nuts-foundation/trustdidweb-go
[Server-Py]: https://github.com/decentralized-identity/didwebvh-server-py
[Watcher-Py]: https://github.com/decentralized-identity/didwebvh-watcher-py
[Rust]: https://github.com/decentralized-identity/didwebvh-rs
[Affinidi Rust]: https://github.com/affinidi/affinidi-tdk-rs/tree/main/crates/affinidi-did-resolver/affinidi-did-resolver-methods/did-webvh
[Test Suite]: https://github.com/decentralized-identity/didwebvh-test-suite
[Implementations]: https://github.com/decentralized-identity/didwebvh-implementations
[did:webvh ACA-Py Plugin]: https://github.com/openwallet-foundation/acapy-plugins/tree/main/webvh
[Credo-TS]: https://github.com/openwallet-foundation/credo-ts
[did:webvh Static]: https://github.com/OpSecId/webvh-static
[did:webvh Tutorial]: https://didwebvh.info/latest/demos/understanding_didwebvh/
[DID Attested Resources]: https://identity.foundation/did-attested-resources
[DID Attested Resources Repository]: https://github.com/decentralized-identity/did-attested-resources

## Future Topics

- Using the `did:webvh` log format with other DID Methods
- Merging `did:webvh` features into `did:web`?
- [vNext issue triage](https://github.com/decentralized-identity/didwebvh/issues?q=is%3Aissue+state%3Aopen+label%3A%22Next+Version%22) (standing item at all meetings until CR?)
    - should some or all of [the four potential CID/DID conformance issues in #300](https://github.com/decentralized-identity/didwebvh/issues/300#issue-5600281105) be on this list?

--------------------------------
## Meeting - 10 Dec 2026

Time: 7:00 Pacific / 16:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/obwWQUbZX-_ZCHqyEFQjcEQ2upYX4iEr1MFCoSGMklQ5TJxQuiwkTjt83mszcOgl.p4G7cT2m8uysFB2r)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Robert: Create a GitHub issue for the emergency key concept, including a detailed description of its proposed functionality and constraints.
2. Stephen: Check with the did:cel team to clarify the definition of "heartbeat" and ensure terminology alignment between the two specifications.
3. Stephen: Review the existing PRs and push for feedback and merging.
4. Stephen: Follow up with the contact who has already done work on did:scid:vh to pull that work into the current project.
5. Stephen: Investigate GitHub Stack as a way to manage and rebase stacked PRs more efficiently.
6. Working Group: Review and provide feedback on the open PRs, especially the witness-related changes.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - Presentation on did:webvh/did:vh at W3C Credentials Community Group - Dec. 1, 2026 [Recording](https://meet.w3c-ccg.org/archives/w3c-ccg-atlantic-2026-12-01.mp4), [Slides](https://docs.google.com/presentation/d/1eGZTekrrrPuqXCWjXijQ9VJ5_rEPX_9ch_VEnR43Nzg/edit?usp=sharing)
    - PRs -- Some many...[did:webvh](https://github.com/decentralized-identity/didwebvh/pulls), [did:vh](https://github.com/decentralized-identity/didvh/pulls)

3. Status updates on the implementations

    1. [TS] -- Changesets added
    3. [Credo-TS] -- PRs to incorporate DID Lifecycle in progress / want to build did:webvh changes on that
    4. [Python] --
    5. [Rust] -- 
    6. [Server-Py] -- 
    7. [Watcher-Py] -- 
    8. [did:webvh AnonCreds Method] -- 
    9. [did:webvh ACA-Py Plugin] -- 
    10. [Test Suite] -- 
    11. [did:webvh Tutorial] -- 
    12. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE John Jordan: Perform another pass through the did WebVH threat model using a different model.
    2. DONE All participants: Review the open issue on didwebvh-ts and check if the test vectors look correct.
    3. IN PROGRESS Robert: Continue work on the Credo upgrade to 3.10, merge the KMS/DIDs layer changes, and then work on getting full DID web into Credo 0.8.
    4. DONE Stephen: Create PRs for the agreed-upon V2 changes, including removal of implicit services, required pre-rotation.
    5. DONE Stephen: Create a PR for the heartbeat requirement and the associated rule that if a heartbeat is not met, the DID is deactivated. Include that if heartbeat is enabled, witnesses must also be enabled.
    6. DONE Stephen: Create a PR for the ability to have a log entry with a state without a state object to imply no change (for heartbeats).
    7. IN PROGRESS Stephen: Start a discussion/PR on the watcher and witness APIs, including whether to have a standalone spec for a DID-method-agnostic watcher API.
    8. DONE Stephen: Create a PR for requiring pre-rotation.
    9. DONE Stephen: Share the slide deck on witnesses in the Signal chat.
    10. Dmitri: Share the link to the CCG work on conditional proofs in the Signal chat.

5. Progress on things to change:

    - [X] New crypto — PQC (ML-DSA-65 or 87) and maybe ECDSA (cell phone HW)
    - [x] [PR](https://github.com/decentralized-identity/didwebvh/pull/314) did:webvh Remove implicit services — let DID Controllers add them or not
    - [ ] did:webvh with bare IP addresses to match Let’s Encrypt bare IP SSL certs
    - [X] Heartbeat (require witnesses?)
    - [X] Entries without a “state” object (implying no change)
    - [ ] DISCUSSION: Explicit did:scid support vs. current hack (request PR from someone experienced)
    - [ ] Definition of DNS TXT Record for two way DNS to DID binding
    - [ ] DISCUSSION: Watcher, Witness APIs — in or out / either or both
    - [x] [PR](https://github.com/swcurran/didwebvh/pull/1) Requiring pre-rotation vs. optional 
    - [ ] Witness updates -- pre-rotation, oblivious, inline proofs

6. Facilitation session: Taking a design thinking approach to did:webvh, walking backwards from user needs to meet in the middle with the tech-first approach.

    - Notes

7. PRs in Progress

    - Feedback so far?
    - Getting complicated to manage, so need to get some approvals in/merges down.

8. Approvers, Witnesses and Watchers.

10. Other Topics


## Meeting - 26 Nov 2026

Time: 7:00 Pacific / 16:00 Central Europe

Recording: Zoom Recording and Chat Transcript -- TO BE ADDED

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

TO BE ADDED

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - Presentation on did:webvh/did:vh at W3C Credentials Community Group - Dec. 1 9:00 Pacific / 18:00 Central Europe
    - PRs -- did:vh require prerotation, did:webvh remove implicit services, require prerotation

3. Status updates on the implementations

    1. [TS] -- Continue testing of dereferencing -- issue on repo with test vectors
    3. [Credo-TS] -- Work in Progress to update the version in Credo to 3.x
    4. [Python] --
    5. [Rust] -- 
    6. [Server-Py] -- 
    7. [Watcher-Py] -- 
    8. [did:webvh AnonCreds Method] -- 
    9. [did:webvh ACA-Py Plugin] -- 
    10. [Test Suite] -- 
    11. [did:webvh Tutorial] -- 
    12. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE John Jordan: Perform another pass through the did WebVH threat model using a different model.
    2. All participants: Review the open issue on DidWebVHTS and check if the test vectors look correct.
    3. IN PROGRESS Robert: Continue work on the Credo upgrade to 3.10, merge the KMS/DIDs layer changes, and then work on getting full DID web into Credo 0.8.
    4. DONE Stephen: Create PRs for the agreed-upon V2 changes, including removal of implicit services, required pre-rotation.
    5. Stephen: Create a PR for the heartbeat requirement and the associated rule that if a heartbeat is not met, the DID is deactivated. Include that if heartbeat is enabled, witnesses must also be enabled.
    6. Stephen: Create a PR for the ability to have a log entry with a state without a state object to imply no change (for heartbeats).
    7. Stephen: Start a discussion/PR on the watcher and witness APIs, including whether to have a standalone spec for a DID-method-agnostic watcher API.
    8. DONE Stephen: Create a PR for requiring pre-rotation.
    9. DONE Stephen: Share the slide deck on witnesses in the Signal chat.
    10. Dmitri: Share the link to the CCG work on conditional proofs in the Signal chat.

5. Progress on things to change:

    - [ ] New crypto — PQC (ML-DSA-44 or 65) and maybe ECDSA (cell phone HW)
    - [x] [PR](https://github.com/decentralized-identity/didwebvh/pull/314) did:webvh Remove implicit services — let DID Controllers add them or not
    - [ ] did:webvh with bare IP addresses to match Let’s Encrypt bare IP SSL certs
    - [ ] Heartbeat (require witnesses?)
    - [ ] Entries without a “state” object (implying no change)
    - [ ] DISCUSSION: Explicit did:scid support vs. current hack (request PR from someone experienced)
    - [ ] Definition of DNS TXT Record for two way DNS to DID binding
    - [ ] DISCUSSION: Watcher, Witness APIs — in or out / either or both
    - [x] [PR](https://github.com/swcurran/didwebvh/pull/1) Requiring pre-rotation vs. optional 
    - [ ] Witness updates -- pre-rotation, oblivious, inline proofs

6. Facilitation session: Taking a design thinking approach to did:webvh, walking backwards from user needs to meet in the middle with the tech-first approach.

    - Notes

7. Other Topics


## Meeting - 19 Nov 2026

Time: 7:00 Pacific / 16:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/y_HQw7xnkdsRKYZeDfrULQsgs5KQFNI-FM7O4ZLhD6gavTEzB-luil4hk0YzVh5g.zX-L4u4-Rls6qrsO)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. John Jordan: Perform another pass through the did WebVH threat model using a different model.
2. All participants: Review the open issue on DidWebVHTS and check if the test vectors look correct.
3. Robert: Continue work on the Credo upgrade to 3.10, merge the KMS/DIDs layer changes, and then work on getting full DID web into Credo 0.8.
4. Stephen: Create PRs for the agreed-upon V2 changes, including new crypto, removal of implicit services, and bare IP address support.
5. Stephen: Create a PR for the heartbeat requirement and the associated rule that if a heartbeat is not met, the DID is deactivated. Include that if heartbeat is enabled, witnesses must also be enabled.
6. Stephen: Create a PR for the ability to have a log entry with a state without a state object to imply no change (for heartbeats).
7. Stephen: Start a discussion/PR on the watcher and witness APIs, including whether to have a standalone spec for a DID-method-agnostic watcher API.
8. Stephen: Create a PR for requiring pre-rotation.
9. Stephen: Share the slide deck on witnesses in the Signal chat.
10. Dmitri: Share the link to the CCG work on conditional proofs in the Signal chat.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - Presentation on did:webvh/did:vh at W3C Credentials Community Group - Dec. 1 9:00 Pacific / 18:00 Central Europe
    - Presentation about did:webvh/did:vh at DIF Identifiers and Discovery meeting -- [Recording](https://us02web.zoom.us/rec/share/Tw89dsDVNAnMTil6w2UKSDWENM8M_vWUti49JZQ_bagdIWjJ7eJQNA6n3ulG0Jgr._fE7Ykv01ffNTwyN)
    - DIF DID Methods Working Group Meetings now on Mondays at 6:00 Pacific / 15:00 Central Europe.
    - Layered [did:webvh Threat Model first draft](https://identity.foundation/didwebvh-threat-model/) published ([repo](https://github.com/decentralized-identity/didwebvh-threat-model))
        - Reference to DID Threat Model -- threats
        - did:web Data Flow Diagram (DFD) and list of threats (will later be a reference)
        - did:webvh Log File only -- DFD, mitigations of earlier threats, new threats
        - did:webvh with witnesses, watchers and DNS -- DFD, mitigations of earlier threats, new threats

3. Status updates on the implementations

    1. [TS] -- Continue testing of dereferencing -- issue on repo with test vectors
    3. [Credo-TS] -- Work in Progress to update the version in Credo to 3.x
    4. [Python] --
    5. [Rust] -- 
    6. [Server-Py] -- 
    7. [Watcher-Py] -- 
    8. [did:webvh AnonCreds Method] -- 
    9. [did:webvh ACA-Py Plugin] -- 
    10. [Test Suite] -- 
    11. [did:webvh Tutorial] -- 
    12. [Implementations] -- 

4. To Do's from Last Meeting:

    1. TS-Maintainers: Review Dmitri's test vectors in the WebVH TS repo issue regarding the new path handler dereference implementation.
    2. DONE Stephen: Publish the first cut of the DIDWebVH threat model in the DidWebVH repo.
    3. Stephen: Get back to Brian with thoughts on the remaining PRs that were not merged.
    4. DONE Bumblefudge: Create tracking issues for each of the open questions/features discussed for the next version of the spec.
    5. Stephen: Put in a PR to remove implicit services for the next version of the spec.
    6. IN PROGRESS Stephen: Verify the heartbeat frequency format used in DIDCEL and incorporate it into the spec.
    7. DONE Stephen: Write a paper/proposal on how to handle witnesses with pre-rotation and present options to the group.
    8. Stephen: Get expert input on PQC crypto suites (ML-DSA) to determine whether to use 44 or 65.
    9. DONE Stephen: Present to the Identifiers and Discovery Working Group on Monday and to the CCG on December 1st regarding DIDVH and standardization.
    10. IN PROGRESS Stephen: Follow up with Digital Bazaar (Manu and Dave Longley) to collaborate on merging important DIDCEL features into DIDVH.
    11. Dmitri: Continue work on the path handler dereference implementation and prepare a PR to upstream it to the main WebVH TS repo.
    12. IN PROGRESS Dmitri: Follow up on the DNS binding issue to propose adding a text field option as an alternative to the URI field.

5. List of things that could change in the W3C Standardized versions of did:webvh and did:vh. What do you support moving to a PR?  Let's vote!!

    - [x] New crypto — PQC (ML-DSA-44 or 65) and maybe ECDSA (cell phone HW)
    - [x] did:webvh Remove implicit services — let DID Controllers add them or not
    - [x] did:webvh with bare IP addresses to match Let’s Encrypt bare IP SSL certs
    - [x] Heartbeat (require witnesses?)
    - [x] Entries without a “state” object (implying no change)
    - [x] DISCUSSION: Explicit did:scid support vs. current hack (request PR from someone experienced)
    - [ ] ~~Change from a reliance on JSON Lines to an identical IETF RFC (if any)~~
    - [x] Definition of DNS TXT Record for two way DNS to DID binding
    - [x] DISCUSSION: Watcher, Witness APIs — in or out / either or both
    - [x] Requiring pre-rotation vs. optional 
    - [x] See Slides Below: Witness updates -- pre-rotation, oblivious, inline proofs


6. Presentation on Witness Updates that could be made. [Slides](https://docs.google.com/presentation/d/1k0dI-tH90NewvytW6qq5q8YEPs3Y4AufBUoxkRScIQE/edit?usp=sharing)
    - Notes...

7. Other Topics


## Meeting - 12 Nov 2026

Time: 7:00 Pacific / 16:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/KJH0Qopp-eLwYpVemRTkiADsQBfCd9P7dsuv4Lt-CWuXs_9YwMEG8ot0vdirWHNf.uUFJfK6Qp6YkJEkt)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Stephen: Review Dmitri's test vectors in the WebVH TS repo issue regarding the new path handler dereference implementation.
2. Stephen: Publish the first cut of the DIDWebVH threat model in the DidWebVH repo this weekend.
3. Stephen: Get back to Brian with thoughts on the remaining PRs that were not merged.
4. DONE Bumblefudge: Create tracking issues for each of the open questions/features discussed for the next version of the spec.
5. Stephen: Put in a PR to remove implicit services for the next version of the spec.
6. Stephen: Verify the heartbeat frequency format used in DIDCEL and incorporate it into the spec.
7. Stephen: Write a paper/proposal on how to handle witnesses with pre-rotation and present options to the group.
8. Stephen: Get expert input on PQC crypto suites (ML-DSA) to determine whether to use 44 or 65.
9. Stephen: Present to the Identifiers and Discovery Working Group on Monday and to the CCG on December 1st regarding DIDVH and standardization.
10. Stephen: Follow up with Digital Bazaar (Manu and Dave Longley) to collaborate on merging important DIDCEL features into DIDVH.
11. Dmitri: Continue work on the path handler dereference implementation and prepare a PR to upstream it to the main WebVH TS repo.
12. Dmitri: Follow up on the DNS binding issue to propose adding a text field option as an alternative to the URI field.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - [did:vh draft spec published](https://identity.foundation/didvh/) -- [Repo](https://github.com/decentralized-identity/didvh) accepting PRs/Issues
    - Updated meeting time -- weekly and 2 hours earlier than the previous meeting time -- 7:00 Pacific / 16:00 Central Europe
        - May want to change that to allow more participation.

3. Status updates on the implementations

    1. [TS] -- 
        - Path-hander deref [#216](https://github.com/decentralized-identity/didwebvh-ts/issues/216) - review appreciated
    3. [Credo-TS] -- 
    4. [Python] -- PRs open
    5. [Rust] -- 
    6. [Server-Py] -- 
    7. [Watcher-Py] -- 
    8. [did:webvh AnonCreds Method] -- 
    9. [did:webvh ACA-Py Plugin] -- 
    10. [Test Suite] -- 
    11. [did:webvh Tutorial] -- 
    12. [Implementations] -- 

4. To Do's from Last Meeting:

    1. NOT YET AVAILABLE Robert: Contribute to the did WebVH threat model.
        - likely published by this weekend in main [webvh repo](https://github.com/decentralized-identity/didwebvh)
    3. DONE Stephen: Propose weekly meetings instead of bi-weekly to nail down spec changes before Christmas.
    4. DONE Stephen: Work with Juan to move the meeting time 2 hours earlier.
    5. DONE Stephen: Create a standalone did VH repository without reliance on VHLog.
    7. SOME Stephen: Send emails to serious implementers, particularly Affiniti, to get their views on proposed spec changes.
    8. Stephen: Get a definition of what is different between the 1.0 spec and the internationalization changes Robert added.
    9. DONE Stephen: Try to contact the  China Mobile representative (Song Xu) to solicit feedback on internationalization issues.
    10. DONE Stephen: Review Brian's set of VH log comments.
    11. DONE Bumblefudge: Take the VHLog incubation discussion offline with Stephen.

5. Discussion with Digital Bazaar -- can we merge did:cel features into did:vh to have a single Method?
    - Reviewing the features in did:cel and see what we would need to add to did:vh and did:webvh
    - See discussion below about things to add -- heartbeat, oblivious witnesses
    - They also want to discuss the watcher API and where it belongs
    - Dmitri: (YAY!) three major differences between cel and webvh historically
        1. not web forward (solved by breaking out vh and vh log)
        2. oblivious witnesses (easily added)
        3. DB wants heartbeat service mandatory, maybe? Dmitri would like to preserve the option of heartbeat-free options, like static-hosting/content-addressed/etc usecases
            - Stephen: AFAICT they don't need mandatory heartbeat; Dima: may be solveable re: profiles? Stephen: config and/or profile
            - BF: A profile is just config at the implementation level :hot_pepper: 
            - Stephen: null deltas could count/work as a heartbeat without inflating logs or requiring updates to static docs...

6. did:webvh and did:vh DID Method Standardization at W3C -- [Slides](https://docs.google.com/presentation/d/1a6SdlSQYdv5cpGAwJ9NIt723qiGg3yOM-G9_1Q0HAlI/edit?usp=sharing)
    - Mechanical steps:
        - Convert the spec from SpecUp to ReSpec
            - Ideally, either ReSpec Markdown or Bikeshed format
        - Create spec repo at W3C
            - With history, I hope, but not sure that is possible
            - Need to keep v1.0 spec at DIF, may be useful to keep other specs there.
        - Move Test Suite repo to W3C.
            - Would like a review of the Test Suite -- is it sufficient?
            - BF happy to "host" these calls at any reasonable time, because DID WG needs that precedent for other DID methods anyways
    - Threat Model - need to create
        - Start from the DID Resolution Threat Model to start.
        - Update the diagram (the starting point!) to reflect did:webvh.
        - Use Claude to generate the draft version.
        - Iterate.
    - Other elements remain at DIF -- implementations, Info site, etc.


7.  The Big Standardization Question:
    - Do we go with v1.1 (easy/limited) or Version Next/2 (harder)
    - Discuss...
    - If Version Next, what do we include?
        - Pre-rotation required ([#278](https://github.com/decentralized-identity/didwebvh/issues/278))
            - Dmitri: yes plz
            - Stephen: has many perks:
                1. one less optional feature
                2. saves space (hashes smaller than keys, partic PQ keys)
            - One drawback: how witness? currently, only enough for threshold needed, and witnesses get pruned (only needs to be stated on newest proof, can prune off old ones); for ex., even if you only need 3/5 witnesses to see something, 4 & 5 still need to get it for next time
        - Remove implicit services ([#273](https://github.com/decentralized-identity/didwebvh/issues/273))
            - BF: backwards compat/versioned feature? sc: yeah of course
        - Heartbeat -- must publish a new version within a time period or DID is deactivated ([#268](https://github.com/decentralized-identity/didwebvh/issues/268))
            - New parameter `heartbeatFrequency` with format a time period e.g. "30d"
            - Related, but independent -- an entry with no `state` object means "no change", to enable small "heartbeat only" entries.
        - Oblivious witnesses -- just sign the versionId with no knowledge. ([#274](https://github.com/decentralized-identity/didwebvh/issues/274)? )
            - sc: not sure i'm 100% aligned with DB here, but i _think_ all we need is this
        - Sc: CEL has an HTTP API for the Obli witness, but NOT for the watcher, which they do not want to interop on ( [#311](https://github.com/decentralized-identity/didwebvh/issues/311) )
            - Dima: Watcher API could go optional or pop out as distinct spec? SC: yeah sure, possible
        - Dima: HTTP Binding in current draft === High-assurance DIDs internet-draft (only)
            - DNS record with a URI record, tho
            - DNS record === TXT record? or OR (not XOR)
            - Brian: 
        - in-line witnesses ([#310](https://github.com/decentralized-identity/didwebvh/issues/310))
            - DB didn't seem to mind a separate file, inline might not help our other open issues
        - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance) [#280](https://github.com/decentralized-identity/didwebvh/issues/280)
            - Point to the suite(s) currently being ratified for Data Integrity.
            - Cannot move back once changed to PQC.
            - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as needed by the DID Controller.
        - Other DI suite support ([#308](https://github.com/decentralized-identity/didwebvh/issues/308))
            - did:cel using ecdsa-jcs-2019; we're using eddsa-jcs-2022; using the former would give us hardware-level OS-managed control!
                - Dima: I have a webvh impl running on a celphone, i don't think there's a performance gain at all, it's not noticeable
                - BF: me like hardware trust model, cel phone DID controllers are great!
                - Dima: I'm ok with ECDSA being optional, but keeping EDDSA mandatory and prioritizing PQ
        - Bare IP addresses with HTTPS ([#309](https://github.com/decentralized-identity/didwebvh/issues/309))
            - sc: this is mostly a wordsmithing thing
            - brian: +1 to support bare IPs
            - dmitri: crucially, Let's Encrypt now supporting bare IPs so can be httpS now (BF: TIL!)
        - did:scid support ([#305])
            - sc: potentially editorial: explicitly allow other prefixes; a did:scid:vh is technically already a did:vh other than that one normreq?
        - do we have any normref issues? (meta-tagging issue needed)
            - dmitri: at least one cel dev hates jsonL (because no normref), but there's a very similar RFC (JSON streams?); since we're going to CR, we might need to use an actual normref! (issue needed)
                - sc: sounds good, or any other RFC, just not basic/userspace JSON plz
        - [ref] implementation issues
            - dmitri: ref impl doesn't include new path handler dereference stuff, should ([didwebvh-ts#216](https://github.com/decentralized-identity/didwebvh-ts/issues/216))
            - migration mechanics?
                - Dima: client upgrades, host is dumb 
                - Sc: resolver upgrades, host can be github.com or static site gen

### Outreach and Evangelizing the current state and goals

- sc will speak at I&D WG
- posted to W3C-CCG
- Dima: Present to DTG folks as well? Sc: sure sign me up, they might like the /whois extension for graph-nav/discovery

### Action Items

- [ ] BF will open [tracking] issues marked as needed in the minutes

## Meeting - 05 Nov 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/bbdgfZU8LqrqN09HP_vsqSbH09ZTtp6DsD_dIlqwIRjz3eFWzMjWsApug_EcHvwh.fnmCSY8erTMEZoQ-)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Robert: Contribute to the did WebVH threat model.
2. Stephen: Propose weekly meetings instead of bi-weekly to nail down spec changes before Christmas.
3. Stephen: Work with Juan to move the meeting time 2 hours earlier.
4. DONE Stephen: Create a standalone did VH repository without reliance on VHLog.
5. Stephen: Send emails to serious implementers, particularly Affiniti, to get their views on proposed spec changes.
6. Stephen: Get a definition of what is different between the 1.0 spec and the internationalization changes Robert added.
7. Stephen: Try to contact the China Mobile representative to get feedback on internationalization issues.
8. DONE Stephen: Review Brian's set of VH log comments.
9. Bumblefudge: Take the VHLog incubation discussion offline with Stephen.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - Show Time! DID Methods Working Group at W3C approved. The WG will shepard interested communities in getting their DID Method standardized at W3C. Let's get did:webvh standardized! Links:
        - [Working Group Charter:](https://www.w3.org/2026/09/proposed-did-methods-wg-charter.html)
        - [Kickoff Meeting Presentation](https://docs.google.com/presentation/d/1QewvY6gNTRYZI7WvLquoz74S05TODvU_qPEl2k8NoYI/edit?slide=id.g3fa75b1f434_0_23#slide=id.g3fa75b1f434_0_23) 
        - [Kickoff Meeting Notes](https://pad.w3.org/p/w3c_methods_wg_TPAC_2026)

3. Status updates on the implementations

    1. [TS] -- 3.0.0 released!
    2. [Credo-TS] -- 
    3. [Python] -- 
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- PRs merged with new tests, new test run, new failures -- issues to be added
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE Stephen: Get Ankar to review Robert's work on internationalization and the proposed spec changes.
    2. DONE Robert: Complete the final PR for React Native support for a pluggable IDNA library before releasing 3.0.
    3. IN PROGRESS Robert: Work on getting the 3.0 implementation into Credo.
    4. DONE Colton: Send the links to the recording of his presentation and the repository to Stephen.
    5. DONE Stephen: Add Colton's presentation recording and repository link to the meeting notes.
    6. IN PROGRESS Community members: Review the issue raised by Benjamin Goring on the spec regarding did:scid compatibility and provide feedback.
    7. IN PROGRESS Community members: Review the PR regarding the IDN issue and provide feedback, especially those with internationalization experience.

5. did:webvh DID Method Standardization at W3C -- [Slides](https://docs.google.com/presentation/d/1a6SdlSQYdv5cpGAwJ9NIt723qiGg3yOM-G9_1Q0HAlI/edit?usp=sharing)
    - Mechanical steps:
        - Convert the spec from SpecUp to ReSpec
            - Ideally, either ReSpec Markdown or Bikeshed format
        - Create spec repo at W3C
            - With history, I hope, but not sure that is possible
            - Need to keep v1.0 spec at DIF, may be useful to keep other specs there.
        - Move Test Suite repo to W3C.
            - Would like a review of the Test Suite -- is it sufficient?
    - Threat Model - need to create
        - Start from the DID Resolution Threat Model to start.
        - Update the diagram (the starting point!) to reflect did:webvh.
        - Use Claude to generate the draft version.
        - Iterate.
    - Other elements remain at DIF -- implementations, Info site, etc.

6. The Big Standardization Question:
    - Do we go with v1.0 (easy) or Version Next (harder)
    - Discuss...
    - If Version Next, what do we include?

7. Recent and Ongoing didwebvh-ts Library Evolution

    1. [Open PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls), [Recently Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-01+sort%3Aupdated-desc)
        1. Reviews of PRs happening.
    3. Security report from MG
    4. Version 3.0.0 -- Status: DONE!!! Actually 3.0.1, but that's OK.
        1. *Notes to be added*

8. New specs -- [VH-Log](https://swcurran.github.io/VH-Log/) and [did:vh](https://swcurran.github.io/didvh/), along with an [experimental did:webvh version based on VL Log](https://identity.foundation/didwebvh/experimental/).

9. Open Discussion -- what else do you want to discuss?

    1. Witnesses -- more thinking (just a little).
        1. If we do the prerotation for witnesses, we cannot do pruning, as we need the full sequence of proofs, with all of the hashes.
        2. I've been thinking about trying to add the technique to be inherent in Data Integrity proofs. Suggestion from Manu Sporny was to make it a cryptosuite, where the sequence number and `nextKeyHashes` are within the proof, so there is nothing to add to the Data Integrity proof. This allows for an easy way to add this approach for use cases that could make use of it. That would also keep the witness proofs simple -- with the payload for the proof the `versionId` as it is today.

    2. Some specs that we should look at to see if they could be helped through the use of the VH capabilities we have.
        - [FEP-ef61: Portable Objects](https://codeberg.org/fediverse/fep/src/branch/main/fep/ef61/fep-ef61.md): Portable ActivityPub objects with server-independent IDs.
        - [Juan's thinking around FEP-ef61-type concepts](https://codeberg.org/bumblefudge/cipub): Put more concretely, these prototypes show backwards-compatible architectures for adding DIDs, RFC-6920 content-identifiers and URIs, non-repudiable Data Integrity signatures, and DID URLs as permalinks to ActivityPub. As part of a bigger conversation about decentering HTTPS URLs in today's Fediverse, I hope these will inspire design collaborations and well-grounded exchanges of ideas that result in new superpowers for ActivityPub.

    3.  Next Version -- items:
        - Pre-rotation required.
        - Ensure non-normative items are clearly that.
        - Witnesses -- keys are hashes only, with pre-rotation.
            - Saves space when using PQC
            - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
        - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance)
            - Point to the currently being ratified for Data Integrity.
            - Cannot move back once changed to PQC.
            - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as required by the DID Controller.
        - versionNumber as a parameter -- add to spec
        - in-line witnesses
        - no domain DIDs
        - Heartbeat -- must publish a new version within a time period
        - Bare IP addresses with HTTPS
        - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)
        - did:scid support

## Meeting - 22 Oct 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/HTK59SwiH5nF16YjV1Fvmq6r8HW-P0NlTVOrywzWrVii5ztkJRcTjgfk9qVId2TL.9blbtrv9MkPFI7aH)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Stephen: Get Ankar to review Robert's work on internationalization and the proposed spec changes.
2. Robert: Complete the final PR for React Native support for a pluggable IDNA library before releasing 3.0.
3. Robert: Work on getting the 3.0 implementation into Credo.
4. Colton: Send the recording of his presentation and the repository link to Stephen.
5. Stephen: Add Colton's presentation recording and repository link to the meeting notes.
6. Community members: Review the issue raised by Benjamin Goring on the spec regarding did:skid compatibility and provide feedback.
7. Community members: Review the PR regarding the IDN issue and provide feedback, especially those with internationalization experience.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - [Draft VH Log Spec](https://swcurran.github.io/VH-Log)
    - [Draft did:vh Spec](https://swcurran.github.io/didvh)
    - [Experimental did:webvh spec based on VH Log](https://identity.foundation/didwebvh/experimental/)

3. Status updates on the implementations

    1. [TS] -- So many PRs going in...
    2. [Credo-TS] -- 
    3. [Python] -- 
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- PR submit re: i18n
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE Stephen: Merge the PR that updates the editor's draft for path handling, marking implicit inclusion of files and WHOIS services as at-risk.
    2. Stephen: Register did:vh as a DID method.
    3. DONE Dmitri: Review VH log and did:vh spec, and provide feedback via PRs or comments.
    4. Brian: Review the security assessment report from MG on did:webvh.
    5. DONE Stephen: Create an experimental version of did:webvh based on VHLog, clearly marked as experimental, and include it in the specs repository.
    6. Dmitri: Define a crypto suite for pre-rotation, incorporating sequence number and next key hashes into the proof.
    7. Dmitri: Dive deeper into did:webs and KERI specs to identify convergence opportunities.

5. Recent and Ongoing didwebvh-ts Library Evolution

    1. [Open PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls), [Recently Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-01+sort%3Aupdated-desc)
        1. Reviews of PRs happening.
        2. Uncovered a bit of a hole -- i18n handling in domain names. Proposal to use A-Labels, reject Unicode (needs heavyweight package, DID-Core requires). Need to add a new react native capability for pluggable IDNA -- last thing before 3.0.0.
    3. Security report from MG
    4. Version 3.0.0 -- Status:
        1. *Notes to be added*

6. Colton -- welcome (back)!!!
    - New OS Application -- [Wyvrn](https://chat.wyvrn.app/) chat application built on DIDComm -- with multiple devices per user.
    - See this [presentation about the multi-device handling](https://wyvrn-cloud.github.io/user-group-presentations/identity-vs-device-dids/).
    - See this [presentation about extended the handling to be based on did:webvh](https://wyvrn-cloud.github.io/user-group-presentations/public-addresses/)
        - Use case -- `did:peer:4` DID -- like did:key with services, etc.
        - Reserve a did:webvh DID -- invite with profile for connection.
        - OS Code for a service that does this is [here](https://github.com/wyvrn-cloud/services/tree/master/services/did-host)
        - In chat messages - seeing did:web or did:webvh add as card
            - If did:web check for also known as did:webvh -- use did:webvh
        - Handles multiple devices -- device DID, identity DID -- all devices can decrypt -- devices use device DIDs to communicate
        - Example from Colton: Here's an example of what how I'm using did:web/did:webvh for resolution: [https://chat.wyvrn.app/dl/did:web:id.wyvrn.app:frostyfrog](https://chat.wyvrn.app/dl/did:web:id.wyvrn.app:frostyfrog) That link attempts to open a deeplink to establish a connection, but it also fetches the did:web, then the did:webvh, cross-checks the two, then it fetches the whois.vp which contains an embedded pfp, banner image, and the user's name. Essentially, it contains the "user's profile" so you can see who you're connecting to.

7. Linked In message:
>      I'm Syed, CTO of Bindable AI. We use did:webvh for AI agent
>      identity and are preparing to open source a package that
>      creates WebVH identities (with did:web alongside) and binds
>      them to AI agents. I just emailed DIF operations about a joint
>      agent example and launch with the WebVH community.

- Presentation from Bindable AI about what they are doing and an and excellent discussion about how there would be mutual benefits in working with the DIF (broadly) and did:webvh (specifically) communities in building out capabilities and awareness of did:webvh in the agentic world.

7. New specs -- [VH-Log](https://swcurran.github.io/VH-Log/) and [did:vh](https://swcurran.github.io/didvh/), along with an [experimental did:webvh version based on VL Log](https://identity.foundation/didwebvh/experimental/).

   - Benjamin Goering [issue on did:scid:vh](https://github.com/decentralized-identity/didwebvh/issues/305)
       - Since the did:webvh MUST have a did:webvh `id` how do you have a `did:scid:vh` DID?
   - Before we propose did:vh broadly, we should investigate the ramifications of it and looking at other similar DID Methods. The following list is from Dmitri:
       - CEL (the cryptographic event log on which did:cel was originally based on)
       - did:cel
       - KERI TEL/KEL/CESR
       - IETF SCITT / CT Merkle Logs
       - Gordian Provenance Marks (that's Christopher Allen's / Blockchain Commons stuff)
       - I'm fairly sure I looked at adobe et al's C2PA as well
   - Could one way to deliver the DID Log be to use the same mechanism as did:btcr2 of passing the DID Log in the DID resolution options and the resolver tells you if it is the latest. 

8. IDN Spec Issue discovered in didwevh-ts -- [PR to Spec](https://github.com/decentralized-identity/didwebvh/pull/304)
    - Did a lot in the first pass with Ankur Banerjee/Cheqd -- not right?
    - Discussion notes...

9. Open Discussion -- what else do you want to discuss?

    1. Witnesses -- more thinking (just a little).
        1. If we do the prerotation for witnesses, we cannot do pruning, as we need the full sequence of proofs, with all of the hashes.
        2. I've been thinking about trying to add the technique to be inherent in Data Integrity proofs. Suggestion from Manu Sporny was to make it a cryptosuite, where the sequence number and `nextKeyHashes` are within the proof, so there is nothing to add to the Data Integrity proof. This allows for an easy way to add this approach for use cases that could make use of it. That would also keep the witness proofs simple -- with the payload for the proof the `versionId` as it is today.

    2. Some specs that we should look at to see if they could be helped through the use of the VH capabilities we have.
        - [FEP-ef61: Portable Objects](https://codeberg.org/fediverse/fep/src/branch/main/fep/ef61/fep-ef61.md): Portable ActivityPub objects with server-independent IDs.
        - [Juan's thinking around FEP-ef61-type concepts](https://codeberg.org/bumblefudge/cipub): Put more concretely, these prototypes show backwards-compatible architectures for adding DIDs, RFC-6920 content-identifiers and URIs, non-repudiable Data Integrity signatures, and DID URLs as permalinks to ActivityPub. As part of a bigger conversation about decentering HTTPS URLs in today's Fediverse, I hope these will inspire design collaborations and well-grounded exchanges of ideas that result in new superpowers for ActivityPub.

    3.  Next Version -- items:
        - Pre-rotation required.
        - Ensure non-normative items are clearly that.
        - Witnesses -- keys are hashes only, with pre-rotation.
            - Saves space when using PQC
            - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
        - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance)
            - Point to the currently being ratified for Data Integrity.
            - Cannot move back once changed to PQC.
            - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as required by the DID Controller.
        - versionNumber as a parameter -- add to spec
        - in-line witnesses
        - no domain DIDs
        - Heartbeat -- must publish a new version within a time period
        - Bare IP addresses with HTTPS
        - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

## Meeting - 08 Oct 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/nqNlyxa0PVW2HPmaciyVtfxEBp6BW7XI8vi9UOrUjayorSRQAAHxvI_TLvxdagc.iRlpkNgHO3ylOj4o)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Stephen: Merge the PR that updates the editor's draft for path handling, marking implicit inclusion of files and WHOIS services as at-risk.
2. Stephen: Register did:vh as a DID method.
3. Dmitri: Review VH log and did:vh spec, and provide feedback via PRs or comments.
4. Brian: Review the security assessment report from MG on did:webvh.
5. Stephen: Create an experimental version of did:wbvh based on VHLog, clearly marked as experimental, and include it in the specs repository.
6. Dmitri: Define a crypto suite for pre-rotation, incorporating sequence number and next key hashes into the proof.
7. Dmitri: Dive deeper into did:webs and KERI specs to identify convergence opportunities.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - [Draft VH-Log Spec](https://swcurran.github.io/VH-Log)
    - [Draft did:vh Spec](https://swcurran.github.io/didvh)
    - [Post on DIF Slack](https://difdn.slack.com/archives/C4X1Z0T7H/p1791270445150309) about an [article](https://sarkazein.substack.com/p/i-read-two-identity-specs-line-by?r=1rmqyn) about a [paper comparing did:webvh and did:webplus](https://sarkazein.substack.com/p/i-read-two-identity-specs-line-by?r=1rmqyn)

3. Status updates on the implementations

    1. [TS] -- PRs continue to be merged.
    2. [Credo-TS] -- 
    3. [Python] -- 
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- 
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE Brian: Re-review PR 177 and 178 for the didwebvh-ts library.
    2. DONE Brian: Send a PR to address the issue related to key authorized normalization and relative vs absolute paths.
    3. DONE Stephen: Run the test suite against the latest for all implementations.
    4. DONE Stephen: Submit a PR to fix the markdown and section headers in the did WebVH spec (sections 3.8, 3.9, 3.10).
    5. DONE Stephen: Take a cut at updating the Path Handling section in the did WebVH spec for the 'next' version, separating it from version 1.0.
    6. [DONE](https://github.com/w3c/vc-data-integrity/issues/373) Stephen: Raise an issue with the Data Integrity Group to propose a new crypto suite for post-quantum resistance (pre-rotation of witness keys).
    7. DONE Stephen: Investigate and propose the creation of a separate DID method spec (did:vh) that does not have a domain component.
    8. DONE Dmitri: Conduct prior research to position the proposed did:vh method with regards to existing methods like did:scid:vh, did:cel, did:webs.
    9. DONE Stephen: Work more on extracting a VH-Log specification into a standalone document that both did:webvh and did:vh DID Method specs can reference.

5. Recent and Ongoing didwebvh-ts Library Evolution

    1. [Open PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls), [Recently Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-01+sort%3Aupdated-desc)
        1. One big PR to be done -- a couple of small issues - Robert to respond and should be good, and a couple of small ones.
    3. Security report from MG
    4. Version 3.0.0 -- Status:
        1. Notes to be added

6. Not waiting for DID Resolution Spec to add "PathHandling" service `type` for path handling and let's move forward with the "right way" to do path handling in did:webvh itself.
    1. Reviewed the current Path Handling/Whois section of the did:webvh and found a number of issues -- see [Issue 294](https://github.com/decentralized-identity/didwebvh/issues/294). Problems/mistakes are listed there -- lots of them! I think the intent is clear and correct, but the phrasing and structure of the content is incorrect.
    2. [PR](https://github.com/decentralized-identity/didwebvh/pull/297) added that is for the Editor's Draft -- not v1.0.
    3. At risk flag added. If we remove it:
        1. Do we make it optional via a flag?
        2. Do we continue to support it for DIDs created as v1.0 DIDs?
            1. Note that the DID Controller must explicitly update to v2.0 (or whatever) and at the same time can decide if they want explicit services.

7. New specs -- [VH-Log](https://swcurran.github.io/VH-Log/) and [did:vh](https://swcurran.github.io/didvh/).

   - Ideas on how to publish an alternate did:webvh spec based on VH Log.
   - Interesting VH Log issues:
       - Adding Watchers to the resolution options to support duplicity checking and reporting, along with a "mincopies" setting that says how many must match. Included in that is how the checking is done -- e.g. checking the versionId value vs. a full verification.
       - Question: do we allow specializations to define their own "minimum time between versions" rule -- larger or smaller than the did:webvh 1 second rule based on use case?
       - Next up -- do we target VH Log at v1.0 of did:webvh or move it forward?
           - Big thing for me is making pre-rotation always on (and the impact of that on witnesses). See this [Data Integrity issue 373](https://github.com/w3c/vc-data-integrity/issues/373).

   - Glenn's comments: did:vh is did:webvh without a domain component in the DID Method-specific part of the identifier (first example below). Stephen would like that we retain did:webvh for when the domain is present (e.g. we do NOT include the second example). But the third example (below) is intriguing. How can we get the DID Log stored "anywhere" on the internet -- not tied to an HTTP URL, and perhaps on a blockchain? By definition, it has to be a URL that references a "folder" that can hold both the log and witness.json files.

> did:vh:scid = verifier knows how to resolve this
> ~~did:vh:scid:domain:path = webvh~~
> did:vh:scid?ref=redis://dids = A pointer to some custom implementation that the verifier would know what to do with -- example a magnet link such as used with Bittorrent

   - Before we propose did:vh broadly, we should investigate the ramifications of it and looking at other similar DID Methods. The following list is from Dmitri:
       - CEL (the cryptographic event log on which did:cel was originally based on)
       - did:cel
       - KERI TEL/KEL/CESR
       - IETF SCITT / CT Merkle Logs
       - Gordian Provenance Marks (that's Christopher Allen's / Blockchain Commons stuff)
       - I'm fairly sure I looked at adobe et al's C2PA as well
   - Could one way to deliver the DID Log be to use the same mechanism as did:btcr2 of passing the DID Log in the DID resolution options and the resolver tells you if it is the latest. 

8. Witnesses -- more thinking (just a little).
    1. If we do the prerotation for witnesses, we cannot do pruning, as we need the full sequence of proofs, with all of the hashes.
    2. I've been thinking about trying to add the technique to be inherent in Data Integrity proofs. Suggestion from Manu Sporny was to make it a cryptosuite, where the sequence number and `nextKeyHashes` are within the proof, so there is nothing to add to the Data Integrity proof. This allows for an easy way to add this approach for use cases that could make use of it. That would also keep the witness proofs simple -- with the payload for the proof the `versionId` as it is today.

9. Some specs that we should look at to see if they could be helped through the use of the VH capabilities we have.
    - [FEP-ef61: Portable Objects](https://codeberg.org/fediverse/fep/src/branch/main/fep/ef61/fep-ef61.md): Portable ActivityPub objects with server-independent IDs.
    - [Juan's thinking around FEP-ef61-type concepts](https://codeberg.org/bumblefudge/cipub): Put more concretely, these prototypes show backwards-compatible architectures for adding DIDs, RFC-6920 content-identifiers and URIs, non-repudiable Data Integrity signatures, and DID URLs as permalinks to ActivityPub. As part of a bigger conversation about decentering HTTPS URLs in today's Fediverse, I hope these will inspire design collaborations and well-grounded exchanges of ideas that result in new superpowers for ActivityPub.

10.  Next Version -- items:
    - Pre-rotation required.
    - Ensure non-normative items are clearly that.
    - Witnesses -- keys are hashes only, with pre-rotation.
        - Saves space when using PQC
        - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
    - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance)
        - Point to the currently being ratified for Data Integrity.
        - Cannot move back once changed to PQC.
        - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as required by the DID Controller.
    - versionNumber as a parameter -- add to spec
    - in-line witnesses
    - no domain DIDs
    - Heartbeat -- must publish a new version within a time period
    - Bare IP addresses with HTTPS
    - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

11. Open Discussion -- what else do you want to discuss?

## Meeting - 10 Sep 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/RcY5eo-mNSkWAqEqUWJkpoIP3vcP7BJaZkkejbhkc1_6UVhwudjy20brqEq7FcdR.-9uo4AcVk6bwXbdm)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. DONE Brian: Re-review PR 177 and 178 for the didwebvh-ts library.
2. DONE Brian: Send a PR to address the issue related to key authorized normalization and relative vs absolute paths.
3. Stephen: Run the test suite against the latest for all implementations.
4. Stephen: Submit a PR to fix the markdown and section headers in the did WebVH spec (sections 3.8, 3.9, 3.10).
5. Stephen: Take a cut at updating the Path Service section in the did WebVH spec for the 'next' version, separating it from version 1.0.
6. Stephen: Raise an issue with the Data Integrity Group to propose a new crypto suite for post-quantum resistance (pre-rotation of witness keys).
7. Stephen: Investigate and propose the creation of a separate DID method spec (did:vh) that does not have a domain component.
8. Dmitri: Conduct prior research to position the proposed did:vh method with regards to existing methods like did:scid:vh, did:cel, did:webs.
9. Stephen: Work more on extracting a VH-Log specification into a standalone document that both did:webvh and did:vh DID Method specs can reference.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - None

3. Status updates on the implementations

    1. [TS] -- PRs continue to be merged.
    2. [Credo-TS] -- 
    3. [Python] -- 
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- 
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. Stephen: Update the witness proof structure in the [slides](https://docs.google.com/presentation/d/1fgMlbtz6dmsiedEsnTlHvUosmUtCsup2T_vCnw5nzdU/edit?usp=sharing) to reflect the agreed changes (move nextKeyHash and witness ID out of the proof object, sign over versionId, witnessId, and nextKeyHash, and clarify that witness ID is a unique string).
    2. All maintainers with TS knowledge: Continue to review and merge outstanding PRs in the TS library to progress towards version 3.0.
    3. Stephen: Add the ThisDid.com universal resolver to the did-web test suite and ensure it is included in future testing.

5. Recent and Ongoing didwebvh-ts Library Evolution

    1. [Open PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls), [Recently Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-01+sort%3Aupdated-desc)
    2. Version 3.0.0 -- Status:
        1. address the issues raised by hacdias (Credo-Ts contributor/maintainer)
        2. address the issue raised by @Brian Richter
        3. add API methods for a controller to engage in the witnessing lifecycle (get current witnessing requirements, verify returned proofs against log before publishing)
        4. amend the API signing method for the witness to engage in the witnessing lifecycle (verify history against local copy then sign the log+latest proposed entry)
        5. Nice to have but not critical for 3.0.0 - restructure the internal cryptography into a cryptosuite (like the one built by @Patrick St-Louis and @Brian Richter for the credo-ts wrapper) so that verifier and signer interfaces are no longer raw bytes but data integrity proof shaped. Policy (suite selection) remains under the control of the library
    3. Still Needed: More reviewers

6. Not waiting for DID Resolution Spec to add "PathService" path handling and let's move forward with the "right way" to do path handling in did:webvh itself.
    1. Reviewed the current Path Handling/Whois section of the did:webvh and found a number of issues -- see [Issue 294](https://github.com/decentralized-identity/didwebvh/issues/294). Problems/mistakes are listed there -- lots of them! I think the intent is clear and correct, but the phrasing and structure of the content is incorrect.
    2. Let's discuss the issues found.
    3. Let's decide on next steps.

7. Glenn's comment on Signal about did:vh idea.

   - did:vh is did:webvh without a domain component in the DID Method-specific part of the identifier (first example below).  To be clear, I would favor retaining did:webvh for when the domain is present (e.g. not the second example). But the third example (below) is intriguing. How can we get the DID Log stored "anywhere" on the internet -- not tied to an HTTP URL, and perhaps on a blockchain? By definition, it has to be a URL that references a resource.

> did:vh:scid = verifier knows how to resolve this
> did:vh:scid:domain:path = webvh
> did:vh:scid?ref=redis://dids = A pointer to some custom implementation that the verifier would know what to do with -- example a magnet link such as used with Bittorrent

   - Should we propose did:vh? Let's start by investigating the ramifications of it and looking at other similar DID Methods. Look at did:scid:vh, did:webs, did:cel...
   - Within did:webvh or a separate DID Method? Separate.
       - Increases the pressure to extract a VH-Log spec, and then did:webvh and did:vh depend.
   - Could one way to deliver the DID Log be to use the same mechanism as did:btcr2 of passing the DID Log in the DID resolution options and the resolver tells you if it is the latest. 

7. Witnesses -- more thinking (just a little).
    1. If we do the prerotation for witnesses, we cannot do pruning, as we need the full sequence of proofs, with all of the hashes.
    2. I've been thinking about trying to add the technique to be inherent in Data Integrity proofs. Suggestion from Manu Sporny was to make it a cryptosuite, where the sequence number and `nextKeyHashes` are within the proof, so there is nothing to add to the Data Integrity proof. This allows for an easy way to add this approach for use cases that could make use of it. That would also keep the witness proofs simple -- with the payload for the proof the `versionId` as it is today.

8. Some specs that we should look at to see if they could be helped through the use of the VH capabilities we have.
    - [FEP-ef61: Portable Objects](https://codeberg.org/fediverse/fep/src/branch/main/fep/ef61/fep-ef61.md): Portable ActivityPub objects with server-independent IDs.
    - [Juan's thinking around FEP-ef61-type concepts](https://codeberg.org/bumblefudge/cipub): Put more concretely, these prototypes show backwards-compatible architectures for adding DIDs, RFC-6920 content-identifiers and URIs, non-repudiable Data Integrity signatures, and DID URLs as permalinks to ActivityPub. As part of a bigger conversation about decentering HTTPS URLs in today's Fediverse, I hope these will inspire design collaborations and well-grounded exchanges of ideas that result in new superpowers for ActivityPub.

9.  Next Version -- items:
    - Pre-rotation required.
    - Ensure non-normative items are clearly that.
    - Witnesses -- keys are hashes only, with pre-rotation.
        - Saves space when using PQC
        - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
    - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance)
        - Point to the currently being ratified for Data Integrity.
        - Cannot move back once changed to PQC.
        - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as required by the DID Controller.
    - versionNumber as a parameter -- add to spec
    - in-line witnesses
    - no domain DIDs
    - Heartbeat -- must publish a new version within a time period
    - Bare IP addresses with HTTPS
    - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

10. Open Discussion -- what else do you want to discuss?

## Meeting - 27 Aug 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/LYt1Sibhl36pTV9Zi0CDpperAIQBYYI-Kaycc-Kg1vCTLyUFfuWwr4XETLR2pxar.2PPmMxqMW2u8696u)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Stephen: Update the witness proof structure in the [slides](https://docs.google.com/presentation/d/1fgMlbtz6dmsiedEsnTlHvUosmUtCsup2T_vCnw5nzdU/edit?usp=sharing) to reflect the agreed changes (move nextKeyHash and witness ID out of the proof object, sign over versionId, witnessId, and nextKeyHash, and clarify that witness ID is a unique string).
2. All maintainers with TS knowledge: Continue to review and merge outstanding PRs in the TS library to progress towards version 3.0.
3. Stephen: Add the ThisDid.com universal resolver to the did-web test suite and ensure it is included in future testing.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - thisdid.com is a new DIF-hosted repo for a Universal Resolver that has a did:webvh resolver (wrapper for [TS])

3. Status updates on the implementations

    1. [TS] -- PRs merged -- ready for 3.0.0?
    2. [Credo-TS] -- 
    3. [Python] -- PR merged re: JCS library to use
    4. [Rust] -- 
    5. [Server-Py] -- Challenges this week in using a public instance of the server for [did:webvh ACA-Py Plugin] PR integration testing. Reverted to use containerized instance to fix the challenge. Investigation ongoing.
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- added didthis resolver -- should I merge that?
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. Stephen: Open an issue for the proposed witness key rotation and pre-rotation mechanism as part of the 2.0 discussion.
    2. Stephen: Continue work on extracting the VHLog as a standalone spec and reposition DidWebVH to depend on it.
    3. Dmitri: Review the open PRs for the TS implementation of DIDWeb to help with the 3.0 release.
    4. Dmitri: Send Stephen the list of hash log formats/specs that were compared during the due diligence for DidWebVH log.
    5. Brian: Keep an eye on the JavaScript/TS PRs and provide reviews as needed.

5. Recent and Ongoing didwebvh-ts Library Evolution

    1. [Open PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls), [Recently Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-01+sort%3Aupdated-desc)
    2. To Do:
        1. List...
    4. Version 3.0.0 -- Status:
        1. To Do...
    5. Still Needed: More reviewers

6. Witnesses, Thresholds, Key Rotation and PreRotation -- An Idea
    1. [Slides](https://docs.google.com/presentation/d/1fgMlbtz6dmsiedEsnTlHvUosmUtCsup2T_vCnw5nzdU/edit?usp=sharing)
    2. Several updates were proposed during the meeting. Those will be added and an issue opened to propose this approach.
    3. Concern -- does this approach invalidate pruning, as pruning loses the commit stream.
        - Does that matter?
        - It is likely that even without pruning, the data is smaller than if using PQ.
        - Does offering both a pruned and unpruned file make sense?
    4. Idea: If this is a valid PQ-resillant approach, should we propose adding it to the Data Integrity Working Group?
        - Benefit: For use cases that allow it, use pre-rotation to be PQ Safe with traditional crypto algos
        - Impact -- add a "nextKeyHashes" to the DI model -- string or array of multihash commits to keys
        - Use cases only where there is a sequence of proofs. However, not useful for issuers, for example, where there is no sequence.

7. Glenn's comment on Signal about did:vh idea.

   - did:vh is did:webvh without a domain component in the DID Method-specific part of the identifier (first example below).  To be clear, I would favor retaining did:webvh for when the domain is present (e.g. not the second example). But the third example is intriguing. How can we get the DID Log stored "anywhere" on the internet -- not tied to a domain?

> did:vh:scid = verifier knows how to resolve this
> did:vh:scid:domain:path = webvh
> did:vh:scid?ref=redis://dids = A pointer to some custom implementation that the verifier would know what to do with

7. Next Version -- items:
    - Pre-rotation required.
    - Ensure non-normative items are clearly that.
    - Witnesses -- keys are hashes only, with pre-rotation.
        - Saves space when using PQC
        - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
    - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance)
        - Point to the currently being ratified for Data Integrity.
        - Cannot move back once changed to PQC.
        - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as required by the DID Controller.
    - versionNumber as a parameter -- add to spec
    - in-line witnesses
    - no domain DIDs
    - Heartbeat -- must publish a new version within a time period
    - Bare IP addresses with HTTPS
    - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

8. Open Discussion -- what else do you want to discuss?

## Meeting - 13 Aug 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/yaoUVkWOXaYXl8tMTLuySEh2bjbW49g97zOWiSlTHAye7R8vO6-PpDndIyMz5AMi.cLnsY1JLsMEsi9bs)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Stephen: Open an issue for the proposed witness key rotation and pre-rotation mechanism as part of the 2.0 discussion.
2. Stephen: Continue work on extracting the VHLog as a standalone spec and reposition DidWebVH to depend on it.
3. Dmitri: Review the open PRs for the TS implementation of DIDWeb to help with the 3.0 release.
4. DONE Dmitri: Send Stephen the list of hash log formats/specs that were compared during the due diligence for DidWebVH log.
5. Brian: Keep an eye on the JavaScript/TS PRs and provide reviews as needed.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - The VH file format is being proposed in the [
App Connect for Wallet Attached Storage Spec - here](https://interop-alliance.github.io/app-connect-spec/#resource-log-profile). Separating out VH-Log from the did:webvh DID Method Specification would be very helpful.

3. Status updates on the implementations

    1. [TS] -- More reviewers, please!
    2. [Credo-TS] -- 
    3. [Python] -- 
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- 
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE Stephen: ~~Verify and ensure a new release for the Python implementation is made if not~~ already done.
    2. Stephen: Push for reviews on the three PRs (159, 163, and 149) for the didwebvh-ts implementation.
    3. Stephen: Reach out to people to get more reviewers for the codebase.
    4. Stephen: Review the PR submitted to the DID Resolver repository regarding method-specific parsers.
    5. Robert: Complete the final code cleanup PR for the didwebvh-ts implementation (collapsing redundant method files and generating a migration document for 2.x to 3.0).
    6. All participants: Consider and discuss the practical use of witnesses and potential changes to the threshold model for future versions.

5. Recent and Ongoing didwebvh-ts Library Evolution

    1. [Open PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls), [Recently Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-01+sort%3Aupdated-desc)
    2. To Do:
        1. List
    4. Version 3.0.0 -- Status:
        1. To Do?
    5. Still Needed: More reviewers

6. Witnesses, Thresholds, Key Rotation and PreRotation -- An Idea
    1. [Slides](https://docs.google.com/presentation/d/1fgMlbtz6dmsiedEsnTlHvUosmUtCsup2T_vCnw5nzdU/edit?usp=sharing)
    2. Several updates were proposed during the meeting. Those will be added and an issue opened to propose this approach.

7. Next Version -- items:
    - Pre-rotation required.
    - Ensure non-normative items are clearly that.
    - Witnesses -- keys are hashes only, with pre-rotation.
        - Saves space when using PQC
        - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
    - PQC -- ML-DSA 44 or 65 (probably 65 is preferred per NIST guidance)
        - Point to the currently being ratified for Data Integrity.
        - Cannot move back once changed to PQC.
        - May not be needed at all for DID Log Verification if PQ is achieved with pre-rotation. PQC is then left to the DIDDoc, as required by the DID Controller.
    - versionNumber as a parameter -- add to spec
    - in-line witnesses
    - no domain DIDs
    - Heartbeat -- must publish a new version within a time period
    - Bare IP addresses with HTTPS
    - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

8. Open Discussion -- what else do you want to discuss?

## Meeting - 30 Jul 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/Fe4m49Vlp6ihahrqit2IvpCnJ4q3KtXVXY8GVN4Wf1raHXs3CTKNnYxY-3EnBOvs.80b_cSbX4_7fxJmZ)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. DONE Stephen: ~~Verify and ensure a new release for the Python implementation is made if not~~ already done.
2. Stephen: Push for reviews on the three PRs (159, 163, and 149) for the didwebvh-ts implementation.
3. Stephen: Reach out to people to get more reviewers for the codebase.
4. Stephen: Review the PR submitted to the DID Resolver repository regarding method-specific parsers.
5. Robert: Complete the final code cleanup PR for the didwebvh-ts implementation (collapsing redundant method files and generating a migration document for 2.x to 3.0).
6. All participants: Consider and discuss the practical use of witnesses and potential changes to the threshold model for future versions.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - DIF Blog Post about [did:webvh Contributions](https://blog.identity.foundation/significant-donations-from-did-webvh-community/)
    - DID Resolution spec goes into Candidate Review (CR)
    - All Test Suite tests now pass across all implementations

3. Status updates on the implementations

    1. [TS] -- 3.0 updates nearly complete
    2. [Credo-TS] -- Update to new library deferred until 3.0.
    3. [Python] -- ~~Need a new release~~ Release 1.0.1 published
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- 
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. Stephen: Update the did:webvh information site with additional implementations.
    2. Stephen: Investigate and implement a GitHub action to run the test suite for each PR in the TS repo.
    4. DONE Stephen: Do a PR to the Python implementation to fix the issue of accepting an invalid witness parameter.
    5. DONE Robert: Seek reviewers for the big PR in the Did WebVHTF library.
    6. Stephen: Start doing PRs to the main line spec for the next version, issue by issue.
    7. DONE Robert: Ask the cryptography engineer to join a future call to discuss post-quantum cryptography options.
    8. Stephen: Work on extracting the VH-Log spec from the did:webvh spec.
    9. Stephen: Work on including the heartbeat mechanism in the next version of the spec.
    10. DONE Stephen: Do a PR today to update the Java EECC status and test vectors in the test suite.

5. Test Suite Fails:

None!! A "run-all" update PR merged to emphasize that status.

6. Recent and Ongoing didwebvh-ts Library Evolution

    1. [PR](https://github.com/decentralized-identity/didwebvh-ts/pull/157) Refactor method.v1.0.ts
    2. To Do:
        1. Moving the storage handling outside of the library.
        2. Witness -- review the chain other than the tip -- separation of witness and controller.
    4. Version 3.0.0 -- is now pending
        1. Current 3 PRs
        2. Additional PR: Collapsing depth following the removal of 0.5.
        3. Migration guide -- evolving as changes are made.
    6. [Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-07-13+sort%3Aupdated-desc)
    7. Needed: More reviewers

7. Witnesses, Thresholds, and PreRotation

8. Next Version -- items:
    - Pre-rotation required.
    - PQC -- ML-DSA 44 or 65
        - Point to the currently being ratified for Data Integrity.
        - Cannot move back once changed to PQC.
    - Ensure non-normative items are clearly that.
    - Witnesses -- keys are hashes only.
        - Saves space when using PQC
        - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
    - versionNumber as a parameter -- add to spec
    - in-line witnesses
    - no domain DIDs
    - Heartbeat -- must publish a new version within a time period
    - Bare IP addresses with HTTPS
    - Separate Spec? Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

9. [PRs](https://github.com/decentralized-identity/didwebvh/pulls) to review

10. [Issues](https://github.com/decentralized-identity/didwebvh/issues) to review

11. Open Discussion -- what else do you want to discuss?


## Meeting - 16 Jul 2026

Time: 9:00 Pacific / 18:00 Central Europe

Recording: [Zoom Recording and Chat Transcript](https://us02web.zoom.us/rec/share/ozwJX_oAGO6vAMzvJ53D0r-6SKYOK8UMiVa_pbouVeIKLESSJLaEqG57VonDSb5d.xbTRKTpDENc58bQ6)

### To Do's from this Meeting (as generated by Zoom):<!-- omit in toc -->

1. Stephen: Update the did:webvh information site with additional implementations.
2. Stephen: Investigate and implement a GitHub action to run the test suite for each PR in the TS repo.
4. DONE Stephen: Do a PR to the Python implementation to fix the issue of accepting an invalid witness parameter.
5. Robert: Seek reviewers for the big PR in the Did WebVHTF library.
6. Stephen: Start doing PRs to the main line spec for the next version, issue by issue.
7. Robert: Ask the cryptography engineer to join a future call to discuss post-quantum cryptography options.
8. Stephen: Work on extracting the VH-Log spec from the did:webvh spec.
9. Stephen: Work on including the heartbeat mechanism in the next version of the spec.
10. DONE Stephen: Do a PR today to update the Java EECC status and test vectors in the test suite.

### Agenda and Notes<!-- omit in toc -->

1. Welcome and Adminstrivia
    1. Recording on?
    2. Please make sure you: [join DIF], [sign the WG Charter], and follow the [DIF Code of Conduct]. Questions? Please contact [operations@identity.foundation].
    3. [did:webvh Specification license] -- W3C Mode
    4. Introductions and requests for additional Agenda Topics

2. Announcements:

    - Progress on the TS implementation - new resolver interface, node vs. bun, pnpm, 0.5 support retained/separate code eliminated
	- Progress on the Test Suite -- negative tests, Docker-driven

3. Status updates on the implementations

    1. [TS] -- 3.0 updates nearly complete
    2. [Credo-TS] -- Update to new library deferred until 3.0.
    3. [Python] -- Need a new release
    4. [Rust] -- 
    5. [Server-Py] -- 
    6. [Watcher-Py] -- 
    7. [did:webvh AnonCreds Method] -- 
    8. [did:webvh ACA-Py Plugin] -- 
    9. [Test Suite] -- 
    10. [did:webvh Tutorial] -- 
    11. [Implementations] -- 

4. To Do's from Last Meeting:

    1. DONE Patrick: Review the PR generated from the Mythos work on the Rust Resolver and provide approval.
    2. SOME Stephen: Go through the diffs from the test suite to identify meaningful differences and determine if there are systemic ways to cover over acceptable diffs.
    3. Stephen: Work on integrating GitHub Actions into the various implementation repositories to automatically run the test suite on PR merges.
    4. DONE - YES Patrick: Investigate and confirm the details of the W3C Recognized Entity Credential, specifically whether it can be issued to a single entity.
    5. DONE Stephen: Look for and find the published AnonCreds crypto suite documents to address concerns raised by Robert.
    6. Stephen: Re-add the AI use case slide to the presentation document.

5. Test Suite Fails:

```bash
implementations/java-eecc/status.md:| negative-portable-scid-swap | invalidDid | ❌ FAIL | resolver accepted invalid log |
implementations/python/status.md:| negative-zero-witness-threshold | invalidParameters | ❌ FAIL | resolver accepted invalid log |
```

Ran test during call to confirm that the first item from the java-eecc implementation is resolved. An update PR to the test-suite has been submitted.  A PR to address the Python issue has also now been submitted.

6. Recent and Current didwebvh-ts Library Evolution

    1. Version 2.8.0 -- cleanup existing library - Jun. 26
    2. [Merged PRs](https://github.com/decentralized-identity/didwebvh-ts/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2026-06-26+sort%3Aupdated-desc) CLI owns persistence, examples, buffer and multibase handling, timestamp handling, relative/absolute service ids, spec compliant query parameters
    3. Migrate from bun to node and pnpm
    4. [PR](https://github.com/decentralized-identity/didwebvh-ts/pull/157) Refactor method.v1.0.ts

7. Next Version -- items:
    - Pre-rotation required.
    - PQC -- ML-DSA 44
        - Point to the currently being ratified for Data Integrity.
        - Cannot move back once changed to PQC.
    - Ensure non-normative items are clearly that.
    - Witnesses -- keys are hashes only.
        - Saves space when using PQC
        - When using did:key in a witness, do not need to have the full key in the fragment -- just use "vm" per the did:key spec.
    - versionNumber as a parameter -- add to spec
    - in-line witnesses
    - no domain DIDs
    - Heartbeat -- must publish a new version within a time period
    - Bare IP addresses with HTTPS

8. [PRs](https://github.com/decentralized-identity/didwebvh/pulls) to review

9. [Issues](https://github.com/decentralized-identity/didwebvh/issues) to review

10. Open Discussion -- what else do you want to discuss?
    1. Extracting the SCID spec. -- look at Sam Smith's SAID spec (KERI)

## Meeting - 02 Jul 2026

**MEETING CANCELLED** It's a holiday week (at least in North America) and so we are cancelling this week's meeting.  See you on July 16, 2026! Enjoy the World Cup!

## Prior Meetings

- January to June 2026 meetings can be found in the [Agenda 2026] file.
- 2025 meetings can be found in the [Agenda 2025] file.
- 2024 meetings can be found in the [Agenda 2024] file.

[Agenda 2026]: https://github.com/decentralized-identity/didwebvh/tree/main/agenda-2026.md
[Agenda 2025]: https://github.com/decentralized-identity/didwebvh/tree/main/agenda-2025.md
[Agenda 2024]: https://github.com/decentralized-identity/didwebvh/tree/main/agenda-2024.md
