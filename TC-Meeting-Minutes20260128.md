# January 28, 2026 Meeting Minutes

##  Meeting commenced 1:01 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes.

## Attendance
* Attendance: 
  * Valerie Fenwick, Bob Relyea, Dieter Bong, Hamish Cameron, Aaron Curley, John Gray, Deepak Kumar Gupta, Tim Hudson, Darren Johnson, Richard Kettlewell, Michael Markowitz, Jonathan Schulze-Hewett

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (January 14, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved:  Hamish. Seconded:  John G. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [January 14, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260114) be approved.
* Moved: Jonathan. Seconded: Hamish. No comments, abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* Valerie: Pending moving spec for Special Majority Vote.  


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)

* Public Comment - Falko Strenzke - ML-DSA comment - Issue 28 (Dieter)
  * No Update

* CKM_ML_DSA_EXTERNAL_MU value needs to be defined - Issue 58 (Bob/Hamish)
  * Bob still needs to assign a value.  Anyone else have values that need to be assigned? You can propose one to Bob, he will run his script to be sure we are not reusing an allocation.  Bob shared his process, which is documented here: https://github.com/oasis-tcs/pkcs11/blob/master/working/identifier_db/README

* Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
  * About to do a pull off of a branch, will be sure to fork first. Modeled after other multi-part operations.

* Composite Signatures - Issue 34 (John Gray)
  * Working on doing his first PR, but received an error.  Will send his ID to Valerie & Bob, to make sure ADMIN sorts out his permissions. Also maybe it's a matter of how it was initiated? he'll take a look and try again
  * Did get some comments from Richard & Hamish. Added a references markdown.


* Public Comment - Falko Strenzke - ML-DSA comment Issue 28 / PR 63 (Dieter)
  * Dieter moves to merge. Jonathan seconds. No comments, abstentions or objections. Merge approved
  * Bob merged.

* Table 28, Mapping of X.509 key usage flags to Cryptoki... should include CKA_ENCAPSULATE
 Issue 22 / PR 66 (Dieter)
  * Dieter has extended the attribute assignment, incorporated comments from our last meeting.
  * Dieter moves. John Gray seconded.  No comments, abstentions or objections. 
  * Bob merged.

* PR 57 (Simo) 
  * Deferred, not here. 

* Issue #9 (Valerie)
  * This seems to be a dead end, due to IPR terms and how the TC was formed.  Publishing under a different license would require reestablishing the TC under a different IPR mode. 
  
* Fix typo in the SHA mechanism name in trust_objects.md Issue #61 / PR #62 (Dieter)
  * Dieter fixed some more missing comments. Editorial, Bob Merged.


## (time permitting) Classification non-prioritized issues for 3.3
* Reviewed some non-priority issues and gave them priorities
* Carry Over: SHAKE consistency [#47](https://github.com/oasis-tcs/pkcs11/issues/47)
  * Lacking definitions for SHAKE.  This may overlap with Simo's work, assigned to him to check for overlap with his current work.
* Public Comment - Tomas Gustavsson - ML-KEM key type has no recommendations
[#43](https://github.com/oasis-tcs/pkcs11/issues/43)
  * needs discussion. let's add to next review.
* The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type
[#33](https://github.com/oasis-tcs/pkcs11/issues/33) 
  * Assigned to Dieter, he is looking for feedback. Add as an agenda item.
* Carry over: Cross Version Compatibility Approach
[#45](https://github.com/oasis-tcs/pkcs11/issues/45) (Tim & Hamish)
  * Related to profiles document and issues Hamish was seeing.  They will take a look over the coming weeks.
  

## New Business
* None

## Next Meeting
* Dieter moved to set next meeting for Feb 11. Seconded: John G. No objections, abstentions, or comments. Meeting date set.

## Call for Late Arrivals
* none.

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish. Seconded: Dieter. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:53 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
