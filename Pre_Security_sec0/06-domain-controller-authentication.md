# Domain Controller Authentication

In a Windows domain, account credentials are stored on the **Domain Controller (DC)**. When someone signs in to a service with a domain account, the DC is what confirms their identity.

| Protocol | Status |
|----------|--------|
| **Kerberos** | Default in modern Windows domains |
| **NetNTLM** | Old protocol, kept for compatibility. Often still enabled |

## Kerberos

Kerberos uses **tickets**: proof that you have already authenticated, so your password is not sent to every service.

| Term | Meaning |
|------|---------|
| **KDC** | Key Distribution Center, the service on the DC that issues tickets |
| **TGT** | Ticket Granting Ticket, used to request other tickets |
| **TGS** | Ticket Granting Service ticket, valid for one specific service |
| **SPN** | Service Principal Name, identifies the service and server |

```mermaid
sequenceDiagram
    participant C as Client
    participant K as KDC (Domain Controller)
    participant S as Service
    C->>K: 1. Username + encrypted timestamp
    K->>C: 2. TGT + Session Key
    C->>K: 3. TGT + SPN + encrypted timestamp
    K->>C: 4. TGS + Service Session Key
    C->>S: 5. TGS + encrypted timestamp
```

1. **Ask for a TGT.** The client encrypts a timestamp with a key made from the user's password and sends it with the username.
2. **Receive the TGT.** The TGT is encrypted with the `krbtgt` account's hash, so the user cannot read it. It holds a copy of the Session Key, so the KDC does not need to store it.
3. **Ask for a service ticket.** The client sends the TGT, the SPN and a new timestamp encrypted with the Session Key.
4. **Receive the TGS.** It is encrypted with a key from the service account's password hash and holds a copy of the Service Session Key.
5. **Access the service.** The service decrypts the TGS with its own key and checks the Service Session Key.

## NetNTLM

NetNTLM uses **challenge and response**. The password and its hash are not sent over the network.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Domain Controller
    C->>S: 1. Authentication request
    S->>C: 2. Random challenge
    C->>S: 3. Response (NTLM hash + challenge)
    S->>D: 4. Challenge + response
    D->>S: 5. Allow or deny
    S->>C: 6. Result
```

The DC calculates the expected response itself and compares it with the client's. If they match, access is granted.

> **Local accounts:** the server checks the response itself using the hash stored in its own SAM database, without contacting the DC.
