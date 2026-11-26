# F-06: Cross-Site Request Forgery (CSRF) — Token Not Tied to User Session

## Summary
The email change endpoint validates the presence and format of an anti-CSRF token, but fails to bind the token to the authenticated user's session. An attacker can supply a valid token from their own session inside a forged cross-origin request to change a victim's email address.

## Solution Idea & Verification
1. Capture the email change request in **Burp Suite** while logged in with a test account and note the anti-CSRF token format.
2. Generate a CSRF PoC (`Engagement tools > Generate CSRF PoC`) using a valid token obtained from another session and host it on the Exploit Server.
3. Deliver the PoC to trigger the unauthorized email update, then capture the **Lab Solved** confirmation screenshot in this repository.

## Impact
An attacker who tricks a victim into visiting a malicious page can modify sensitive account details (such as the email address) on the victim's behalf without their consent.

## Remediation
* Bind each anti-CSRF token cryptographically or server-side to the specific active user session, and reject requests with missing, mismatched, or session-unrelated tokens.
* Pair state-changing requests with `SameSite=Lax` or `SameSite=Strict` cookie attributes where appropriate.
*<img width="1920" height="1080" alt="Screenshot 2026-11-26 212356" src="https://github.com/user-attachments/assets/4400cb8b-ff5c-4495-8b2b-c95397429716" />
