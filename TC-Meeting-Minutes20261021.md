# October 21, 2026 Meeting Minutes

## Meeting commenced 1:03 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Bob Relyea, Dieter Bong, Hamish Cameron, Tony Cox, Aaron Curley, John Gray, Darren Johnson, Richard Kettlewell, Joe Livingston, Jonathan Schulze-Hewett, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (October 7, 2026)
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
* Motion: That the minutes posted for [October 07, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20261007) be approved, with editorial corrections as noted.
* Moved: Simo. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3

* In Review  
  * Add kmac and mechanism parameter identifiers #156
    * Bob moves to to merge the pull request. Simo seconds. No objections, abstentions or comments. Bob squashed and merged.
  * Add new CKM_IKEv2_MULTI_KEY_PRF_DERIVE mechansim to implement RFC 9370.- #114
#114 
     * Bob moves to to merge the pull request. Simo has a comment.
        * Simo asks about line 127 - is that correct? Bob confirms it is not correct. Will withdraw the motion and fix.

     
* In Progress
 * Auto-Verify (Bob)
   * Not fully ready for review, but you can see what he has been working on.
 * Add support for FrodoKEM #153 (Dieter)
   * ISO has a spec, IETF is pushing forward. Not accepted by NIST, yet. GIve it a priority (Medium) and it is in progress.
 * Single-step functions in PKCS#11 (issue #84) (Dieter)
   * Pulled back to in Progress, not quite ready for review.
 * Public Comment - Tomas Gustavsson - ML-KEM (BoB)
   * Moved to in-progress, Bob is talking to Tomas

 

* To Do
 * Carry over: Cross Version Compatibility Approach #45 (Hamish)
   * Low priority - not a blocker for v3.3
 * Introduce a timestamp attribute  (issue #118) (Darren)
   * Darren thinks he pushed something? Change was marked as draft.  Simo marked as it in review. TC: Please take a look so we can review / merge next week.
 * Add fingerprint-style attribute for reliable symmetric key material equivalence testing (with reduced collision probability)?
https://github.com/oasis-tcs/pkcs11/issues/138 (Aaron)
   * Lots of great input, still narrowing things down.  Additional discussion in TC meeting. 


* (time pending/motivated TC member) Review non-prioritized issues
  * 

* Unclassified
  * 
     
### New Business
* Face to Face potential timing? (Valerie)
  * RSA Sec in SF, April 5-8, 2027 https://www.rsaconference.com/usa
  * ICMC is in Toronto following week, could we get a room for a day? 
    * Valerie will create a straw poll on preferences for dates.
* Composite Signatures have an RFC number (John G) - YAY!

### Next Meeting
* Motion: Set next meeting for November 4, 2026, starting at 1PM PT.
* Moved: Simo. Seconded: Dieter. Valerie will be OOO, any volunteers to take notes? John G should be able to. No objections, abstentions, or other comments. Meeting date set.

### Call for Late Arrivals
* Darren Johnson

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish moves. Seconded: John G. No objections, abstentions, or comments.
* Meeting Adjourned 2:00 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

