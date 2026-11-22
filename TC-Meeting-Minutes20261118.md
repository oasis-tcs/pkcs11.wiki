# November 18, 2026 Meeting Minutes

## Meeting commenced 1:03 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Dieter Bong, Hamish Cameron, Tony Cox, John Gray, Deepak Kumar Gupta, Tim Hudson, Darren Johnson, Richard Kettlewell, Joe Livingston, Bob Relyea, Jonathan Schultze-Hewett, SImo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (November 4, 2026)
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
* Moved: Darren, Seconded: John G. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [November 04, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20261104) be approved.
* Moved: Dieter. Seconded: Hamish. Valerie thanked John G for taking minutes. No abstentions, objections or other comments. Minutes approved.

### PKCS#11 v3.3

* In Review  
  * PR #162
     * Dieter moved to merge. Joe L seconded. No abstentions, objections or comments. Approved. Bob merged.
  * PR #161 Update the README for identifier db
     * Is there an associated issue? no. 
     * Bob moved to merge. Dieter seconded. No abstentions, objections or comments. Approved. Bob merged.
  * Add support for FrodoKEM- #163, fixes issue #153
     * Dieter pushed after last meeting. talked us through the changes. 
     * Joe L. would like to look at this more closely. Will review later.
  * Add timestamp to process_proposal #166 (Bob)
     * This is relevant for the program we run for allocating identifiers. if both PRs were done against the same branch, there is a risk of two getting the same identifiers.  This change will hopefully prevent that.  This is a tooling change, to prevent problems in the past.
     * Have to add this file to git, otherwise it won't work.  Simo noted the timestamp file is not there, in this PR. Bob said it will be created with first PR that uses this.  Simo would like to see it there from the start.  Bob made the recommended change.
     * Bob moved to merge. Simo seconded. No abstentions, objections or comments. Approved. Bob merged.
  * Allocate FrodoKEM mechanism numbers- #170 (Bob)
     * Bob, Dieter and Simo worked through the changes.
     * Dieter moved. Simo seconded. Question: Will Dieter's change now conflict? yes, Dieter will have to do some updates. No abstentions, objections or other comments.


* In Progress
 * Auto-verify (issue #147) (Bob)
   * Continue making progress.
 * SLH-DSA (issue #105) (Dieter)
   * Still pending NIST.


* To Do
  * Valerie's issues are still in to-do.
  * no other updates on to-do


* (time pending/motivated TC member) Review non-prioritized issues
  * PKCS#11 v3.2 C_EncapsulateKey / C_DecapsulateKey: key-owner templates, CKM_ML_KEM key length, rule precedence, defaults, return values
https://github.com/oasis-tcs/pkcs11/issues/168
     * Raised by comments - discussion ensued, that there is a variety of opinions on if we need to fix this or not. The only way to fix is to create a new value / deprecate the old one. And the old one will live on for a long time.

* Unclassified
  * Embed graph images as source files https://github.com/oasis-tcs/pkcs11/issues/76 (Deepak)
     * Made great progress, not ready for review, yet.  Moved to in progress.
  * The spec does not specify ulMinKeySize and ulMaxKeySize for some mechanisms https://github.com/oasis-tcs/pkcs11/issues/164 (Simo)
     * found while cleaning up some of his own implementation.
     
### New Business
* Ballot open for potential Face-to-Face
  * Please vote - helps guide Bob & Valerie plan a F2F. Every member, regardless of "voter" status, is eligible to vote on the straw poll.
* TAC update
  * Valerie gave a brief overview of current work OASIS is doing to improve our member portal, and hopes to bring a demo to the TC in the new year.

### Next Meeting
* Motion: Set next meeting for January 13, 2027, starting at 1PM PT.
* Moved: John G. Seconded: Hamish. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* None

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Darren moves. Seconded Dieter: No objections, abstentions, or comments.
* Meeting Adjourned 2:00 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

