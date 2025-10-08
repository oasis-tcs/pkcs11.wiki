# September 24, 2025 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F took minutes.

## Attendance
* Attendance: Valerie Fenwick, Dieter Bong, Hamish Cameron, John Gray, Deepak Kumar Gupta, Michael Markowitz, Jonathan Schultz-Hewett, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (September 10, 2025)
* PKCS#11 v3.2 - Comment Log
* PKCS#11 v3.3
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: John G.. Seconded: Hamish. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [September 10, 2025](TC‐Meeting‐Minutes20250910) be approved.
* Moved: Dieter. Seconded: Simo. No comments, abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/oasis-tcs/pkcs11/wiki/3.2WorkItems). [New project board](https://github.com/orgs/oasis-tcs/projects/14/views/4}
* Public Comment Log (Tony / John G.)
  * Now that we have approved the minutes from Sept 10, can publish the public log and move forward in our next meeting.
  * will move 3.2 carry-overs 



## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)

* External mu support - Issue 19 (Hamish)
  * put what he had from PDF and put into Markdown, checked into his fork.  Starting work on the other part in his fork. Does committee want to see the PR for consuming in signing? 
    * If it is not, yet, significantly different from the PDF, there isn't really anything else to look at.  As things change, people generally like to see proposed changes earlier than later. 
 
* HASH restructuring - Issue 31 (Dieter)
  * Finished editing and put in markdown, have a colleague reviewing & fixing some formatting. have submitted a pull request.  After doing that, some formatting is still odd. 
  * Simo will check to see if he can help figure out what in Markdown is making it look funny.

* Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
  * deferred

* Composite Signatures - Issue 34 (John Gray)
  * Few tweaks expected out of IETF, still, but should not have major impact. John will start working on something over the next 2 weeks. 
  * What section should this go into? A new one? Dieter's preference is a dedicated section, as it will apply to multiple algorithms. 
  * will it only be a new mechanism? or also it's own set of functions? There are 2 possible approaches.  Could be a single atomic operation, or could be multi-part.  In IETF there will be a separate/specific OID for the unique combinations. A new mechanism, would it require 2 keys? You could think of it that way, or one key that is composed of multiple keys.  How should PKCS#11 enforce this? There are pros and cons to both approaches. Underlying implementation should be able to figure this out from the OID. John will start with one approach and see how it looks

* KMAC Consideration - Issue 37 (Simo) 
  * Simo created a PR to show what he is thinking. CKM_KMAC128 and CKM_KMAC256 using the CK_KMAC_PARAMS structure.  Signature length is arbitrary, would this still be okay to use in a signature section? 
  * Simo will send out his questions & and link to PR.  In future, we may just put questions in the PR and have an agenda item to review PRs.


## New Business
* Tim added some of the meeting notes into the tickets themselves. is that useful for folks? 
  * When it provides additional context that would be useful. 

## Next Meeting
* Simo moved to set next meeting for October 8, 2025. Seconded: Hamish. No objections, abstentions, or comments. Meeting date set.
* Valerie Moves to grant Tony Cox a leave of absence, Michael seconded. No objections, abstentions, or comments.  LOA granted.
  

## Call for Late Arrivals
* Deepak


## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Jonathan. Seconded: Simo. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:46 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)