# Sept 09, 2026 Meeting Minutes

## Meeting commenced 1:03 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Richard Kettlewell, Joe Livingston, Michael Markowitz, Bob Relyea, Jonathan Schulze-Hewett, Simo Sorce, Dieter Bong, Hamish Cameron, Aaron Curley, John Gray, Deepak Kumar Gupta

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (August 26, 2026)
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
* Moved: Hamish, Seconded: Simo. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [August 26 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260826) be approved, with editorial corrections as noted.
* Moved: John. Seconded: Simo. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3
* In Review  
  * Clarification about ml dsa private key objects footnotes https://github.com/oasis-tcs/pkcs11/pull/120 (Dieter)
    * Dieter moves to merge. Simo seconds. No abstentions, objections or comments. Bob merged & squashed.
  * PR: Address issues in ticket #100 https://github.com/oasis-tcs/pkcs11/pull/123 (John G.)
    * RFC editor assigned, numbers unlikely to change now. Dieter has also reviewed.
    * John G moves to merge. Hamish seconds. No abstentions, objections or comments. Bob merged & squashed.
  * Single step functions in pkcs#11 https://github.com/oasis-tcs/pkcs11/issues/84 (Dieter)
    * Big change, Dieter just pushed it last week. Would like some deeper reviews. Doing signature in one single call.
    * Discussion around Digest XOF atomic and other operations.
      * Is this new functionality? or is this just simpler? Idea is it will be simpler.
      * Discussion around the buffer size and value.
    * Why do only some functions have atomic? Encapsulate / Decapsulate/ Wrap and Unwrap must be atomic.  double check that no others are missing.
    * Is there any ambiguity possible? Dieter tried to be clear, but open to feedback.
    * TC: Take a look and add comments directly to the issue.
     
* In Progress
  * New functions introduced in PKCS#11 v3.3. https://github.com/oasis-tcs/pkcs11/issues/127 (Dieter)
    * This is a catch all for all new functions added.  Must have for the release.
 

* To Do
  * No updates on most to-do
  * Propose adding CI for header file modifications (Bob)
    * Bob has started work on this, it is already finding missing things (like return codes section is missing some of the codes!)
      * Moved to in progress
  * Historical Functions & C_GetFunctionList deprecation notification (Valerie)
    * No progress, but thinking of ideas, these are related. 
    * Bob's CI also works on this document and Profiles. Will send Valerie his findings.


* (time pending/motivated TC member) Review non-prioritized issues
  * Add support of Chinese cryptographic mechanisms https://github.com/oasis-tcs/pkcs11/issues/119
    * These are defined in ISO specs.  Valerie will add this to our next meetings as a discussion topic. Whether we want to include these, beyond recommending Vendor Defined Mechanisms.
  * Add mechanism to be able to perform DHKEM and HPKE https://github.com/oasis-tcs/pkcs11/issues/121 (Simo)
    * Moved to To-Do
  * Ability to return the list of attributes for an Object https://github.com/oasis-tcs/pkcs11/issues/129
    * Valerie just filed. Moved to To-Do.
  * PR Add SSH key derivation specification- #125 (Simo)
    * moved to in progress. Simo is requesting reviews.

* Unclassified
  * 
     
### New Business
 * Scheduling of 3.3 - early review?
   * When we feel we are nearly done, we will move the spec to committee spec draft.
   * In GitHub, people can see the work we have already completed.  Less obvious, maybe, because we are not mailing out large word documents.
   * Current focus is on completing High Priority items, then "ship it"
   * Completed board: https://github.com/orgs/oasis-tcs/projects/14/views/9


### Next Meeting
* Motion: Set next meeting for September 23, 2026, starting at 1PM PT.
* Moved: Dieter. Seconded: Hamish. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* None

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Simo. Seconded: John G. No objections, abstentions, or comments.
* Meeting Adjourned 1:56 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

