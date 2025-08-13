# August 13, 2025 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F took minutes.

## Attendance
* Attendance: Valerie Fenwick, Robert Relyea, Dieter Bong, John Gray, Darren Johnson, Scott Marshall, Jonathan Schulze-Hewett

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (July 30, 2025)
* PKCS#11 v3.2 - Comment Log update
* GitHub Project update
* PKCS#11 v3.3
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Dieter . Seconded: Jonathan. No objections, abstentions. Comment: Allow new member to introduce himself before we dig in. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [July 30, 2025](TC‐Meeting‐Minutes20250730) be approved.
* Moved: Jonathan. Seconded: Bob. No comments. No abstentions. No objections. Minutes approved.

## Welcome new members
* John Gray, Entrust, just joined the TC. Also involved in IETF, working on composite drafts, in particular.

## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/oasis-tcs/pkcs11/wiki/3.2WorkItems)
* Public Comment Log (Tony) https://www.oasis-open.org/policies-guidelines/tc-process-2017-05-26/#publicReview
  * Tony is out this week. Valerie did send pointers to comments and committee discussions.
  * The only change TC agreed to make was to fix the missing comma in the header files. Cannot finalize the standard until we post the comment resolution log. 
  * Developers, etc, should be able to begin to adopt v 3.2 as we will not be making any material changes.

## GitHub Updates
* Project setup update
  * Tim set up some projects, copied all open issues into GH issues.
  * People seem to be able to access.  Seems to work for us for now.


## PKCS#11 v3.3
* External mu support (Hamish)
  * Hamish ish out this week, deferred. 
 
* HASH restructuring (Dieter)
  * New [version](https://groups.oasis-open.org/higherlogic/ws/groups/922ef643-1e10-4d65-a5ea-018dc7d3f0a4/documents/working_drafts/document?document_id=72956) uploaded today. Renamed the header column, consistency between old & new notation. Fixed table in section 6.21, fixed mech vs function from digest to derive (bug fix) .  Forgot to add Key Derivation to table 142, which is fixed.  In table in section 6.22 removed SKHA256_KEY_DERIVATION) (table 143) - it should not have been there.   Today, section 6.9 is called HMAC mechanisms, but it has a definition that fits better in 6.22 - just some movement of existing text. Will rename to something like General Block Cipher, to better describe remaining content in section.
    * Next steps - how to do this using pull requests, and will do a pull request.
    * Valerie: have we asked for starting documents? no, we have not. Valerie will ask for starter documents in markdown. 
    * TC can review the pull request, take a vote and (if approved) Bob/Valerie can approve the PR. 
* Other 3.3 issues are still tagged against 3.2 milestone, as they were comments. Once we disposition our comments, we can update their milestones to 3.3 and start assigning owners.
* Question on timing of 3.3, will solidify more once we get 3.2 out the door. We do plan a committee note for external-mu

## New Business
*

## Next Meeting
* Dieter moved to set next meeting for August 27, 2025. Seconded: Jonathan. No objections, abstentions, or comments. Meeting date set.
  * heads up, Bob will be traveling in September.
  

## Call for Late Arrivals
* 

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Jonathan. Seconded: Dieter. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:39 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)