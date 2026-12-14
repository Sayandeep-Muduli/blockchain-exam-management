 Secure Examination Paper Management System (SEPMS)

A browser-based prototype demonstrating secure examination-paper workflows through blockchain-inspired ledger operations, role-based permissions, cryptographic integrity checks, and simulated Public Key Infrastructure (PKI) processes.

Overview

The prototype models the lifecycle of confidential examination papers and the identities that interact with them. It provides a visual interface for paper operations, ledger activity, audit information, security checks, and identity/certificate management.

 Main Modules

- **Paper Lifecycle:** Demonstrates paper upload, updates, review/approval states, and related lifecycle operations.
- **Consensus Ledger:** Displays simulated transaction and ledger activity.
- **Immutable Audit Trail:** Presents recorded actions and integrity-oriented audit information.
- **Security & PKI Tests:** Provides demonstrations of cryptographic and authorization checks.
- **PKI & Roles Directory:** Shows identity records, roles, and certificate-related operations.

 Security Concepts Demonstrated

- SHA-256 hashing for integrity-oriented operations.
- Encryption-related workflow demonstrations.
- Digital identity and certificate-style records.
- Role-based access-control checks.
- Signed-operation and audit-trail concepts.
- Simulated certificate revocation and renewal workflows.

 Technology

- HTML
- CSS
- JavaScript
- Browser-based cryptographic APIs / custom demonstration logic

 Run Locally

This version is a standalone HTML prototype.

1. Clone or download the repository.
2. Open `sepms.html` in a modern browser.
3. Use the interface's demo identities and sample workflows to explore the modules.

For a more consistent local experience, serve the folder with a simple local HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/sepms.html`.

Important Implementation Scope

The supplied implementation is a client-side demonstration. Its ledger and network behaviour are simulated in the browser; it should **not** be described as a deployed Hyperledger Fabric network or a production examination-paper platform unless a separate, working Fabric backend and deployment configuration are added.

The prototype is not suitable for storing real examination papers, real credentials, or private keys. Before making the repository public, remove any demo secrets or hardcoded key-like values and verify that all sample credentials are fictitious.

 Future Improvements

- Integrate a real permissioned blockchain backend.
- Move identity, key management, and authorization to a secure backend.
- Add secure file storage and audited access controls.
- Add automated tests for lifecycle transitions and authorization rules.
- Conduct a security review before any real-world use.

 Contributors

Collaborative academic project. This repository describes the browser-based prototype supplied for the project.
