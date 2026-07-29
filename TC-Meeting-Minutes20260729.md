# July 29, 2026 Meeting Minutes

## Meeting commenced 1:05 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, 
* Note: John Gray on LOA

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (July 15, 2026)
* PKCS#11 v3.2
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
* Moved: Michael, Seconded: Hamish. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [July 15, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260715) be approved.
* Moved: Dieter. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3
* In Review  
  * https://github.com/oasis-tcs/pkcs11/pull/115 (Dieter)
    * Are there corresponding header file changes? yes, but the tools are not available to run, yet. Bob is working on that.
    * should we say "name is deprecated...." not creating a new attribute, Dieter copied the note from other places where we did copy/paste. 
    * Moved: Simo. Seconded: Dieter. No abstentions, objections or comments. Bob squashed and merged.

     
* In Progress
  * Need Mechanism to handle IKE PQ key derives Issue #113
    * Bob is requesting reviews. hope to merge by our next meeting.


* To Do
  * Issue #112 assigned to Dieter (moved from no-status)
    * Changed priority to High as we should hold 3.3 for this. Still waiting for NIST.
  * Issue #117 
    * Dieter filed based on a comment that came in, believes is already fixed.
  * Embed graph images as source files
https://github.com/oasis-tcs/pkcs11/issues/76.
    * Deepak is going to take a stab at this.  Now we can assign him.
 

* (time pending/motivated TC member) Review non-prioritized issues
  * Deprecate C_GetFunctionList ? #107
    * Changed to. ....


* Unclassified
  * Closed #98 (OASIS responded)
  * Better define 'big integer' #116
    * Can we represent 0 as 0 ? yes. what about sw that imports non-minimized ? what if 00 as first byte.

* What do we need to complete before we declare 3.3 complete?
  * Big drivers:
    * external mu (done)
    * composite mechanisms (done)
    * SHAKE fixes (done)
    * Composite Signatures
      * Still waiting on IETF to tie off
    * SLH-DH - waiting on NIST
    * Step-wise functions (to-do)
  * Next meeting - let's nominate things that are high priority, what we will hold the spec for.  Valerie to send an email. 
    * Other changes welcome, still, but we will not hold the spec for anything that is not high priority.
     
### New Business


### Next Meeting
* Motion: Set next meeting for  2026, starting at 1PM PT.
* Moved:. Seconded:. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
*. 

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved:. Seconded:. No objections, abstentions, or comments.
* Meeting Adjourned 1:25 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

