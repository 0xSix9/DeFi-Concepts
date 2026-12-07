# DeFi-Concepts

A structured knowledge base of Decentralized Finance (DeFi), covering concepts, protocols, mechanisms, architecture, and security.

The goal of this repository is to build a clear, progressively organized reference for understanding how DeFi systems work — from their financial primitives to protocol design and security considerations.

## Concept Categories

DeFi concepts are organized by where their core logic primarily executes:

### 01. On-chain
Concepts whose core mechanisms and state transitions are implemented and executed by blockchain protocols and smart contracts.

- [On-chain Concepts — Overview](./01-on-chain/README.md)
- [Lending & Borrowing](./01-on-chain/01-lending-and-borrowing/README.md)
- [Flash Loans](./01-on-chain/01-lending-and-borrowing/01-flash-loans/README.md) — atomic liquidity, callbacks, repayment, use cases, and security.

### 02. Off-chain
Concepts whose primary logic runs outside the blockchain, such as independent services, bots, and transaction-planning systems.

- [Off-chain Concepts — Overview](./02-off-chain/README.md)

### 03. Hybrid
Systems that require essential on-chain and off-chain components to work together.

- [Hybrid Concepts — Overview](./03-hybrid/README.md)

## Repository Structure

```text
DeFi-Concepts/
├── 01-on-chain/
│   ├── README.md
│   └── 01-lending-and-borrowing/
│       ├── README.md
│       └── 01-flash-loans/
│           ├── README.md
│           └── flash-loan-lifecycle.svg
├── 02-off-chain/
│   └── README.md
└── 03-hybrid/
    └── README.md
```

## Learning Approach

Each concept aims to explain:

- What it is and why it exists.
- The core mental model and prerequisites.
- How it works, step by step.
- The contracts, components, and architecture involved.
- Real-world use cases and practical examples.
- Limitations, trade-offs, and security considerations.
- Further reading and references.

This repository is an educational knowledge base. Protocol parameters and implementations can change, so always verify current documentation and deployed contract settings before relying on them.

---

More topics will be added as they are studied.
