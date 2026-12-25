# Privacy Policy — Sophian

*Last updated: December 25, 2026*

Sophian is a private, single-user, self-hosted personal finance application operated solely for its owner's personal use. It is not offered to the public.

## Data accessed

When optional bank sync is enabled through [Enable Banking](https://enablebanking.com), Sophian requests read-only access to booked transactions from bank accounts explicitly linked by the owner.

## How data is handled and stored

- **On the self-hosted relay server:** Only connection metadata is stored (bank session identifier, consent expiration date, poll timestamps, local Account ID mappings, and the Vault's public sealing key). Account names, IBANs, balances, and transaction details are not stored in plaintext. Fetched transactions are held briefly in memory only while being sealed to the Vault's X25519 public key before being placed in the relay inbox.
- **On the owner's devices:** Sealed payloads are decrypted locally on the owner's device, imported into the encrypted local Vault, and acknowledged for deletion from the relay inbox.
- **No third-party sharing:** No personal or financial data is sold, shared, or used for advertising, profiling, or analytics.

## Retention and revocation

The owner can revoke bank access at any time directly through the bank's app or online banking interface, or disable bank sync on the self-hosted server (`SOPHIAN_BANK_SYNC=off`).

## Contact

For questions or data-protection matters: `andrei.ianauu@gmail.com`.
