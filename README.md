# Private Space

**An experimental browser-based personal workspace for private notes, messages and voice notes.**

## Overview

Private Space explores local browser storage and browser-native cryptographic primitives in a standalone HTML application.

## Implementation

- Single-page HTML, CSS and JavaScript
- Browser local storage
- Web Crypto API usage, including PBKDF2 and AES-GCM
- Interface for messages and voice notes

## Run locally

Serve the repository with a local web server:

```bash
python -m http.server 8080
```

Open http://localhost:8080 in a modern browser. Browser APIs may require a secure context; localhost is generally supported for development.

## Security status

This is an experiment, not an audited password manager or production-grade secure vault. Using cryptographic primitives alone does not establish that the overall application is secure. Browser storage can be cleared or accessed in some threat scenarios. Do not use this project for sensitive or irreplaceable data without independent security review and appropriate backups.

See [security notes](SECURITY.md).

## Roadmap

- [ ] Document the threat model
- [ ] Review key derivation, nonce handling and storage boundaries
- [ ] Add browser compatibility and security tests
- [ ] Document backup and recovery behavior
- [ ] Separate scripts and styles after verifying behavior

Maintained by [Atharv Mane](https://github.com/Atharv1221).
