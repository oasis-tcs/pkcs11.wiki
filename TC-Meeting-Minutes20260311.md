# March 11, 2026 Meeting Minutes

##  Meeting commenced 1:05 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes though 

## Attendance
* Attendance: 
  * Valerie Fenwick,

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (February 25, 2026)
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
* Moved: Jonathan. Seconded: Hamish. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [February 25, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260225) be approved.
* Moved: Simo. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* Valerie: A ballot was open just to committee. this was not what Valerie expected, was expecting special majority vote for full OASIS membership.  7/11 have voted. valerie believes this is an invalid ballot, Valerie will follow-up with OASIS admin. This ballot was also open before Valerie confirmed roster updates for who could and could not vote (last week). 


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)


### In Review
* Add parameter set attributes to mechanism spec
#74 https://github.com/oasis-tcs/pkcs11/pull/74 (Simo)
  * Decided not to put parameter sets for EC. what should we put in there for EC? that would be a follow-up.  RSA also won't apply. 
    * Simo moves to merge this change. Aaron seconds. No abstentions, objections or comments. Bob merged.

* Add object classification and update refs
#72 https://github.com/oasis-tcs/pkcs11/pull/72 (Simo)
  * We reviewed in the meeting. 
  * Simo moves to merge. Hamish seconds. No abstentions, objections or comments. Bob merged.

* Carry Over: SHAKE consistency
https://github.com/oasis-tcs/pkcs11/issues/47 (Simo)
  * Simo was unclear why this was assigned to him.  The open action item is for someone to verify if we have fixed this already or not.  Comment came from public comment for v3.2 standard.  We may have addressed it, in which case we should connect to the PR that covered this (or duplicate issue).  If we have not addressed it, we should look at this and see if we should address it.  Bob is going to pick it up.

* Add support for Composite Signatures in PKCS11v3.3
https://github.com/oasis-tcs/pkcs11/issues/34 (PR 68) (John Gray)
   * John fixed the upper case concerns, and another issue was raised for a pre-hash. John thinks we may need it? Composites are pre-hash algorithms. Question from Bob - were they removed on purpose? John noted that there may be a need to allow a pre-hash to be passed in, it would be more efficient.  That could be a follow-on, may be a different mechanism.  Bob noted we did a separate mechanism for DSA, John noted he could follow that. Either we add a new parameter, or another mechanism.
   * If IETF defines the entire set, then how does passing in the hash help? instead of passing entire data, you could pass in just the hash.  If you put the hash name in the mechanism, it implies one thing in the rest of the standard. We want to be sure we don't create additional confusion.
   * Longer discussion on parameter vs mechanism, and values from IETF.
   * Bob proposing we accept this work as it is, and follow up with another proposal for the already hashed data.   The hashed versions of MLDSA are explicitly in the spec.
   * there is at least one remaining comment that needs to be addressed before we can merge.  We will need prose that this is only guaranteed to apply to MLDSA.

* The CKA_OBJECT_VALIDATION_FLAGS is CK_FLAGS type, but a footnote 12, which talks about CK_FALSE` type





### In Progress

## To-Do
* Deprecate old "historical" mechanisms.
https://github.com/oasis-tcs/pkcs11/issues/79 (TBD)
  * where did this come from? Prior meeting "new business" - should we remove from header files? This is just a new business topic, what might deprecation look like? Bob can lock down old identifiers
  * Valerie will take a first stab at a high level proposal and options.

* Add missing encapsulation template attributes
#71 (Simo)
  * Darren provided feedback, moved to "in review" for next meeting.

* The C_AsyncJoin return parameters ulData
https://github.com/oasis-tcs/pkcs11/issues/50 (Jonathan)
  * Jonathan has an idea/ just needs to sort out pull requests.

* Carry over: Cross Version Compatibility Approach
https://github.com/oasis-tcs/pkcs11/issues/45 (Hamish)
  * No update.

## (time permitting) Classification non-prioritized issues for 3.3
* CKA_UNIQUE_ID should be noted in the objects section
https://github.com/oasis-tcs/pkcs11/issues/70 (Simo)
  * Fixed as part of earlier pull request. Simo will be sure to link them.

* Single-step functions in PKCS#11
https://github.com/oasis-tcs/pkcs11/issues/84 (Dieter)
   * Giving a priority so we can discuss at a future meeting with Dieter. 

* Public Comment - Tomas Gustavsson - ML-KEM key type has no recommendations
https://github.com/oasis-tcs/pkcs11/issues/43
   * Bob will explore

* Discovering size of ciphertext buffer for C_Encapsulate
https://github.com/oasis-tcs/pkcs11/issues/15
  * Bob thinks this is good to solve, assigning to Simo. 
  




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
