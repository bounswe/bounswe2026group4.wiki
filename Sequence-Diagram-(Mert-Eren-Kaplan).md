<img width="533" height="589" alt="image" src="https://github.com/user-attachments/assets/491138f6-2e72-4f4f-836d-2335afdb5f1f" />

## Scope
This diagram models the happy path and primary alternative flows of the **Login / Logout** use case. It covers the interaction from the moment a user submits login credentials until authentication succeeds or fails, and from the moment the authenticated user requests logout until the session is terminated.

## Assumptions
- The `db:UserDB` lifeline represents the persistence layer as an abstraction, similar to the registration sequence diagram.
- Login is only available for users who have already completed registration.
- Email verification is required before login is permitted, consistent with the `isVerified` attribute in the `User` class and the separate **Verify Email** use case.
- Password verification is represented as an internal self-call on `u:User` for clarity; cryptographic details such as hashing and comparison are abstracted away.
- Session cleanup during logout is shown as an internal self-call (`clearActiveSession()`) because session/token management is not explicitly modeled as a separate class in the class diagram.

## Intentionally Left Out
- Infrastructure failures such as database timeouts, server errors, or session-store failures are not modeled.
- Forgot password / reset password is a separate use case and is outside the scope of this diagram.
- Account lockout, brute-force protection, multi-factor authentication, and remember-me functionality are intentionally omitted.
- Detailed token/session implementation is abstracted, since the class diagram does not include a dedicated authentication/session manager.