# Ethereum-Voting

A decentralized voting application built on the Ethereum blockchain. Each voter is assigned a unique wallet hash; once a vote is cast the hash cannot vote again, guaranteeing one-vote-per-identity through immutable on-chain state.

## Overview

- Smart contracts written in Solidity, deployed via Truffle to a local Ganache blockchain.
- MetaMask integration for switching between voter accounts.
- Test suite written with Chai + Mocha for contract correctness.
- Frontend served by `lite-server`, interacts with contracts through Web3.js.

## Features

- One-vote-per-address enforced on-chain
- Real-time vote count per candidate
- MetaMask wallet integration
- Gas-paid transactions on local Ganache network
- Full Mocha/Chai test coverage of voting contract

## Tech Stack

- **Smart Contracts:** Solidity
- **Dev Environment:** Truffle, Ganache
- **Wallet:** MetaMask
- **Frontend:** HTML, CSS, Bootstrap, JavaScript
- **Server:** Node.js, lite-server
- **Testing:** Chai, Mocha

## Project Structure

```
Ethereum-Voting/
├── contracts/         # Solidity smart contracts
├── migrations/        # Truffle deployment scripts
├── test/              # Mocha/Chai test suite
├── src/               # Frontend (HTML/JS/CSS)
├── build/             # Compiled contract artefacts
├── truffle-config.js  # Truffle network config
├── bs-config.json     # lite-server config
└── package.json
```

## Setup

Prerequisites: Node.js, Truffle (`npm i -g truffle`), Ganache, MetaMask browser extension.

```bash
git clone https://github.com/WorkRabdeepSinghKharbanda/Ethereum-Voting.git
cd Ethereum-Voting
npm install
```

1. Start Ganache (local blockchain on port 7545).
2. Compile + migrate contracts:
   ```bash
   truffle compile
   truffle migrate
   ```
3. Run tests:
   ```bash
   truffle test
   ```
4. Start frontend:
   ```bash
   npm run dev
   ```
5. Connect MetaMask to the Ganache RPC and import a Ganache account using its private key.

## Screenshots

### Architecture
| Traditional | Blockchain-based |
|-------------|------------------|
| ![](Images/Structure1.png) | ![](Images/Structure2.png) |

### Tooling
| MetaMask | Ganache |
|----------|---------|
| ![](Images/metamask.png) | ![](Images/ganache.png) |

### Frontend
| Main | Wallet Prompt | Loading | Vote Counted |
|------|---------------|---------|--------------|
| ![](Images/final1.png) | ![](Images/final2.png) | ![](Images/final3.png) | ![](Images/final4.png) |

## License

MIT
