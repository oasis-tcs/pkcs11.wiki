# July 16, 2025 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F took minutes.

## Attendance
* Attendance: Valerie Fenwick, Robert Relyea, Tony Cox, Mike Markowitz, Jonathan Schulze-Hewett, Dieter Bong, Hamish Cameron, Simo Sorce, Darren Johnson


## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (July 02, 2025)
* PKCS#11 v3.2
  * Comments
* PKCS#11 v3.3
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Jonathan. Seconded: Michael. No objections, abstentions or comments. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [July 02, 2025](TC‐Meeting‐Minutes20250702) be approved.
* Moved: Dieter. Seconded: Jonathan. No comments. No abstentions. No objections. Minutes approved.

## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/oasis-tcs/pkcs11/wiki/3.2WorkItems)
* Public Comments (Open through July 29)
  * Falko Strenzke
  1. CKA_COPYABLE
     * Agree this is an error.  Is this a typo we can fix in v3.2? It is a typo, but seems to be out of scope for just editorial. If you make it copyable, could be a security issue. Even if we do not say in the spec, most likely someone would not do that. Should consider fixing for 3.3. 
  2. Only single-part operations are defined for XMSS and HSS
     * This is worth addressing, but out of scope for editorial. Will consider for 3.3. 
  * Who is collecting our responses for public comment?
    * By our next meeting, we should have the rest of our comments. We are looking for volunteers to collect for official response, should be able to collect from the minutes.


## PKCS#11 v3.3
* External mu support
  * Hamish has uploaded a draft proposal: https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=72916&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4
  * Need a special hash from the public key. How would we get this from the token?   We will need a function to ask for a token.  Hamish's proposal handles signing, not the calculating of the external mu.  It's potentially a hash, but... not really.  Not an HMAC.  What if we have to do the generation completely outside? need to cover that case.  Special kind of digest.   
  * SLH-DSA (State Less Hash). 
  * Init function could fill it in. needs to know at init time. 
  * need to give the mu and the value, or cannot verify or generate the signature. 
* HASH restructuring 
  *  Dieter has uploaded a new proposal for restructuring sections for hash functions including BLAKE2B, key derivation based on hash/expansion functions, and HMAC; see https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=72910&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4 . Ask people to have a look and comment ( Simo already shared feedback on GOST R34.11).
  * Dieter himself found some small issues and shared screen during the meeting.  Added Blake2b to all of the tables.  Added Blake2B derivation to the table.  We are missing Blake2b as a hash. why? something related to post quantum signing.  Shake may need an absorb & squeeze interface, slightly different than standard digest.  that would be beyond this editorial update. ChaCha may be similarly half used. Bob will file a git issue to track this.
  * There are 2 small paragraphs in 6.8 or 6.9 that don't have a lot of content - may drop them. Dieter will take a look.
* Simo would also like to add KMAC, will file an issue and perhaps generate a proposal
* Enabling projects to track 3.3 work - No update. Bob will reach out to Tim to set something up. 

## New Business
* How should we make proposals now? a PR off of main for now would be nice. 


## Next Meeting
* Jonathan moved to set next meeting for July 30, 2025. Seconded: Hamish. No objections, abstentions, or comments. Meeting date set.
  * Dieter will be on vacation next meeting.
  * Simo will be out for August. Valerie moves , Jonathan seconded.  motion passes.

## Call for Late Arrivals
* None.

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Simo. Seconded: Dieter. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:57PM PT.
