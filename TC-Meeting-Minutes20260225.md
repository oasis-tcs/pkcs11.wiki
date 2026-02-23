# February 25, 2026 Meeting Minutes

##  Meeting commenced 1:01 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes.

## Attendance
* Attendance: 
  * Valerie Fenwick, 

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (February 11, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved:. Seconded:. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [February 11, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260211) be approved.
* Moved:. Seconded:. No comments, abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
*


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)


### In Review


### In Progress 
* CKM_ML_DSA_EXTERNAL_MU value needs to be defined - Issue 58 (Hamish)
  * 



* Composite Signatures - Issue 34 (John Gray)
  * Pull request 68 submitted. https://github.com/oasis-tcs/pkcs11/pull/68
  * 


* Addressing the need to query the list of parameter set supported by a mechanism
https://github.com/oasis-tcs/pkcs11/issues/67 (Simo)
  * 

* Missing description of CKA_ENCAPSULATE_TEMPLATE / CKA_DECAPSULATE_TEMPLATE
https://github.com/oasis-tcs/pkcs11/issues/13 (Simo)
  * no progress.

* Carry Over: SHAKE consistency [#47](https://github.com/oasis-tcs/pkcs11/issues/47) (maybe Simo? )
  * No updates

* Public Comment - Tomas Gustavsson - ML-KEM key type has no recommendations
[#43](https://github.com/oasis-tcs/pkcs11/issues/43) (Needs discussion)
  * No updates


* The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type
[#33](https://github.com/oasis-tcs/pkcs11/issues/33) (Dieter)
  * No updates

* Carry over: Cross Version Compatibility Approach
[#45](https://github.com/oasis-tcs/pkcs11/issues/45) (Tim & Hamish)
  * No updates

The C_AsyncJoin return parameters ulData #50 (Bob - reassign to Jonathan)
  * Assign to blackbird1999, and Jonathan will take a look.

Carry Over: Add C_SetPINUser as well #46 (Tim)
  * Delayed by old links

The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type
https://github.com/oasis-tcs/pkcs11/issues/33 (Dieter)
   * No updates. 

## (time permitting) Classification non-prioritized issues for 3.3
* Reviewed some non-priority issues and gave them priorities
  * Clarification about Storage Objects category
https://github.com/oasis-tcs/pkcs11/issues/53 (Simo)
     * There are some objects that are not clear that they are not storage objects.  It is important, because storage objects need some properties.
     * What would the meaning be? Objects are semi-inheritable. All storage objects have a label, like modifiable or copyable. 
     * First need to make clear.  CKA_UNIQUE_ID should be added to top level.    Suggestion to split the issue.  Tim added the current image to the issue.  We probably need an issue to update the image.



## New Business
* Deprecation process - should we consider it? 
  * we have had "historical mechanisms" document that has been carried forward to new specification, but still lingering in header files. 
  * let's add this as an agenda item for next time. Valerie will file an issue to track / discuss.

## Next Meeting
* Simo moved to set next meeting for Feb 25, 2026. Seconded: John G. No objections, abstentions, or comments. Meeting date set.

## Call for Late Arrivals
* Aaron Curley.

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish. Seconded: Simo. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 2:02 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
