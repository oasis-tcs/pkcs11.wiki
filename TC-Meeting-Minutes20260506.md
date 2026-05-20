# May 06, 2026 Meeting Minutes

##  Meeting commenced 
* Roll call taken by Valerie F, quorum achieved.
* Valerie F took minutes 

## Attendance
* Attendance: 
  * Valerie Fenwick, Dieter Bong, Hamish Cameron, Tony Cox, John Gray, Deepak Kumar Gupta, Tim Hudson, Darren Johnson, Michael Markowitz, Scott Marshall, Bob Relyea, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (April 22, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * In Review
  * In Progress
  * To Do
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
  * 
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: John F. Seconded: Hamish.  No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [April 22, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260422) be approved.
* Moved: John G. Seconded: Michael. No abstentions, objections or comments. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
 * pending completion of last review.


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)


### In Review

* Add Support for Composite KEM in PKCS11v3.3
https://github.com/oasis-tcs/pkcs11/issues/35 (John)
  * Simo had a question about the access in 10.1 / combiner function. The shared secret would be the output. Simo is happy with that. 
  * Want to be sure we are following NIST guidelines, seems like we are.
  * John has cleaned up conflicts seen last week.
  * John G moved to merg. Simo seconded. No abstentions, objections or comments. Approved. Bob squashed & merged.

* Brief new business discussion (noted below) 

* Outdated key sizes for operation in fips mode #102 https://github.com/oasis-tcs/pkcs11/pull/102
  * Dieter removed outdated sections, that were pointing to a mix of 186-2 and -4. now consistent. Removed sections marked 186-4 with keysizes for DSA/RSA/DCSA.  There may be some additional clerical edits needed. Simo noted that the latest is -5.  Right now Dieter was making everything consistent with -4, it is a separate issue for -5
  * PR 103 needs to go first. 
  * Simo moved to merge, Dieter seconded. NNo abstentions, objections or comments. Approved. Bob squashed & merged.

* Fix "the active signing operation is terminated" in C_Verify[Signature]
#104 (dieter)
  * Non-material, editorial. Bob will merge.

* References to C_VerifySignatureInit for multipart verify for ML-DSA sand ML-SLH
https://github.com/oasis-tcs/pkcs11/issues/85
  * Dieter verified it is a duplicate of issue fixed in PR #63. Submitter confirmed. Closed.

* Profiles, historical mechanisms, and usage guide migrating to markdown (Simo)
  * Simo leveraged AI to bring these in, there may be mistakes. Can people please review?
  * Bob will review the profiles document. Valerie will review the usage guide. Simo also requested review from Tim, John G and Dieter.

* Carry Over: SHAKE consistency
https://github.com/oasis-tcs/pkcs11/issues/47 
  * Fixed by another PR - which one? Simo believes fixed by PR #38. Simo will close with that comment.

### In Progress

* No updates on in progress items.

## To-Do

* Editorial issues in section "Composite Signature"
https://github.com/oasis-tcs/pkcs11/issues/100 (John G)
  * Taking a pass at this, need to fix fork. should we have 2 tables? or a note in the table? John will update the note.

## (time permitting) Classification non-prioritized issues for 3.3
* Embed graph images as source files
https://github.com/oasis-tcs/pkcs11/issues/76 (Tim/Simo)
  * Tim set up one example of how to do this with Mermaid.  Should we do this for all of our images?  should we also still integrate .png? 
  * Tim has some ideas, he will work offline with Simo.

* Additional SLH-DSA Parameter Sets for Limited-Signature Use Cases
https://github.com/oasis-tcs/pkcs11/issues/105. 
  * assigned to Dieter.
  

## New Business
* New business handled while reviewing PR 102 and 103.
  * Motion from Dieter to make Simo co-editor.  Bob seconded. Simo accepts. No abstentions, objections or comments. Simo is now the co-editor.
  * Valerie moves that non-material editorial and infrastructure changes will not need to come to a meeting for review. Hamish seconded. No abstentions, objections or comments. Motion passed.


## Next Meeting
*  Bob moved to set next meeting for Jun 3, 2026, starting at 1PM PT. Seconded: Simo. No objections, abstentions, or comments. Meeting date set.
  
  

## Call for Late Arrivals
  * 

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish. Seconded: John G/Michael. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:50PM PT

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
