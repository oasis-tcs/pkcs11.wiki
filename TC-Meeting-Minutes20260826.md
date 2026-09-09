# August 26, 2026 Meeting Minutes

## Meeting commenced 1:01 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Jonathan Schulze-Hewett, Scott Marshall, Bob Relyea, Hamish Cameron, Aaron Curley, Tim Hudson, Richard Kettlewell, Joe Livingston, Michael Markowitz, Scott Marshall, Simo SOrce
* Note: John Gray, Darren, Dieter on LOA.

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (July 29, 2026)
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
* Motion: That the minutes posted for [July 29, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260729) be approved.
* Moved: Richard. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3
* In Review  
  * Dieter is LOA, so skipping his items. 
  * Bob's in review needs a bit more work.
  * CK_Ulong Issue #111
     * Simo moves to merge. Richard seconds. No abstentions, objections or comments Bob Squashed & merged.
     
* In Progress
  * 

* To Do
  * No update from Valerie on historical mechanisms, Bob does not have updates. Darren does not have updates. Tim, neither. John G on LOA.
  * C_GetFunctionList #107
    * This is deprecation notice only, not actual deprecation. Tim is concerned it could break old stuff that happens to still work. 
    * could put this in profiles as well - (well, remove it from our profiles). Not recommended for new applications, no specific timeline, non-conformance.  Reassign to Valerie, she will work with Tim on also updating profiles.
  * Define big integer #116 (Richard)
    * PR was in "needs classification" board. Simo corrected.
    * Discussion regarding how this would work in GetAttribute Value.  Concerned about some token implementation differences. It could be unset.  Ideally can be able to tell the difference between "I set it, and it's 0" or "it is unset".  How to detect between a NULL label? the attribute is optional (like for RSA and some tokens). In RedHat token could never NULL.  How do you distinguish empty vs null?  Tim is happy with proposed changed, but would like to see further clarity.  This would be a great in-person conversation.
    * Label is not helpful here, not consistently set.  Vendors have added extensions to cover.  May need further work.
    * Current patch improves on the current situation, not a full solve
    * Richard moves to merge, Hamish seconds. No abstentions, objections or additional comments Bob Squashed & merged.
    * Rim will email Valerie details for follow-up issue.
  * Introduce Timestamp (issue #118)
    * This would bring some parity with KMIP.  Reassign to Scott, he can bring over the relevant KMIP definitions.
 

* (time pending/motivated TC member) Review non-prioritized issues
  * PR #00 assigned to John (looks like he raised it) - can discuss next week.
  * Issue #121 (DHKEM and HPKE) (Simo)
    * Likely a separate mechanism. Simo will continue to explore.
    * MLKEM - if it is different enough, could be a different mechanism.
    * how could we do this in a way that is not over complicated.

* Unclassified
  * 
     
### New Business
 * No time


### Next Meeting
* Motion: Set next meeting for Sept 9, 2026, starting at 1PM PT.
* Moved: Michael. Seconded: Richard. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* Aaron

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Simo. Seconded: Michael. No objections, abstentions, or comments.
* Meeting Adjourned 2:01 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

