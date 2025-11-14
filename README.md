# StackFi - Decentralized Lending Protocol

A secure, transparent decentralized finance (DeFi) lending and borrowing protocol built on the Stacks blockchain using Clarity smart contracts.

## Overview

StackFi enables users to:
- **Deposit STX** into a lending pool and earn interest
- **Borrow STX** by locking collateral (requires 150% collateralization)
- **Repay loans** with 5% interest to retrieve collateral
- **Liquidate** under-collateralized positions to protect lenders
- **Withdraw deposits** from the lending pool

## Features

### Core Functionality

| Feature | Description |
|---------|-------------|
| **Deposits** | Lenders deposit STX to earn from borrower interest payments |
| **Borrowing** | Borrowers lock collateral to borrow up to 66% of collateral value |
| **Repayment** | Borrowers repay loans with 5% simple interest to recover collateral |
| **Liquidation** | Protocol liquidates loans below 150% collateral ratio to protect lenders |
| **Withdrawals** | Lenders withdraw their deposits plus accrued interest |

### Safety Mechanisms

- **Collateral Requirement**: 150% collateral ratio enforced at borrow time
- **Liquidation Protection**: Prevents under-collateralized loans from defaulting
- **Atomic Transfers**: All state changes wrapped in transaction guards
- **Access Control**: All operations validated against transaction sender

## Constants

```clarity
COLLATERAL_RATIO = 150    ;; Maintain 150% collateral
INTEREST_RATE = 5         ;; 5% simple interest per repayment
