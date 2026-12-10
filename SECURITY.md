# Security

papertrade-yield is an unofficial, read-mostly dashboard. It never holds a private key, never signs, and never sends funds. The user's own wallet signs every Stake, Unstake, Claim and Distribute intent.

## Reporting a vulnerability

Open a private advisory: https://github.com/nirholas/papertrade-yield/security/advisories/new

Please do not file public issues for vulnerabilities. Expect an acknowledgement within a few days.

## Scope

- Pages Functions in `site/functions` (`/api/staking`, `/api/staking/claims`, `/api/staking/wallet`, `/api/papertrade/*`, `/openapi.json`).
- The browser app in `site/app.ts`.
- Anything that could make the app sign, or ask a wallet to sign, something other than what the confirmation dialog shows.

Out of scope: the Papertrade protocol and relayer themselves (report those to Papertrade), and loss of funds from trading at high leverage.

## Design notes

- The proxy forwards only public GET reads and the POST routes that carry already-signed intents.
- On-chain and API strings are escaped before rendering. Wallet names and icons from EIP-6963 are rendered with `textContent` and a `data:image` allowlist.
- Content-Security-Policy is `default-src 'self'` with `connect-src 'self'`; the one extra `style-src` hash covers the stylesheet lightweight-charts injects.
- `npm run verify:signing` uses a freshly generated throwaway key and the live relayer must refuse it.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| EVM keys | EVM accounts and transactions are signed with secp256k1 ECDSA. | Quantum-vulnerable, on the same IR 8547 dates as ECDSA. Only an Ethereum protocol change (for example account abstraction with a post-quantum verifier) can move account keys. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
