# October 7, 2026 Meeting Minutes

## Meeting commenced 1:05 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Hamish Cameron, Tony Cox, Aaron Curley, John Gray, Deepak Kumar Gupta, Richard Kettlewell, 
Joe Livingston, Bob Relyea, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (September 23, 2026)
* PKCS#11 v3.3
  * In Review
  * In Progress
  * To Do
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business, if any
* Next Meeting
* Call for late arrivals
* Adjourn

## Meeting Notes:

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: John G, Seconded: Hamish. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [September 09 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260910) be approved, with editorial corrections as noted.
* Moved: Richard. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3

* In Review  
  * TLS defines for TLS < 1.2 need a home.
https://github.com/oasis-tcs/pkcs11/issues/132 (Bob)
    * TLS mechs updated to match reality (either what we have never supported or what is in the spec)
    * Bob moves to merge PR #139 after updating CKM_TLS_MAC (instead of ... KDF) on line 9. Simo seconded. No abstentions, objections or comments. Bob will merge after the meeting.
  * Composites- #143 https://github.com/oasis-tcs/pkcs11/pull/143
    * Bob has assigned identifies for composite.
    * Bob moves to merge PR #143.  John G seconded. No abstentions, objections or comments. Bob squashed & merged.
  * Add missing return value definitions- #145 (Simo)
    * Simo went back through old documents.
    * Simo moved to merge PR 145 to fix issue 131. John G. seconded. No abstentions, objections or comments. Bob squashed and merged.
  * Cover-all documentation for ..._PTR type aliases (#136)- #144 (Richard)
    * Richard has proposed some catch-all text
    * Richard moved to merge. Valerie  seconded. No abstentions, objections or comments.  Bob squashed & merged.
  * Add new CKM_IKEv2_MULTI_KEY_PRF_DERIVE mechansim to implement RFC 9370.- #114
    * Simo requested more time to review.  Deferred to next meeting.
  * CK_LONG is unused, should we deprecate it?
https://github.com/oasis-tcs/pkcs11/issues/146 (Simo)
    * Not used anywhere but a casting in some C code.  TC agreed that we can remove it completely from the spec and mark it deprecated in header file (in case someone used it somewhere)
    * Simo motioned to merge his change. John G seconded. No abstentions, objections or comments. Bob will merge after the build completes.


     
* In Progress
 * Historical mechanisms update (Valerie)
   * Bob to run his scanner on historical mechs and let Valerie know if it finds anything worth fixing while in the file
 

* To Do
 * Public Comment - Tomas Gustavsson - ML-KEM key type has no recommendations
https://github.com/oasis-tcs/pkcs11/issues/43 (Bob)
   * Bob needs more information. Valerie to connect Bob with Tomas.
 * Add fingerprint-style attribute for reliable symmetric key material equivalence testing (with reduced collision probability)?
https://github.com/oasis-tcs/pkcs11/issues/138 (Aaron)
    * Aaron would appreciate more input. Lots of bad options have been ruled out.


* (time pending/motivated TC member) Review non-prioritized issues
  * 

* Unclassified
  * 
     
### New Business
 * Valerie gave a brief overview the TAC and the new tooling that is being explored.

### Next Meeting
* Motion: Set next meeting for October 21, 2026, starting at 1PM PT.
* Moved: John G. Seconded: Hamish. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* Aaron

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Simo. Seconded: Hamish  No objections, abstentions, or comments.
* Meeting Adjourned 1:47 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

