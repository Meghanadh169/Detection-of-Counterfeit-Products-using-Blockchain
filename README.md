# Detection of Counterfeit Products using Blockchain

## Overview

Counterfeit products have become a major challenge in modern supply chains, affecting manufacturers, retailers, and consumers. This project provides a blockchain-based solution to verify product authenticity by maintaining an immutable record of every product transaction throughout the supply chain.

Using Ethereum smart contracts, QR codes, and decentralized technology, the system enables manufacturers, suppliers, retailers, and customers to securely track and verify products, reducing the risk of counterfeit goods entering the market.

---

## Features

- Product Registration by Manufacturer
- Unique QR Code Generation
- Blockchain-Based Product Tracking
- Immutable Transaction History
- Supplier & Retailer Verification
- Customer Product Authentication
- One-Time Product Verification
- Transparent Supply Chain
- Tamper-Proof Records
- Decentralized Smart Contracts

---

## Technology Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript
- Bootstrap

### Blockchain
- Ethereum
- Solidity
- Smart Contracts
- Web3.js
- MetaMask

### Development Tools
- Ganache
- Truffle Framework
- Node.js
- npm

---

## System Architecture

```
Manufacturer
      │
      ▼
Register Product
      │
      ▼
Generate QR Code
      │
      ▼
Ethereum Blockchain
      │
      ▼
Supplier Updates
      │
      ▼
Retailer Updates
      │
      ▼
Customer Scans QR Code
      │
      ▼
Verify Product Authenticity
```

---

## Workflow

### Manufacturer

- Registers product details
- Generates a unique QR Code
- Stores product information on the blockchain

### Supplier

- Scans the QR Code
- Updates shipment information
- Records ownership transfer

### Retailer

- Receives the product
- Updates delivery information
- Makes the product available for sale

### Customer

- Scans the QR Code
- Retrieves blockchain data
- Verifies whether the product is genuine or counterfeit

---

## Smart Contract Functions

- Register Product
- Transfer Ownership
- Update Product Status
- Verify Product
- Retrieve Product History

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/DetectionofCounterfeitProductsusingBlockchain.git
```

### Navigate to Project

```bash
cd DetectionofCounterfeitProductsusingBlockchain
```

### Install Dependencies

```bash
npm install
```

### Start Ganache

Run Ganache and ensure it is running on:

```
http://127.0.0.1:7545
```

### Deploy Smart Contract

```bash
truffle compile
truffle migrate
```

### Start React Application

```bash
npm start
```

---

## Project Structure

```
DetectionofCounterfeitProductsusingBlockchain/

│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── contracts/
│   ├── ProductVerification.sol
│
├── migrations/
│
├── test/
│
├── truffle-config.js
│
├── package.json
│
└── README.md
```

---

## Advantages

- Prevents counterfeit products
- Improves customer trust
- Transparent supply chain
- Secure product verification
- Immutable transaction records
- Decentralized architecture
- Real-time product tracking

---

## Future Enhancements

- Mobile Application
- IPFS Integration
- Multi-Blockchain Support
- AI-Based Counterfeit Detection
- NFC-Based Product Authentication
- Cloud Deployment
- QR Code Encryption
- Analytics Dashboard

---

## Screenshots

Add screenshots of:

- Home Page
- Manufacturer Dashboard
- Product Registration
- QR Code Generation
- Product Verification
- Blockchain Transaction
- Customer Verification Page

---

## Contributors

**Ruthala Meghanadh**

B.Tech Computer Science

Bapatla Engineering College

---

## License

This project is developed for academic and educational purposes.

---

## Acknowledgements

- Ethereum
- Solidity
- Truffle Suite
- Ganache
- React.js
- MetaMask
- Web3.js

---

## Keywords

Blockchain • Ethereum • Solidity • React • Web3.js • Smart Contracts • Counterfeit Detection • Supply Chain • QR Code • Product Authentication • Decentralized Application • DApp
