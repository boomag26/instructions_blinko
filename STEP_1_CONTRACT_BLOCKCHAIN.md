# 🚀 Step 1: Contract on Blockchain

## ⚠️ IMPORTANT

First and foremost, it is necessary to create the ForwarderFactory contract on the blockchain.

## 📋 Contract Requirements

The contract must:
- Be a **single contract** that works for **any of the tokens** listed below
- Have all necessary functions to create invoices and perform sweep
- Work with native currencies (ETH, BNB, MATIC, AVAX) and ERC20/BEP20 tokens
- Support all networks: Ethereum, BSC, Polygon, Avalanche

## 🪙 Tokens the Contract Must Support

### Ethereum Network:
- ETH (native currency)
- USDT, USDC, DAI, TUSD, USDP/PAX, PYUSD (tokens)

### BSC Network:
- BNB (native currency)
- USDT, USDC, BUSD, DAI, TUSD, USDP/PAX (tokens)

### Polygon Network:
- MATIC (native currency)
- USDT, USDC, DAI, TUSD (tokens)

### Avalanche Network:
- AVAX (native currency)
- USDT, USDC (tokens)

## 🔧 Contract Characteristics and Requirements

The contract must be capable of:

### 1. Generate Unique Addresses for Each Invoice
- Each invoice must have a unique and deterministic address
- The same `invoiceId` always generates the same address
- Addresses must not be reused
- Use CREATE2 pattern to ensure determinism

### 2. Create Forwarder Contracts When Necessary
- Each invoice can have its own Forwarder contract
- Forwarder receives and stores funds
- Forwarder must be isolated (one per invoice)

### 3. Verify Forwarder Status
- Verify if a Forwarder has already been deployed
- Verify balance of a Forwarder (tokens or native currency)

### 4. Transfer Funds (Sweep)
- Transfer funds from already deployed Forwarders to the destination wallet
- Work with native currencies (ETH, BNB, MATIC, AVAX)
- Work with ERC20/BEP20 tokens (any token address)
- Destination wallet is always the one that deployed the Factory (fixed in contract)

### 5. Deploy and Transfer in One Transaction
- If the Forwarder doesn't exist yet, deploy and transfer in a single transaction
- If the Forwarder already exists, just transfer the funds

## 📝 Important Note

**Based on these characteristics, you should define which functions are ideal to implement.**

The contract must be generic enough to work with any valid ERC20/BEP20 token, not just those listed above.

## 🎯 Objective

Create a Solidity contract that:
- Allows generating unique addresses for invoices
- Allows creating Forwarders when necessary
- Allows verifying status and balances
- Allows transferring funds (sweep) securely
- Works with any valid ERC20/BEP20 token
- Works on multiple networks (Ethereum, BSC, Polygon, Avalanche)


