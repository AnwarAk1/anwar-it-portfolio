# Generic Payment API Sequence

```mermaid
sequenceDiagram
    participant Client
    participant Backend
    participant Provider as External Payment Provider
    participant DB as Transaction Database

    Client->>Backend: Submit transaction request
    Backend->>DB: Create transaction record
    Backend->>Provider: Send authenticated API request
    Provider-->>Backend: Response / status
    Backend->>DB: Update transaction state
    Backend-->>Client: Return current transaction status
```

## Important Design Considerations
- Use secure secret storage; never commit credentials, certificates, or private keys.
- Validate request data and provider responses.
- Use unique transaction references and provider-supported idempotency mechanisms.
- Distinguish timeout, pending, failed, and successful states.
- Avoid blind retries for financial operations.
- Keep logs useful for troubleshooting while masking sensitive data.
- Use mock data in public examples.
