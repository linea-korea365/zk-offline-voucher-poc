# Linea Offline Unit-Voucher Settlement (PoC)

> **Experimental Proof of Concept (PoC) Disclaimer**  
> The smart contracts, multi-hop voucher chain specifications, BLE/NFC chunked transport protocol, and local limit state machine in this repository are **experimental reference implementations built for architectural validation and research**.  
> This codebase has **not** undergone a formal security audit and is **not production-ready**. Do not deploy with real user funds without comprehensive formal verification, hardware-backed key/state protection, economic stress-testing, and independent security audits.

An experimental offline-to-online payment and settlement prototype built for **Linea (zkEVM)**—combining fixed-denomination unit tokens (`10`, `100`, `1,000`, `10,000`), **multi-hop offline voucher chains (`A -> B -> C`)**, **collateral-backed slashing against double-signing and split over-spending**, and **resilient BLE/NFC chunked transfer**.

## Why This Project?

Blockchain-based payments face two persistent real-world bottlenecks:

1. **Immediate Failure When Connectivity Drops:** When internet or cellular coverage disappears—in subways, flights, remote venues, or disaster zones—on-chain transaction propagation halts and payments fail.
2. **Offline Double-Spending in Account-Based Models:** Unlike physical cash, account-based smart contract ledgers cannot synchronously deduct balances while offline. Allowing users to sign and forward offline payment claims introduces the core risk of double-signing or over-spending the same unit across multiple recipients.

This project explores a hybrid defense model:
* **Cash-like Denominations:** Fixed unit tokens (`10`, `100`, `1,000`, `10,000`) simplify offline accounting and partial forwarding.
* **Multi-Hop Offline Continuity (`A -> B -> C`):** An intermediate recipient (`B`) can forward received value to `C` while still offline by linking `hopIndex` and `prevVoucherHash`.
* **Ex-Ante Local Restraint + Ex-Post Economic Deterrence:** A local `Available -> Reserved -> Committed` limit state machine reduces duplicate transfers on the client, while on-chain security deposits (`bondBalance`) deter malicious double-signing and split over-spending via cryptographic slashing.

## Repository Structure

```text
.
├── contracts/          # Solidity contracts for multi-hop settlement & batch slashing
├── protocol/           # Voucher bundle schema & BLE/NFC chunk frame specs
├── client/             # Local limit (Reserved) state machine logic
├── docs/               # Threat model & PoC limitations
├── .gitignore
├── LICENSE
└── README.md
```

## Security & Contributing

* Never commit private keys, `.env` files, keystores, or live RPC credentials.
* Issues, threat-model critiques, and pull requests are welcome.

## License

Released under the [MIT License](./LICENSE) for educational and experimental purposes.# zk-offline-voucher-poc
Experimental PoC for multi-hop (A→B→C) offline unit-voucher transfers, collateral slashing, and BLE/NFC chunk settlement on Linea.
