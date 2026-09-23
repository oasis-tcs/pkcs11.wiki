# Sept 23, 2026 Meeting Minutes

## Meeting commenced 1:0 PM PT
* Roll call taken by Valerie Fenwick, quorum achieved.
* Valerie Fenwick took minutes.

## Attendance
* Valerie Fenwick, 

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
  * 
 

* To Do
 * TLS defines for TLS < 1.2 need a home. (https://github.com/oasis-tcs/pkcs11/issues/132) (Bob)
   * Removed from spec, but not added to historical mechanisms document. Feels we should move these as well as SSL3.
   * Simo noted that some are duplicates, 2 mechanism IDs for the same. TLS12 and TLS others - we got things duplicated, even the prose. They are duplicate names - both in headers. Remove the duplicate from the spec, but keep in the headers with a note. 
     * There is precedence - like a misspelling, in this case the IDs were kept the same. 
 * Update function return lists with missing return codes.
https://github.com/oasis-tcs/pkcs11/issues/131 (Simo will pick up)
   * Found with scanning. there are 2 values in one of the function blocks, but are not in the list of error codes.
   * Some are missing from their relevant functions, all related to OTP. Simo has implemented recently. 


* (time pending/motivated TC member) Review non-prioritized issues
  * 

* Unclassified
  * 
     
### New Business
 * 

### Next Meeting
* Motion: Set next meeting for , 2026, starting at 1PM PT.
* Moved:. Seconded:. No objections, abstentions, or comments. Meeting date set.

### Call for Late Arrivals
* None

### Motion to Adjourn
* Motion: That the meeting be adjourned.
* Moved: Simo. Seconded: John G. No objections, abstentions, or comments.
* Meeting Adjourned 1:56 PM PT.

### Quick Links
* [Main Meeting Minutes Page](https://github.com/oasis-tcs/pkcs11/wiki/TC-Meeting-Minutes)
* [Main PKCS11 Wiki Page](https://github.com/oasis-tcs/pkcs11/wiki)

