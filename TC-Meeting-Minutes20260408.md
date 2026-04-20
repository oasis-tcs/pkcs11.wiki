# April 08, 2026 Meeting Minutes

##  Meeting commenced 1:01 PM PT
* Roll call taken by Bob R., quorum achieved.
* Valerie F. took minutes 

## Attendance
* Attendance: 
  * Valerie Fenwick, Dieter Bong, Hamish Cameron, Aaron Curley, John Gray, Deepak Kumar Gupta, Darren Johnson, Richard Kettlewell, Joe Livingston, Michael Markowitz, Scott Marshall, Bob Relyea, Jonathan Schulze-Hewett, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (March 25, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * In Review
  * In Progress
  * To Do
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
  * High level proposal: Reorganize Mechanism section of document based on type (for example, Symmetric, Signature, etc) (Simo)
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Jonathan. Seconded:  John G. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [March 25, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260325) be approved.
* Moved: Dieter. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
 * pending public review


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)


### In Review

* Add support for Composite Signatures in PKCS11v3.3 (John G)
https://github.com/oasis-tcs/pkcs11/issues/34
  * PR https://github.com/oasis-tcs/pkcs11/pull/68
  * Workflow now passing, easier to do that that John G is a member of workspace. Simo had a comment on spacing, fixed.
  * John moved to merge, Simo seconded.  Requested we use "squash and merge".  no objections, abstentions or comments. Bob merged.

* Add Support for Composite KEM in PKCS11v3.3
https://github.com/oasis-tcs/pkcs11/issues/35 (John G)
  * there is a PR, but not showing up in the board. Not linked to the issue. be sure to add a "fixes tag" in PR, you can put the issue in description of the PR
  * Let's review before next meeting.

* Add workflow to post doc artifact links on PRs
#96
 (Simo)
  * Technical only change, does not touch the specification. 
  * When you create a PR, we already. have have a workflow - will be pass or fail. the workflow creates PDF and markdown.  They are not easy to find.  This workflow will run after the main workflow and paste the link directly in a PR, make it easier to see the result.   The documents go away after awhile, only useful during review of PR. Some discussion amongst TC.
  * Simo moves to rebase and merge.  Dieter seconds. No objections, abstentions or comments. Bob merged.


### In Progress

* No updates on in progress items.

## To-Do

* No updates on to-do items.

## (time permitting) Classification non-prioritized issues for 3.3
* No non-prioritized mechanisms.
  

## New Business
* High level proposal: Reorganize Mechanism section of document based on type (for example, Symmetric, Signature, etc) (Simo)
  * Been looking at our document.  We now have 60 sections in our mechanisms.  Should we deprecate?
  * We do have a Historical Mechanism document, maybe we have some more candidates for Historical Mechanisms document. 
     * https://docs.oasis-open.org/pkcs11/pkcs11-hist/v3.0/os/pkcs11-hist-v3.0-os.pdf
     * The historical mech documents is not in markdown, yet. User guide & profiles still need to come in as markdown.
     * We need issues to bring our remaining documents into markdown.  Simo can help move them into markdown.  Valerie will file the issues.  
  * How could we split? Maybe symmetric and asymmetric.  Signatures would be hard.  Maybe Post Quantum / Pre-Quantum. Valerie proposed maybe first pass at nominations to move into historical mechanisms document, to not worry. Maybe Asymmetric, Symmetric, PRS and then .. what is left? 
* When is 3.3 targeting to come out? do we have milestones?
  * Not until after we finish 3.2, but really after we get the most critical features in. (mu support, composite KEM, etc), we can create committee notes for things.  Sometimes in face-to-face (we have not had) we could declare minimum requirements, when those are done, do last call for any "nice to have" work, and start public reviews.   it is possible to parallelize while we are waiting for 3.2 to finish it's timers, once we are ready with the "big items"

## Next Meeting
* ICMC will be happening, can we start 30 minutes later? Yes.
* John G moved to set next meeting for April 22, 2026, starting at 4:30ET. Seconded: Simo No objections, abstentions, or comments. Meeting date set. 
  

## Call for Late Arrivals
  * none.

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Dieter . Seconded: John G. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:50 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
