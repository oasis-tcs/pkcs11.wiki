# December 3, 2025 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Bob R, quorum achieved.
* Valerie F. took minutes.

## Attendance
* Attendance: 
  * Dieter Bong, Hamish Cameron, Valerie Fenwick, John Gray, Deepak Kumar Gupta, Richard Kettlewell, Michael Markowitz, Scott Marshall, Bob Relyea, Jonathan Schulze-Hewett, Simo Sorce.

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (November 19, 2025)
* PKCS#11 v3.2 - Statements of Use
* PKCS#11 v3.3
* (time pending/motivated TC member) Review non-prioritized issues
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Dieter. Seconded: Jonathan. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [November 19, 2025](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20251119) be approved.
* Moved: Hamish. Seconded: John.  Comments: Hamish clarified minutes are accurate regarding Issue 19, Valerie was late and unsure. No abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* Statements of Use: Motion to approve
  * Simo moves the TC approve and accept the Statements of Use for PKCS #11 Version 3.2 CSD01 and PKCS #11 Profiles Version 3.2 CSD01 approved on 14 November 2025, received and posted to the OASIS Project mailing list on behalf of 
    * ISC https://groups.oasis-open.org/discussion/draft-minutes-a-question-motions#bm0c92c4fe-c69c-4e45-96b5-83dffa9b9dbe
    * KeyFactor https://groups.oasis-open.org/discussion/statement-of-use-from-keyfactor
    * Entrust https://groups.oasis-open.org/discussion/entrust-statement-of-use-for-32-uploaded-1
    * Utimaco https://groups.oasis-open.org/discussion/utimaco-statement-of-use-for-pkcs11-v32
  * Michael seconds. No comments, objections, or abstentions. Approved all four statements of use.


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)

* Update on subcommittee action
  * Please see Valerie's email: https://groups.oasis-open.org/discussion/notes-on-disposition-for-unclassified-issues
  * Bob briefed TC on items closed. No concerns raised.  If any future concerns come up, let us know.

* PKCS#11 mechanism with hash value 𝜇 for calculating an ML-DSA signature - Issue 19 (Hamish)
  * First half was completed November 5.  Some more discussion last time and today (PR 59).  We agreed not to do pre-hash values. really focusing on the gen params (CK_Mu_GEN_PARAMS).  If you know the size, it can be a byte array. TR and ctx should be CK_BYTE_PTR.  Hamish will make the updates from today and hopefully we can merge in January.
  * Do we need C_DigestFinal? C_DigestUpdate won't give you output. (note typo: C_Digestupdate should be C_DigestUpdate, unless the line is removed)

* Public Comment - Falko Strenzke - ML-DSA comment - Issue 28 (Dieter)
  * No Update

* CKM_ML_DSA_EXTERNAL_MU value needs to be defined - Issue 58 (Hamish)
  * Pending Bob.


* HASH restructuring - Issue 31 (Dieter)
  * Merged

* Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
  * No update.

* Composite Signatures - Issue 34 (John Gray)
  * Work on composite KEM pending on Composite Signatures.  John has gotten started on Composite Signatures.
  * John walked us through the proposed mechanisms, slotting into existing signature documentation. 
  * Bob wonders do we need all the separate mechanisms, and drive it from the parameter set? John noted that might work, worth considering.
    * Maybe a byte array, there are up to 18 combinations.  Would we need 18 key types? 
    * Or generate your key, set your params.  John will update the proposal, to reduce the new number of mechanisms.
    * Blobs usually point to PKCS#8,  Thinking about wrap/unwrap may help us design this correctly.  Bob likes the idea of parameter sets.
  * John shared in IETF 6 years ago, things were too generic (according to committee). Object IDs (18 official object ID registrations now) were the path IETF went with.   Could be more generic in P11, but having some correlation with IETF Object IDs may make it easier to adopt.  We will have parameter sets going forward, should consider this. 
    * IETF has a key size table, but PK11 only has the concept of MIN and MAX. Would not be able to tell the difference if you supported the smallest key size, but not second smallest. 
  * TC is appreciative of this topic coming early.

* KMAC Consideration - Issue 37 (Simo) 
  * There is a PR (#38). Simo made changes suggested in prior meeting.  Simo has some more work todo to review in January.

* Restructuring of hash and HMAC mechanisms - Issue 39 (Dieter)
  * Simo updated some formatting, and updated the PR.  TC agrees with merging the pull request, it is editorial. Merged.

## (time permitting) Classification non-prioritized issues for 3.3
* Items tracked on the 3.3 board that do not, yet, have priority or assignee - any we want to start working on?
 * Moved to low priority: Issue 9 (Valerie), Issue 50 (Bob)
 * TC members, please take a look - everyone pick one up by our next meeting. Dieter is going to take Issue 41.   
 * Issue 38 should go to Simo, have a priority added.  Same for Issue 56 and 57 (PR for 56). There was one comment from Dieter on CKA_DESTROYABLE.  Simo is not changing values from 3.2. It may  be wrong, maybe it should be true - that would be a change in guidance.  Mostly editorial, but also added an explanation. Simo will make small changes. 


## New Business
* None

## Next Meeting
* Hamish moved to set next meeting for **January 14, 2026**. Seconded: John. No objections, abstentions, or comments. Meeting date set.

## Call for Late Arrivals
* none


## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Simo. Seconded: John. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:56PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
