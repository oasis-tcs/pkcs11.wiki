# January 14, 2026 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F. took minutes.

## Attendance
* Attendance: 
  * Valerie Fenwick, Bob Relyea, Dieter Bong, Hamish Cameron, Aaron Curley, John Gray, Deepak Kumar Gupta, Richard Kettlewell, Scott Marshall, Jonathan Schulze-Hewett, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (December 3, 2025)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: John G. Seconded: Jonathan S. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [December 3, 2025](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20251203) be approved.
* Moved: Dieter. Seconded: Hamish. No comments, abstentions or objections. Minutes approved.


## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* Valerie: Pending moving spec for Special Majority Vote.  Delayed due to issues with documents repo.  Thank you, Deepak, for making a backup of our document repo.


## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)
* PKCS#11 mechanism with hash value 𝜇 for calculating an ML-DSA signature - Issue 19 (Hamish)
  * Hamish fixed some typos from Dieter & Simo.  Reviewed changes in TC meeting.
  * Hamish moved to merge, Dieter seconded. .... 
  * Valerie merged.

* issue 33 - previously merged. 
* Public Comment - Falko Strenzke - ML-DSA comment - Issue 28 (Dieter)
  * No Update

* CKM_ML_DSA_EXTERNAL_MU value needs to be defined - Issue 58 (Bob/Hamish)
  * Still pending Bob defining the value.

* Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
  * No PR. No update.

* Composite Signatures - Issue 34 (John Gray)
  * John took comments from last meeting, incorporated into a word document (not, yet, in markdown).  Walked us through his changes, simplified the number of parameters. Made it more similar to ML-DSA.   There is a new version (14) at IETF, updated references. Bob recommended looking at other external standards we reference.
  * Specific to ML DSA? Not currently generic, going through standardization in IETF. For others, like Falcon, would need to define a different parameter set.   Maybe we could future proof it, to make it easier to add parameters.  Or will these be completely different family?  Possibly. But then the name of the mechanism would change.   Could we have a generic one? Many debates in IETF on having a generic mechanism, starting back in 2019.  PKCS#11 is a bit different, as we can limit the allowed parameters.  
  * Consider changing the name to CKM_COMPSIG_KEY_PAIR, etc. MLDSA would still be in the parameter. New ones would be new parameter types. 
  * Bob shared that mechanism parameters are something we have started using more broadly, we may need to add a method to query supported parameters. (Simo to file a new ticket to track this work)
  * Each token will likely only support a subset of parameter set. 
  * What about longer term plans for composite KEM? would need to be separate, nobody supports mixed use of keys. We are moving away from keys that can do both (direction from NIST expected).
  * next steps - get into markdown for folks to review. 

* KMAC Consideration - Issue 37 (Simo) 
  * We reviewed last meeting, there were a few missing function renames.  Immediately fixed after last meeting. 
  * Simo moves to merge PR 38. Jonathan seconds. No objections, 
  * Valerie merged.

* Restructuring of hash and HMAC mechanisms - Issue 39 (Dieter)
  * Already merged. 

* Issue 28 / PR 63 (Dieter)
  * Dieter just noticed a small mistake while we reviewed.  Will bring to next meeting.

* Issue 22 / PR 66 (Dieter)
  * Dieter made a change to match the comment, but is this the correct way forward? 
  * KEM is a type of key agreement that is pretty generic. Kyber is a key agreement. A key agreement algorithm, used as an encipherment, turned into a KEM.  Bob says this feels more like key agreement than encipherment, really neither of the two. Simo - would we need to ask LAMPS to change this to avoid the conflict? John noted this is about to be published: https://datatracker.ietf.org/doc/draft-ietf-lamps-kyber-certificates/11/
  * why is there a table? there has always been :-). Maybe we deprecate the table? or maybe we put KeyAgreement and KeyEncipherment there. 
  * sentiment is to keep the table, add non-repudiation to line 36 ... remove line 39 & 40. (per John Gray)
  

## (time permitting) Classification non-prioritized issues for 3.3
* 


## New Business
* None

## Next Meeting
* John Gray moved to set next meeting for Jan 28. Seconded: Dieter. No objections, abstentions, or comments. Meeting date set.

## Call for Late Arrivals
* Simo

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Hamish. Seconded: John G. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 2:00 PM PT.

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
