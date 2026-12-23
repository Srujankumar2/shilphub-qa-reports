# Requirements Traceability Matrix

| Requirement ID | Domain | Module | Description |
|---|---|---|---|
| `REQ-AUTH-01` | Backend/Web/Mobile | Auth | Password auth, JWT expiry, refresh token, logout session clearing |
| `REQ-RBAC-01` | Backend/Security/Web | Roles | 4 public roles + restricted super_admin; suspended account restriction |
| `REQ-MOD-01` | Backend/Web/Mobile | Workers | Worker discovery, profile, nearby geo RPC |
| `REQ-MOD-02` | Backend/Web/Mobile | Jobs | Job listing, posting, worker applications |
| `REQ-MOD-03` | Backend/Web/Mobile | Materials | Material catalog, stock, pricing, image upload |
| `REQ-MOD-04` | Backend/Web/Mobile | Suppliers | Supplier safe profile discovery & verification |
| `REQ-MOD-05` | Backend/Web/Mobile | Equipment | Equipment catalog, availability, image upload |
| `REQ-MOD-06` | Backend/Web/Mobile | Rentals | Equipment rental lifecycle & overlap concurrency protection |
| `REQ-MOD-07` | Backend/Web/Mobile | Orders | Material order lifecycle & atomic stock deduction/restoration |
| `REQ-MOD-08` | Backend/Web/Mobile | Chat | Direct user-to-user messaging privacy & deduplication |
| `REQ-AI-01` | Backend/Web/Mobile | AI Matching | Explainable rule-based Worker-Job Matching |
| `REQ-AI-02` | Backend/Web/Mobile | AI Materials | Explainable rule-based Material & Supplier Recommendation |
| `REQ-SEC-01` | Security | RLS & Grants | Anonymous restrictions, private columns, IDOR & audit_logs protection |
| `REQ-SEC-02` | Security | Storage | Bucket MIME/size limits, folder ownership, no public listing |
| `REQ-DIST-01` | Web | Distribution | Official /download page, public APK checksums & permanent QR code |
| `REQ-PERF-01` | Performance | Latency | Smoke-level k6 & HTTP latency/error-rate baselines on staging |
| `REQ-ROUTE-01` | Backend/Security | Routing | Authenticated calculate-route Edge Function & rate limit |
