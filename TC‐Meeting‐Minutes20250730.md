# July 30, 2025 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F took minutes.

## Attendance
* Attendance: Valerie Fenwick, Bob Relyea, Tim Hudson, Tony Cox, Simo Sorce, Hamish Cameron, Tony Cox, Darren Johnson, Scott Marshall, Michael Markowitz, Jonathan Schulze-Hewett.

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (July 16, 2025)
* PKCS#11 v3.2 - Committee Specification Draft review out through July 29, 2025
  * Any new comments since last meeting? 
  * Volunteer to create the comment log: https://www.oasis-open.org/policies-guidelines/tc-process-2017-05-26/#publicReview
* GitHub Project update
* PKCS#11 v3.3
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Hamish. Seconded: Jonathan. No objections, abstentions or comments. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [July 16, 2025](TC‐Meeting‐Minutes20250716) be approved.
* Moved: Tony. Seconded: Hamish. No comments. No abstentions. No objections. Minutes approved.

## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/oasis-tcs/pkcs11/wiki/3.2WorkItems)
* Public Comments (Open through July 29)
  * Falko Strenzke on July 22
>  I have the following comment on PKCS #11 v3.2 Committee Specification Draft 01:

> In line 16633 it says about ML-DSA:

> "Verification is only for single part verifications or multipart verifications when the C_VerifySignatureInit interface is used"

> This requires to set the signature before the message is provided. This seems like an unnecessary restriction since ML-DSA signature verification doesn't require any element of the signature before consuming the message, if I am not mistaken. 

> Streaming the message is thus not possible for protocols that send the signature after the message.
     * That is correct, does not require.  But this may an inconsistency that we can fix as an editorial. No concerns with fixing this as editorial.
  * [Jonathan Schulze-Hewett](https://groups.oasis-open.org/profile?UserKey=43a69da8-35dc-44cb-9b2a-018dca6e16d4) (to member list)
     > The "footnotes" are 4,6,7 for CKA_SEED and 1,4,6,7 for CKA_VALUE which means that CKA_SEED is optional in C_CreateObject, and CKA_VALUE is required. The text below the table says that only one of them must be specified "on C_CreateObject".
     * The prose are correct. Removing the footnote could be an editorial change, since it is incorrect. in 3.3 we can add a corrected footnote to the table.  let's include this comment in the log as well.

* Volunteer to create the comment log before our next meeting?  
  * upload comment log to the document repository.  Can mention it in our next motion that we also approve the comment log.
  * Tony Cox volunteered to create the comment log. Valerie will send the links to Tony.

## GitHub Updates
* Project setup update
  * Bob had not reached out to Tim, yet, but we do believe we have all of the correct permissions to set things up. Bob seems to have permissions to create projects. 
  * Tim can set up a basic project, similar to OpenSSL.  Avoid labels, group issues in pipelines, give us visibility to the outstanding issues.  We can adjust to suit PKCS#11. Can also add prioritization and milestones.  A version release could be a milestone, for example. 
    * Project board location? General preference for oasis-tcs / pkcs11


## PKCS#11 v3.3
* External mu support (Hamish)
  * Posted a draft, comments are welcome.  Hamish is still working on the second half (digest)
  * [https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=72916&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=72916&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4)
 
* HASH restructuring (Dieter)
  * Pending incorporating feedback from prior meeting. Dieter is out this week.

## New Business
*

## Next Meeting
* Hamish moved to set next meeting for August 13, 2025. Seconded: Jonathan. No objections, abstentions, or comments. Meeting date set.
  * Hamish will be missing next meeting, but only for that meeting.

## Call for Late Arrivals
* Michael Markowitz

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Jonathan. Seconded: Michael. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:38 PM PT.
