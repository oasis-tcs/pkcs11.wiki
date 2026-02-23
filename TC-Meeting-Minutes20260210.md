# February 11, 2026 Meeting Minutes

##  Meeting commenced 1:01 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes.

## Attendance
* Attendance: 
  * Valerie Fenwick, Bob Relyea, Tim Hudson, Simo Sorce, Jonathan Schulze-Hewett, Hamish Cameron, Scott Marshall, John Gray, Dieter Bong, Joel Livingston, Darren Johnson, Aaron Curely

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (January 28, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Jonathan. Seconded: Hamish. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [January 28, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260128) be approved.
* Moved: Dieter. Seconded: Simo. No comments, abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* Valerie: Pending moving spec for Special Majority Vote, was delayed due to OASIS JIRA being offline.


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)

### Done
* Issue #9 - Headerfiles under different IPR request (Valerie)
  * Valerie has closed, per last meeting.

### In Review
* Update spec for CKM_PUB_KEY_FROM_PRIV_KEY PR 57 / Issue 56 https://github.com/oasis-tcs/pkcs11/issues/56 (Simo) 
  * No changes since December, incorporated feedback at that time. REady for review. 
  * Simo moved to merge. Dieter seconded. No objections, abstentions or comments. Merge approved.
  * Bob merged.


### In Progress 
* CKM_ML_DSA_EXTERNAL_MU value needs to be defined - Issue 58 (Hamish)
  * Got an error using Bob's tooling to get an identifier, some whitespace issues resolved.  Error on recognizing the type.  Bob offered to help review the errors /setup to help improve the instructions.

* Adjust the CKR_USER_PIN_NOT_INITIALIZED description to match reality https://github.com/oasis-tcs/pkcs11/pull/65/changes (raised by TC member Jakub Jelen).
  * This is correct, though Simo thinks there may be more cases. Still better than what we have now.
  * Simo moved to merge this change. John Gray seconded. No objections, abstentions. Comment: Bob: in future, would be good to also have an issue, so it will appear on our board. Merge approved.
  * Bob merged the change.

* Composite Signatures - Issue 34 (John Gray)
  * Pull request 68 submitted. https://github.com/oasis-tcs/pkcs11/pull/68
  * We typically do not refer to IETF drafts, we typically refer to RFCs or other official standards.  Simo recommends filing an issue to track updating to official RFC.   Tim noted the process of final call in IETF to RFC is not a set length, could be awhile.
  * Mechanisms should use all upper case, to match PKCS#11 tradition.  Simo adding comments.
  * TC: take a look over next 2 weeks to hopefully merge next meeting.
  * Why are there still PKCS 1.5 signatures? they were requested by IETF members.  Sparked discussion on consideration of doing true deprecation (captured in New Business)

* Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
  * Made updates to multi-part, following patters of others in document. 
  * PR wasn't associated right, https://github.com/oasis-tcs/pkcs11/pull/69/files 
  * John G moved to merge the change.  Hamish seconded. No objections, motions. Comment: Issue #44 was closed as a duplicate of Issue 32 per last meeting. Motion to merge approved
  * Bob merged.

* Addressing the need to query the list of parameter set supported by a mechanism
https://github.com/oasis-tcs/pkcs11/issues/67 (Simo)
  * no time to progress, but will be working on hopefully soon. Thinking about best approach.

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
