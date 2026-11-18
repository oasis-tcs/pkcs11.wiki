# November 18, 2026 Meeting Minutes

## Meeting commenced 1:03 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick,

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
 * 

 

* To Do
 * 


* (time pending/motivated TC member) Review non-prioritized issues
  * 

* Unclassified
  * 
     
### New Business
* Ballot open for potential Face-to-Face
* TAC update

### Next Meeting
* Motion: Set next meeting for , 2026, starting at 1PM PT.
* Moved:. Seconded:. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* 

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: moves. Seconded: No objections, abstentions, or comments.
* Meeting Adjourned 2:00 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

