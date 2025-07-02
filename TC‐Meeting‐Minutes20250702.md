# July 02, 2025 Meeting Minutes

##  Meeting commenced 1:02 PM PT
* Roll call taken by Valerie F, quorum achieved.
* Valerie F took minutes.

## Attendance
* Attendance: Valerie Fenwick, Bob Relyea , Scott Marshall, Jonahtan, Tim, Simo, Hamish, Dieter, 

Dieter Bong, Hamish Cameron, Tony Cox, Scott Marshall, Bob Relyea, Tim Hudson
 Darren Johnson, 

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (June 18, 2025)
* PKCS#11 v3.2
* GitHub Update
* PKCS#11 v3.3
* New Business
* Next Meeting
* Call for late arrivals
* Adjourn

### Motion to approve Agenda
* Motion: That the agenda for this meeting be approved.
* Moved: Hamish. Seconded: Simo. No objections, abstentions or comments. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [June 18, 2025](https://github.com/oasis-tcs/pkcs11/wiki/TC%E2%80%90Meeting%E2%80%90Minutes20250618/) be approved.
* Moved: Hamish. Seconded: Bob. No comments. No abstentions. No objections. Minutes approved.

## PKCS#11 v3.2
* Items tracked in [3.2 Work Items](https://github.com/oasis-tcs/pkcs11/wiki/3.2WorkItems)
* We will need to respond to all comments in a comment log. Tim has done this sometimes in the past for the TC.
* [Tomas Gustavsson] (https://groups.oasis-open.org/discussion/comment-on-pkcs-11-v32-draft-specifications#bme3bce6c0-1d0f-4790-9dbf-843bcd7dcbf2)
`A few minor comments.

1. Support for external-mu ML-DSA (according to [datatracker.ietf.org/doc/...](https://datatracker.ietf.org/doc/draft-ietf-lamps-dilithium-certificates/)). I'm sure you have gotten comments about this already. My tests show that issuing and signing CRLs with a few real HSMs severely limits the usability of "pure" ML-DSA for use cases when Hash-ML-DSA can not be used. External-mu ML-DSA has been picked up by AWS in [docs.aws.amazon.com/kms/latest/developerguide/...](https://docs.aws.amazon.com/kms/latest/developerguide/mldsa.html)
* This will be addressed in v3.3.
2. For ML-KEM the key type has no recommendations. Historically it looks similar to C_DeriveKey, which has been very hard to use due to different implementations in different HSMs. For C_DeriveKey there is no least common functionality that a client can implement, but need to have HSM specific code depending on which HSM is used, this is not acceptable in a products supporting multiple HSMs. If possible it would be good to avoid this with ML-KEM by specifying a minimum set of functionality that need to be supported, for example like the example in section 5.18.8. I think that would make interoperability between real world implementations easier.
* This will be addressed in v3.3. 
  * We could improve the example, and maybe this should move some description to the usage guide.
3. Maybe more a comment, also comparing with the old C_DeriveKey. "the CKA_EXTRACTABLE set to the value of the input template with a default of CK_TRUE if not provided", is good imho. It may be noted that with C_DeriveKey FIPS supposedly does not allow CKA_EXTRACTABLE=true, if it's noted that certification schemes may put requirements on this field it makes it clear for implementors. I assume this will not be the case with the fields have defined values, i.e. CKA_ALWAYS_SENSITIVE, CKA_NEVER_EXTRACTABLE, CKA_LOCAL` 
* We do not plan to address this. We cannot address other standards or tokens having a more restrictive setting or configuration.

## GitHub Updates
* When we imported pages, we used a format that was common in between (WikiMedia) - a single error can throw off the rendering.  Simo is proposing to move it to Markdown. 
* Tim should have permissions to create projects now, will take a look.  Others should have access to the wiki. 



## PKCS#11 v3.3
* Mu support
  * Hamish is working on Issue #19.  Where do we put drafts? Ideally a PR against the markdown, but we can take them via PDF to reflector in interim. 
  * Dieter has a proposal that may change the numbering, probably want to get that in earlier.
  * Simo noted that in the Markdown, every section is a separate file.   Every "pound" ("hash") is an indentation. He can show you how to use . https://github.com/oasis-tcs/pkcs11/tree/master/working/doc/spec
* Simo is happy to run a tutorial to walk through markdown, pandoc, etc. Send Simo an email and he will set something up.
* Dieter has a [proposal](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=72890&wg_id=922ef643-1e10-4d65-a5ea-018dc7d3f0a4) that would update the flow of the document. Focus on 10-12 SHA sections, which are basically identical, except for the length and maybe the backing standard.
  * What about SHAKE, etc? Maybe, if they are ready. SHA2 and SHA3 are fairly distinct, but if we split them then we are back to what we currently have.  
  * General consensus is a good direction & improvement.  Dieter will rework for one section on HASH and one on HMAC.  there is already a section for HMAC with only 2 sentences, but not really any information.  
  * What about key generation, derivation?  Dieter would put key generation in HMAC. Derivation will go in the hash section.  Will try to get it done by the next meeting, or the one thereafter

## New Business



## Next Meeting
* Simo moved to set next meeting for July 16, 2025. Seconded: Jonathan. No objections, abstentions, or comments. Meeting date set.

## Call for Late Arrivals
* None.

## Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Dieter. Seconded: Hamish. No objections, abstentions, or comments. Meeting adjourned.
* Meeting Adjourned 1:58PM PT.
