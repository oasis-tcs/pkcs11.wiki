# November 4, 2026 Meeting Minutes

## Meeting commenced 1:03 PM PT
* Roll call taken by Bob Relyea, quorum achieved.
* John Gray took minutes.

## Attendance
* Robert Relyea, Hamish Cameron, Darren Johnson, John Gray, Dieter Bong, Jonathon Schulze-Hewett, Simo Source, Richard Kettlewell,  Deepak Gupta

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (October 21, 2026)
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
* Moved: Hamish, Seconded: Dieter. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [October 21, 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20261021) be approved, with editorial corrections as noted.
* Moved: Simo. Seconded: Hamish. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3

* In Review 
 - #162 New functions in pkcs11 v3.3  - May need atomic functions, but should be in synch.  
        - Review in progress, everyone come ready to decide on merging the pull request next meeting.
     - #105 - Additional parameters for SLH-DSA - still waiting for NIST
     - #147 not ready yet
     - #160 - Allocate mechanism numbers.  Bob makes motion to accept pull request.  John Second.  Merged!
     - #114 - IKEV2_MULTI-KEY..  Bob moved, Hamish second. Merged!
     - #126 - Some steps functions in PKCS#11 - Dieter motions to merge it.  Simo seconds.  Merged!
     - #149 - Add timestamp attribute - open question on whether the same key should have a different timestamp for the
              same object. In very beginning of definition, a copy operation should set a new timestamp, its a new object
              creation. Copy object changes a timestamp, which was the original proposal.  Darren motion to Merge pull
              request, Simo seconds.  Merged!
     
  * In Progress
     - #153 - FrodoKEM - Dieter started work on FrodoKEM - moved card to in progress.  May be ready next meeting
     - #161 - Update Readme for allocating identifiers - the readme explains how it works.  Needs review.
        - Some discussion on proposal: Hamish asked question, Simo had point about using timestamp as line
          on the file.  The script has to be run after rebasing on main.  Proposal file only needs to overwrite
          a timestamp file.  Pull request will be merged on the previous one, so update would be fine.  Bob 
          will update to make sure it put up proposal first.  Can only allocate 1 time with tools, then multiple
          proposals can be approved.  Committee has chance to look at numbers proposed.
        - Dieter:  Question about the opt setting in the file?  Answer. It only affects mechanisms.  It means numbers
          may not be contiguous.  
        - Can scripts be run on internet, or do you need a local installation.  It needs to be run in a fork of a 
          directory,  python script.  Hamish did it locally using external mu. 
     - #138 - In progress - Not much changed in last few weeks.  Next step will be to put it into a pull request.   
     - #125 - Not ready

   * Low:  #76 - Graphics - no updates
         #119 - Not started yet
         #121 - Not started yet

### New Business
   - Template attributes - Mostly about Bob checking things in the scripts.  

### Next Meeting
* Motion: Set next meeting for November 18, 2026, starting at 1PM PT.
* Minutes missing who moved, but noted the meeting date was set.

### Call for Late Arrivals
* none

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: John moves. Seconded: Simo No objections, abstentions, or comments.
* Meeting Adjourned at 1:45PM PT. 

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

