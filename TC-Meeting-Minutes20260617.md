# June 17, 2026 Meeting Minutes

##  Meeting commenced 
* Roll call taken by Bob, quorum achieved.
* NAME took minutes.

## Attendance
* Attendance: 
  * 

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (April 22, 2026)
* PKCS#11 v3.2
* PKCS#11 v3.3
  * In Review
  * In Progress
  * To Do
  * (time pending/motivated TC member) Review non-prioritized issues
* New Business
  * 
* Next Meeting
* Call for late arrivals
* Adjourn

## Meeting Notes:

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved:  NAMR, Seconded: NAME.  No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [May 06, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260506) be approved.
* Moved:  Dieter, Seconded: Hamish. No abstentions, objections or comments. Minutes approved.

## PKCS#11 v3.2
* Motion to approve quote from TC for Press Release
  * The OASIS PKCS #11 Technical Committee (TC) said, “Version 3.2 delivers a stronger, cleaner Cryptoki interface and gives implementers a clear, interoperable foundation for addressing emerging threats while maintaining compatibility with existing security infrastructure. As the cryptographic landscape shifts, PKCS #11 remains the stable core that real-world deployments depend on.”
  * Moved: Hamish Moves, Seconded: John. No abstentions, objections or comments. Quote approved.
* Call for quotes of support for the v 3.2 press release: Who can try and send one by **10 June 2026?** 
  * If sponsors want to add quote, contact Valerie, or Mary Beth Minto (OASIS) at [marybeth.minto@oasis-open.org](mailto:marybeth.minto@oasis-open.org) 


## PKCS#11 v3.3
  * In Review  
    - No items in review
  * In Progress
    - Dieter: update on new shorter SLH-DSA parameter sets. Waiting for NIST to approve.
    - Bob: #43 ML-KEM type with recommendations - No update.
    - Bob: #50 C_AsyncJoin - No update.
    - Bob: #36 - CI for header file modifications - No Update.
    - Simo: #15 Discovery size of ciphertext - No Update.
    - Hamish/Tim: #45 Cross over version - No update.
    - Dieter:  #84 - Single step functions:  No update, but hoping to have an update next meeting.
       - Dieter asked about renaming it atomic functions verses single step function (etc C_EncryptAtomic).  Will publish first version using atomic wording.
    - John: #100  Editorial issues in composites - will update next time.
  * To Do
    - No discussion.
  * (time pending/motivated TC member) Review non-prioritized issues
    - No discussion.
     
* New Business
  * Question from Simo:  What is the position of the committee when it comes to older specs?   Lots of vendors still using 2.4.  We don't make any statements about it.  Aaron mentioned some of the stuff they use is still 2.2!  If you just add the mechanisms, there is a chance things will work, but adding new functions will likely not work.  Should we deprecate or remove functions, this should be discussed?  Discussion of what we consider a breaking change in the specification?  One view is there is never a breaking change because we make the spec.  Simo put in issue #107 for further assessment.


## Next Meeting
*  Aaron moved to set next meeting for Jun 17, 2026, starting at 1PM PT. Seconded: Mike Markowitz. No objections, abstentions, or comments. Meeting date set.

## Call for Late Arrivals
  * Simo

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: John. Seconded: Simo. No objections, abstentions, or comments.
* Meeting Adjourned 4:34 PM PT

## Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)
