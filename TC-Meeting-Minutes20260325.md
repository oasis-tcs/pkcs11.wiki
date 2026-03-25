# March 25, 2026 Meeting Minutes

##  Meeting commenced 1:01 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes 

## Attendance
* Attendance: 
  * Valerie Fenwick, Dieter Bong, Hamish Cameron, Aaron Curley, John Gray, Deepak Kumar Gupta, Darren Johnson, Richard Kettlewell, Joe Livingston, Michael Markowitz, Scott Marshall, Bob Relyea, Jonathan Schulze-Hewett, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (March 11, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * In Review
  * In Progress
  * To Do
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
  * ICMC next month - who's going?
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: John G. Seconded: Jonathan. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [March 11, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260325) be approved.
* Moved: Hamish. Seconded: John G. No abstentions, objections or comments. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
 * Public review open again, TC SMV passed. 


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)


### In Review

* Carry Over: SHAKE consistency
https://github.com/oasis-tcs/pkcs11/issues/47 (Bob)
  * 

* Add support for Composite Signatures in PKCS11v3.3 (John G)
https://github.com/oasis-tcs/pkcs11/issues/34
  * PR https://github.com/oasis-tcs/pkcs11/pull/68
  * Pre-merge checks failed. John will take a look. hopefully he can run the checks himself in advance.

* Add missing encapsulation template attributes #71 (Simo)
  * Darren's comments were addressed. Simo moved to merge, Darren seconded. No objections, abstentions or comments. Bob merged.

* Remove "without hashing" from description of hss xmss xmssmt
#90 (Dieter)
   *  Straight forward, no merges.  Dieter moves to merge, Simo seconded. No abstentions, objections or comments. Bob merged.




### In Progress

* Add Support for Composite KEM in PKCS11v3.3
https://github.com/oasis-tcs/pkcs11/issues/35 (John Gray)
  * could undo both signature & kem to put in separate branches. This is the first time submitted for review. There is a pull request
  * https://github.com/oasis-tcs/pkcs11/pull/91 - needed to be prioritized and add to our board.   Valerie to ask for access for Aaron and John so they can run

## To-Do

* Outdated key sizes for operation in FIPS mode
https://github.com/oasis-tcs/pkcs11/issues/80 (Dieter)
  * 186-4 may be come 186-5.  Could we instead point to FIPS-140-3? Or point to general standards and remove all of the specifics.  Dieter will make an update with generic language and open a pull-request. Please review.

* no updates on any of the other to-dos.

## (time permitting) Classification non-prioritized issues for 3.3


* Propose adding CI for header file modifications
https://github.com/oasis-tcs/pkcs11/issues/36 
  * Bob picking up, gave it low priority.
  

## New Business
  * ICMC next month
    * Simo, Bob, Valerie, John Gray, Joe L is a maybe.
    * Meeting will be April 22 4PM ET, Valerie & Bob will see if we can find a place to meet & host the meeting.


## Next Meeting
* John G.  moved to set next meeting for April 8, 2026. Seconded: Dieter No objections, abstentions, or comments. Meeting date set. 
  

## Call for Late Arrivals
  * none

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Jonathan . Seconded: Simo. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:42 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
