## Access Token access scheme for third party OAuth (Google)

```mermaid
sequenceDiagram
    participant U as User
 
    participant F as Front-end
       participant A as Auth Service
    participant G as Google OAuth

    U ->> F: Login
    F ->> A: Login Request
    A ->> F: Consent Screen
    A ->> G: Exchange Access Token
    G ->> A: Access Token & Refresh Token
    A -> A: Store Refresh Token
    U ->> F: Access User's Google Resource
    F ->> A: Request
    A ->> G: Use stored Refresh Token to get AT
    G --> A: AT
    Note over A: Give the AT to other service to access <br> Google's resource on behalf of user
     
  ```