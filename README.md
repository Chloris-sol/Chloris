# Chloris 🌱

> Built under the Solana Student Hackathon 2025

[![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF?style=for-the-badge&logo=solana)](https://explorer.solana.com/address/EPXZw55QLASXbSQHsqbXQSPudkLh1ccPyJVZBcqDRATn?cluster=devnet)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Anchor](https://img.shields.io/badge/Anchor-v0.32-blueviolet?style=for-the-badge)](https://www.anchor-lang.com/)

---

## Quick Links

| Resource | Link |
|----------|------|
| **Pitch Video** | [Watch on YouTube](#) <!-- Replace with your video link --> |
| **Pitch Deck** | [View Presentation](#) <!-- Replace with your deck link --> |
| **Live Demo** | [app.chloris.finance](#) <!-- Replace with your website --> |
| **Program (Devnet)** | [`EPXZw55QLASXbSQHsqbXQSPudkLh1ccPyJVZBcqDRATn`](https://explorer.solana.com/address/EPXZw55QLASXbSQHsqbXQSPudkLh1ccPyJVZBcqDRATn?cluster=devnet) |
| **Whitepaper** | [Read Documentation](#) <!-- Replace with whitepaper link --> |

---

## Overview

**Chloris** is a revolutionary DeFi yield vault built on Solana that automatically allocates a portion of generated returns to carbon offset initiatives. Users earn competitive yields while contributing to environmental sustainability through automated NCT (Nature Carbon Tonne) token bridging to Polygon.

### Key Features

- **Competitive Yields**: 11% APY distributed to users
- **Automatic Carbon Offset**: 2% of yields fund NCT treasury for carbon credits
- **Solana Speed**: Fast, low-cost transactions on Solana blockchain
- **Epoch-Based Security**: Structured deposit/invest/claim cycles
- **Transparent Tracking**: On-chain carbon contribution tracking per user
- **Beautiful UX**: Modern, responsive frontend with real-time updates


## Environmental Impact

Every transaction in Chloris contributes to real-world carbon offsetting:

- **NCT Treasury**: Accumulates 2% of all yields
- **Bridging to Polygon**: NCT tokens bridged for carbon credit purchases
- **User Tracking**: Each user can see their total NCT contribution
- **Transparency**: All transactions on-chain and verifiable

### Carbon Offset Math

```
User Deposit: 100 SOL
Epoch APY: 14%
Total Yield: 14 SOL

Distribution:
├─ User Receives: 11 SOL (11%)
├─ NCT Treasury: 2 SOL (2%) → Carbon Credits
└─ Platform: 1 SOL (1%) → Operations
```
---

## How It Works

### The Green Vault Cycle

```
┌─────────────────┐
│  DEPOSIT PHASE  │  Users deposit SOL
│   (Open Entry)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ INVESTING PHASE │  Deposits locked
│ (Yield Generation)│  Simulated staking
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ CLAIMING PHASE  │  Users claim principal + APY
│  (Withdrawals)  │  Carbon offset distributed
└────────┬────────┘
         │
         └──────────────► New Epoch Begins
```

### Yield Distribution (14% Total APY)

| Recipient | Allocation | Purpose |
|-----------|-----------|---------|
| **Users** | 11% | Proportional returns to depositors |
| **NCT Treasury** | 2% | Carbon offset bridging to Polygon |
| **Platform** | 1% | Operational fees & maintenance |

---

## Technical Architecture

### Smart Contract (Solana Program)

Built with **Anchor Framework v0.32** using Rust.

#### Core Components

```rust
chloris-sol/
├── state/
│   ├── global.rs        // Vault-wide state & configuration
│   └── user.rs          // Individual user deposit tracking
├── instructions/
│   ├── admin/           // Epoch management (start/end/new)
│   └── user/            // User operations (deposit/claim)
├── constants.rs         // Yield distribution constants
└── errors.rs            // Custom error types
```

#### Program Derived Addresses (PDAs)

| PDA | Seeds | Purpose |
|-----|-------|---------|
| **GlobalState** | `["global"]` | Vault configuration & epoch state |
| **Vault** | `["vault"]` | SOL custody account |
| **UserState** | `["user", user_pubkey]` | Per-user deposit & claim tracking |

#### Security Features

- **Admin-Only Controls**: Critical operations restricted to admin wallet
- **Phase-Based Access**: Users can only deposit/claim in appropriate phases
- **Overflow Protection**: Checked arithmetic prevents underflow/overflow
- **PDA Verification**: All PDAs validated with seeds and bumps
- **Minimum Balance Protection**: Vault maintains rent-exempt balance

### Frontend Application

Modern **React 19 + TypeScript** application with beautiful UI/UX.

#### Tech Stack

- **React 19** - Latest React features
- **TypeScript** - Type-safe development
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first styling
- **Framer Motion** - Smooth animations
- **Solana Web3.js** - Blockchain interaction
- **Wallet Adapter** - Multi-wallet support

#### Features

- **Dashboard**: User deposits, yields, and claiming interface
- **Admin Panel**: Epoch management and protocol controls
- **Real-time Updates**: Live vault statistics and phase indicators
- **Responsive Design**: Works seamlessly on desktop and mobile
- **Wallet Integration**: Support for Phantom, Solflare, and more


---

## Usage Guide

### For Users

1. **Connect Wallet**: Click "Connect Wallet" and select your Solana wallet
2. **Deposit SOL**: During deposit phase, specify amount and confirm transaction
3. **Wait for Epoch**: Monitor the epoch progression (Deposit → Investing → Claiming)
4. **Claim Rewards**: During claiming phase, withdraw your principal + APY
5. **Track Impact**: View your NCT contribution to carbon offsets

### For Admins

1. **Initialize Protocol**: One-time setup with treasury addresses
2. **Start Epoch**: Lock deposits and begin investing phase
3. **End Epoch**: Pay yield and distribute to treasuries (generates 11-15% APY)
4. **New Epoch**: Reset vault for next cycle

---

## Getting Started

### Prerequisites

```bash
# Required
- Node.js v18+
- Rust 1.75+
- Solana CLI 1.18+
- Anchor CLI 0.32+
- Yarn or npm
```

### Installation

#### Clone the Repository

```bash
git clone https://github.com/yourusername/chloris.git
cd chloris
```

#### Install Smart Contract Dependencies

```bash
cd solana-smart-contract
yarn install
anchor build
```

#### Install Frontend Dependencies

```bash
cd ../main-app/chloris-frontend
yarn install
```

### Development

#### Run Local Validator

```bash
# Terminal 1
solana-test-validator
```

#### Deploy Smart Contract

```bash
# Terminal 2
cd solana-smart-contract
anchor deploy --provider.cluster localnet
```

#### Start Frontend

```bash
# Terminal 3
cd main-app/chloris-frontend
yarn dev
```

Visit `http://localhost:5173`

---

## Testing

Run comprehensive test suite:

```bash
cd solana-smart-contract
anchor test
```

Tests cover:
- Protocol initialization
- User deposits and withdrawals
- Epoch transitions
- Yield distribution
- Multi-user scenarios
- Edge cases and error handling

---

## Project Structure

```
Chloris/
├── solana-smart-contract/          # Anchor Solana Program
│   ├── programs/
│   │   └── chloris-sol/
│   │       └── src/                # Smart contract source
│   ├── tests/                      # Integration tests
│   ├── migrations/                 # Deployment scripts
│   └── Anchor.toml                 # Anchor configuration
│
└── main-app/
    └── chloris-frontend/           # React Frontend
        ├── src/
        │   ├── pages/              # Dashboard & Admin pages
        │   ├── components/         # Reusable UI components
        │   ├── solana/             # Web3 integration
        │   │   ├── hooks/          # Custom React hooks
        │   │   ├── idl/            # Program IDL
        │   │   └── types/          # TypeScript types
        │   └── assets/             # Images & static files
        └── vite.config.ts          # Vite configuration
```

---

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License


## Team

Built by the Chloris team for a sustainable DeFi future.

- **Olaniran Samad Babatunde** - [@web3_synergy](https://x.com/web3_synergy)
- **Grant Eke** - [@thesquarebob](https://x.com/thesquarebob)
- **Yatharth Singh Panwar** - [@yatharthpnwr](https://x.com/yatharthpnwr)
- **Aakash Jaiswal** - [@Aakash_jais03](https://x.com/Aakash_jais03)
- **Dharmin Nagar** - [@dharminnagar](https://x.com/dharminnagar)

## Acknowledgments

- [Solana Foundation](https://solana.com/) - For the amazing blockchain infrastructure
- [Anchor Framework](https://www.anchor-lang.com/) - Making Solana development accessible
- [Nature Carbon Tonne](https://www.toucan.earth/) - For carbon offset infrastructure
- The Solana developer community

---

<div align="center">

**Growing yields, healing the planet**

Made on Solana

[Website](#)

</div>
