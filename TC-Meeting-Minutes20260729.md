# July 29, 2026 Meeting Minutes

## Meeting commenced 1:05 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Dieter Bong, Hamish Cameron, Aaron Curley, Deepak Kumar Gupta, Darren Johnson, Richard Kettlewell, Joe Livingston, Michael Markowitz, Scott Marshall, Bob Relyea, Jonathan Schulze-Hewett, Simo Sorce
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
  * Deprecate C_GetFunctionList, Issue #107
    * Changed to todo


* Unclassified
  * Closed #98 (OASIS responded)
  * Better define 'big integer' #116
    * Can we represent 0 as 0 ? yes. what about sw that imports non-minimized ? what if 00 as first byte.
    * But empty is not 0.  Maybe we specify? Seems like we may need more clarity.  Moving to 3.3 board, and Richard will pick up
  * Introduction of timestamp attribute for object creation #118 (Darren)
    * Timestamp could add clarity. Only tokens with clocks could add it. What would the format look like? There could be a lot of ways to look at this. what will the timestamp say - when it was created? when it appeared on the token? Many things to consider
      * Bob recommends adding thoughts, concerns, etc to the issue to help us focus our discussion for next meeting.  Darren has enough feedback he can get started on this.
 
     
### New Business
 * Darren and Dieter requested a LOA through Sept 01.
   * Valerie moves. Hamish seconds. No abstentions, objections or comments. Motion passes.


### Next Meeting
* Motion: Set next meeting for August 26, 2026, starting at 1PM PT.
* Moved: Valerie. Seconded: Simo. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* None

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish. Seconded: Darren. No objections, abstentions, or comments.
* Meeting Adjourned 1:52 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

