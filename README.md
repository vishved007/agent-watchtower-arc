# Agent Watchtower - USDC commitments on Arc

Read-only Arc testnet USDC monitor for agent operators: native gas headroom vs ERC-20 commitments and spender allowance. No custody, no signing, no settlement.

## What it does

Helps agent operators review, on a read-only basis:

- native gas headroom on Arc testnet;
- ERC-20 USDC commitments measured against that headroom; and
- spender allowance.

It does not take custody, sign transactions, or perform settlement.

## Status

- Standalone prototype, built with AI assistance.
- 12 local tests pass.
- Arc testnet public read checked at block 77939141.
- Synthetic scenarios are labelled as synthetic.
- No users, revenue, or settlement is claimed.
- Does not use Circle Wallets or an authenticated API.

## Roadmap

Milestones in the $10,000 USDC Circle grant proposal:

1. Commitments file
2. Settlement reconciliation
3. Operator runbook
