# October 22, 2025 Meeting Minutes

##  Meeting commenced 4:05 PM EST
* Roll call taken by Bob R, quorum achieved.
* Simo took minutes.

## Attendance
* Attendance: Mike Markowitz, Dieter Bong, Simo Sorce, Bob Relyea, Richard Kettlewell, Darren Johnson , Deepak Gupta, Hamish Cameron, John Gray, Tony Cox, Scott Marshall, Jonathan Schulze-Hewett

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (October 08, 2025)
* PKCS#11 v3.2 - Comment Log
* PKCS#11 v3.3
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Jonathan Schulze-Hewett. Seconded: Simo Sorce. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [October 08, 2025](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20251008) be approved.
* Moved: Dieter Bong. Seconded: John Gray. No comments, abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/oasis-tcs/pkcs11/wiki/3.2WorkItems). [New project board](https://github.com/orgs/oasis-tcs/projects/14/views/4}
* Public Comment Log (Valerie/Bob/Dieter)
  * Valerie unable to attend today, but shares this status: I moved carry-over items from 3.2 Project Board to 3.3 Project board, emailed the comment log to our Comment List and emailed TC Admin regarding next steps. Emailed Bob & Dieter re: Pending minor editorial updates & header file change (Issues: [24](https://github.com/oasis-tcs/pkcs11/issues/24), [29](https://github.com/oasis-tcs/pkcs11/issues/29) and [42](https://github.com/oasis-tcs/pkcs11/issues/42)), then we need a new zip file 
    * Valerie's further update: I filed GH Issues for Public Comments raised during our review and for "deferred work items" from [github.com/oasis-tcs/pkcs11/wiki/...](https://github.com/oasis-tcs/pkcs11/wiki/3.3WorkItems#work-items-deferred-from-pkcs11-32) 
Some public comments already had GH Issues, others I had to file. If I made a duplicate, please feel free to close as such
In one case, split an issue (half was deferred to 3.3, half was considered editorial)
  * Still need: Statements of Use from Vendors, please start working with your legal/ PR teams.

### Motion to approve 3.2 documents
* Motion: The TC approves PKCS #11 Specification Version 3.2, Committee Specification Draft 02 Working Draft 01, 22 October 2025  contained in the following URLs as a Committee Specification and further approve that it be submitted for Special Majority Vote.
  * Document published at: [https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=73029&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=73029&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4)
  * Headers file published at: [https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=73031&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=73031&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4)

* Moved: Simo Sorce. Seconded: Dieter Bong. No comments, objections, or abstentions. Motion approved.


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)

* External mu support - Issue 19 (Hamish)
  * Create a draft (#49)
  * Discussion about how the public key (hash) is provided to the mechanism
  * Decided to split pull request in two signing mu vs generating mu
 
* HASH restructuring - Issue 31 (Dieter)
  * Some clerical restructuring of the PR is still needed

* Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
  * Deferred, Darren had to drop at 4:46 EST

* Composite Signatures - Issue 34 (John Gray)
  * IETF is close to approving (progress!)
  * In a month from now should have a first proposal, with one option, for PKCS#11  

* KMAC Consideration - Issue 37 (Simo) 
  * Simo explains changes that were done compared to the last meeting

* Control spec file order with an explicit list - Issue/PR 40 (Simo)
  * Bob merged PR 40, per last meeting's approval.

* Add Support for Composite KEM - Issue 35  (John Gray)
  * Will happen after Composite signature

## New Business
* no new business

## Next Meeting
* Simo Sorce moved to set next meeting for November 5, 2025. Seconded: Dieter Bong. No objections, abstentions, or comments. Meeting date set.
* 

## Call for Late Arrivals
* 


## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Jonathan Schulze-Hewett. Seconded: Mike Markowitz. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 4:58 PM EST.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)