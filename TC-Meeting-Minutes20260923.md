# Sept 23, 2026 Meeting Minutes

## Meeting commenced 1:08 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, Bob Relyea, Dieter Bong, Aaron Curley, John Gray, Richard Kettlewell, Joe Livingston, Michael Markowitz, Jonathan Schulze-Hewett, Simo Sorce

## Proposed agenda
* Roll call
* Review / approval of the agenda
* Approve Minutes (September 09, 2026)
* PKCS#11 v3.3
  * Consider adding official support for Chinese algorithms (SM2, SM3, SM4) for inclusion in PKCS#11 standard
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
* Moved: Richard, Seconded: John G.. No comments, objections, or abstentions. Agenda approved.

### Motion to approve Minutes
* Motion: That the minutes posted for [September 09 2026](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes20260910) be approved, with editorial corrections as noted.
* Moved: Hamish. Seconded: Dieter. No abstentions, objections or comments. Minutes approved.

### PKCS#11 v3.3
* Chinese ciphers: Consider
  * Bob would like the opinion of HSM vendors. Utimaco has supported them, as vendor defined mechanisms (SM2, SM3, SM4 only).  It may be better to have a standardized interface, vs vendor defined. There is some interest in this being standard.
  * Dieter is interested in picking this up, but it may be some time and may not make 3.3.  TC does not want to hold v3.3 for this, if it is done on time - sure. If you have a pressing interest, please feel free to pick up the ticket.

* In Review  
  * 
     
* In Progress
  * No updates or assignee not in attendance.
 

* To Do
 * TLS defines for TLS < 1.2 need a home. (https://github.com/oasis-tcs/pkcs11/issues/132) (Bob)
   * Removed from spec, but not added to historical mechanisms document. Feels we should move these as well as SSL3.
   * Simo noted that some are duplicates, 2 mechanism IDs for the same. TLS12 and TLS others - we got things duplicated, even the prose. They are duplicate names - both in headers. Remove the duplicate from the spec, but keep in the headers with a note. 
     * There is precedence - like a misspelling, in this case the IDs were kept the same. 
 * Update function return lists with missing return codes.
https://github.com/oasis-tcs/pkcs11/issues/131 (Simo will pick up)
   * Found with scanning. there are 2 values in one of the function blocks, but are not in the list of error codes.
   * Some are missing from their relevant functions, all related to OTP. Simo has implemented recently. 
     * John G noticed they were defined in 2.4 - something may have gotten lost, found in the return constant value section.
       * John G confirmed CKR_NEW_PIN_MODE is not in 3.2, but it was in 2.4 and it was defined there.  It isn't mentioned in 3.0 at all, but in 3.1and 3.2 it was back in 6.53.8.4 Return values...   So some inconsistencies through time...
       * Simo observed this text: Support for the CKM_SECURID mechanism extends the set of return values for C_Verify with the following values: · CKR_NEW_PIN_MODE: The supplied OTP was not accepted, and the library requests a new OTP computed using a new PIN. The new PIN is set through means out of scope for this document.
 · CKR_NEXT_OTP: The supplied OTP was correct but indicated a larger than normal drift in the token's internal state (e.g. clock, counter). To ensure this was not due to a temporary problem, the application should provide the next one-time password to the library for verification (it is in the RSA SECURID section in all cases)
 * Resolve 'dead' HSS code in the headers.
https://github.com/oasis-tcs/pkcs11/issues/135 (Bob)
   * We changed this from a parameter list to attributes on the key. Probably 3.1.  this looks like it was just leftover from an early draft.  General support for removing structure, as well as the typedef CK_ULONG at the top of the file.
 * Lots of missing typedef {ID} CK_PTR {ID}_PTR; https://github.com/oasis-tcs/pkcs11/issues/136
   * Richard will assign himself 



* (time pending/motivated TC member) Review non-prioritized issues
  * Add fingerprint-style attribute for reliable symmetric key material equivalence testing (with reduced collision probability)?
https://github.com/oasis-tcs/pkcs11/issues/138 (Aaron)
    * Aaron gave an overview of this proposal.  Proposal may help keep private keys better organized.
    * Aaron is interested in feedback, first time making a proposal. Would like feedback on general direction, concerns about crypto agility, and is his understanding of the current state accurate? 
    * Simo did something similar in OpenSSL so he would not be importing the same key multiple times
    * Thinking about future transitions. Definitely would not want to use SHA1, etc.  A few folks have done things to work around this problem.  Should it be mandatory? there may be situations people do not want to expose this attribute.  Further discussion required.

* Unclassified
  * 
     
### New Business
 * 

### Next Meeting
* Motion: Set next meeting for October 7, 2026, starting at 1PM PT.
* Moved: Hamish. Seconded: John G. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* Jonathan, Richard.

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Dieter. Seconded: John G. No objections, abstentions, or comments.
* Meeting Adjourned 2:02 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

