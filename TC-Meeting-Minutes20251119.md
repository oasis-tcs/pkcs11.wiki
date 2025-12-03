# November 19, 2025 Meeting Minutes

##  Meeting commenced 4:00 PM EST
* Roll call taken by Bob R, quorum achieved.
* John Gray took minutes.

## Attendance
  * Tim Hudson, Rob Relyea, John Gray, Mike Markovitz, Darren Johnson, Deepak Gupta, Hamish Cameron, Richard Kettlewell, Scott Marshall, Simo Sorce, Tony Cox, Valerie Fenwick, Jonathan Schulze-Hewett

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (November 5, 2025)
* PKCS#11 v3.2 - Statements of Use
* PKCS#11 v3.3
* (time pending) Classification GH Issues with no milestone.
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

## Motion to approve Agenda
  - Hamish Moved, Michael 2nd.  No comments, objections, or abstentions. Agenda approved. 

## Motion to approve Minutes
* That the minutes posted for [November 5, 2025](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20251105) be approved.
  - Hamish Moved, John Second.  Approved. No comments, abstentions or objections. Minutes approved.

## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/4)
* PKCS#11 v3.2 - Statements of Use
  - Ballot passed without issue.  So far two statement of works.  Need one more.  
  - Question on whether it is a legal statement.  In past some people have had their legal look at it.
  - Question of where the 2 came from:  Answer:  One is from Jonathon and one from outside the TC.  
  - Hamish has one that is currently with legal team.  
  - Tim Hudson says Cryptsoft can make a statement of use if needed.

## PKCS#11 v3.3
* Items Tracked [3.3 Work Items](https://github.com/orgs/oasis-tcs/projects/14/views/5)
  - External Mu Support - Issue 19 (Hamish)
    - Simo helped get it into shape.  No change on the second part of generate Mu.  PR comment from an external person to be addressed.  
    - Some people want to model it as a Digest algorithm.  
  * External ML-DSA mu calculating/generation - Issue 49 (Hamish)
    * No notes
  - Hash restructuring - Issue 31 (Dieter)
    - This is mostly editorial restructuring, but there were a few things added.
    - No objections to merge it in.  
    - Simo will Merge it
  * Multi-Part Operations for XMSS and HSS - Issue 32 (Darren)
    * No notes (deferred?) 
  - Composite Signatures  - Issue 34 (John Gray)
    - John started work, but not ready to show anything.
    - At IETF Composite Signatures received official Object ID's.  
    - https://www.iana.org/assignments/smi-numbers/smi-numbers.xhtml#smi-numbers-1.3.6.1.5.5.7.6
  - KMAC  - Issue 37 (Simo)
    - There is a Pull request for Proposing a KMAC Mechanism
    - Will wait to Merge as it conflicts with the Hash restructuring 
    - Discussion on the name XoHash vs XofHash 
    - Discussion of proposing C_DigestXofInit C_DigestXofUpdate C_DigestXofExtract C_DigestXofFinal
    - Action:  Document to be update with the updated names, and everyone to look at the text.  Will vote on this next week.

## (time pending) Classification GH Issues with no milestone.
* Items tracked on the [Needs Classification](https://github.com/orgs/oasis-tcs/projects/14/views/6). May need v 3.3 or 3.4 milestone added, may need to be closed as fixed or will not fix.  Do as many as time allows.
  - A separate group will look at the items that should be closed.   Tim, Bob and Valerie    
  - Action:  Valerie to set up meeting to go through the list.  

## New Business
  - Issues when trying to use CKM_PUB_KEY_FROM_PRIV_KEY (Issues #56 and #57).
  - Discussed at the meeting, and its ready for review.
    
## Next Meeting
  - December 3rd.  Motion Jonathon, Michael 2nds. No objections, abstentions, or comments. Approved.

## Call for Late Arrivals
  - Valerie, Jonathon 

## Motion to Adjourn
  - Motion to Adjorn. Moved by Simo, Jonathon 2nd. No objections, abstentions, or comments. Approved.   

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)