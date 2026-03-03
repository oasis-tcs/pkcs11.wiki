# February 25, 2026 Meeting Minutes

##  Meeting commenced 1:01 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes though 1:53PM, Simo completed the minutes.

## Attendance
* Attendance: 
  * Valerie Fenwick, Richard Kettlewell, Michael Markowitz, Scott Marshall, Bob Relyea, Jonathan Schulz-Hewett, Simo Sorce, Dieter Bong, Hamish Cameron, Aaron Curley, John Gray, Darren Johnson

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (February 11, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * In Review
  * In Progress
  * To Do
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Hamish. Seconded: Simo. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [February 11, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260211) be approved.
* Moved: Dieter. Seconded: John Gray. URL needs to be updated. No abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* Valerie: Submitted JIRA to start the special majority vote.


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)


### In Review
* CKM_ML_DSA_EXTERNAL_MU value needs to be defined
https://github.com/oasis-tcs/pkcs11/issues/58 ( Hamish/ Bob)
  * this is basically allocating the identifiers.   Any questions or concerns? Question from Simo - does this update the headers? this will assign the identifiers, can be wrapped after Bob ties off 3.2 header files.
   * Hamish moves. Simo seconded.  Valerie asked for clarification on the 3.2 branch of header files. They have already been branched. No other comments, objections or abstentions. Merge approved.
   * Bob merged.

* Add support for Composite Signatures in PKCS11v3.3
https://github.com/oasis-tcs/pkcs11/issues/34 (PR 68) (John Gray)
   * John fixed the upper case concerns, and another issue was raised for a pre-hash. John thinks we may need it? Composites are pre-hash algorithms. Question from Bob - were they removed on purpose? John noted that there may be a need to allow a pre-hash to be passed in, it would be more efficient.  That could be a follow-on, may be a different mechanism.  Bob noted we did a separate mechanism for DSA, John noted he could follow that. Either we add a new parameter, or another mechanism.
   * If IETF defines the entire set, then how does passing in the hash help? instead of passing entire data, you could pass in just the hash.  If you put the hash name in the mechanism, it implies one thing in the rest of the standard. We want to be sure we don't create additional confusion.
   * Longer discussion on parameter vs mechanism, and values from IETF.
   * Bob proposing we accept this work as it is, and follow up with another proposal for the already hashed data.   The hashed versions of MLDSA are explicitly in the spec.
   * there is at least one remaining comment that needs to be addressed before we can merge.  We will need prose that this is only guaranteed to apply to MLDSA.

* The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type
https://github.com/oasis-tcs/pkcs11/issues/33 (PR 78)
  * Dieter moves to merge
  * Simo seconds

* Missing description of CKA_ENCAPSULATE_TEMPLATE / CKA_DECAPSULATE_TEMPLATE
https://github.com/oasis-tcs/pkcs11/issues/13 (Simo) (PR 71)
  * When you want to read from the template, you need to know how much memory you need to store these values. Maybe we could return a correctly sized buffer, then when return the space.  This may simplify things like memory alignment. Could help prevent a race condition. If buffer is too small, we have an error for that.
  * Simo moved back to in progress and will address the comments.

* Definition of CKA_ENCAPSULATE_TEMPLATE and CKA_DECAPSULATE_TEMPLATE missing CKF_ARRAY_ATTRIBUTE ?
https://github.com/oasis-tcs/pkcs11/issues/64 (Simo)
  * Dieter moved to merge this change in. Simo seconded. No objections, abstenions or comments. Bob is going to merge.
  * request from Simo to only put PRs in "in review"
  * merged

* Add CKR_SIGNATURE_LEN_RANGE for C_VerifySignatureInit
https://github.com/oasis-tcs/pkcs11/pull/73 (Simo) (issue #14)
  * Simo moves to merge
  * Dieter seconds
  * merged



### In Progress

- no time to go over the remaining in progress, deferred

* Add Support for Composite KEM in PKCS11v3.3
https://github.com/oasis-tcs/pkcs11/issues/35 (John Gray)

* Addressing the need to query the list of parameter set supported by a mechanism
https://github.com/oasis-tcs/pkcs11/issues/67 (Simo)
  * 

* Add parameter set attributes to mechanism spec
#74 https://github.com/oasis-tcs/pkcs11/pull/74 (Simo)

  * Clarification about Storage Objects category
https://github.com/oasis-tcs/pkcs11/issues/53 (Simo)


* Carry Over: SHAKE consistency [#47](https://github.com/oasis-tcs/pkcs11/issues/47) (maybe Simo? )
  * 

* Public Comment - Tomas Gustavsson - ML-KEM key type has no recommendations
[#43](https://github.com/oasis-tcs/pkcs11/issues/43) (Needs discussion)
  * 


* The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type
[#33](https://github.com/oasis-tcs/pkcs11/issues/33) (Dieter)
  * 

* C_VerifySignatureInit() should be allowed to return CKR_SIGNATURE_LEN_RANGE
https://github.com/oasis-tcs/pkcs11/issues/14 (SImo)

* Carry over: Cross Version Compatibility Approach
[#45](https://github.com/oasis-tcs/pkcs11/issues/45) (Tim & Hamish)
  * 

The C_AsyncJoin return parameters ulData #50 (Bob - reassign to Jonathan)
  * 

Carry Over: Add C_SetPINUser as well #46 (Tim)
  * 

The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type
https://github.com/oasis-tcs/pkcs11/issues/33 (Dieter)
   * 

## (time permitting) Classification non-prioritized issues for 3.3
* Reviewed some non-priority issues and gave them priorities




## New Business


## Next Meeting
* moved to set next meeting for March 11th, 2026. Seconded:  No objections, abstentions, or comments. Meeting date set.
    * Jonathan moves
    * Michael seconds

## Call for Late Arrivals
  * Jonathan

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish. Seconded: Simo. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 2:03 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
