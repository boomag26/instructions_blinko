# 📋 Required Information from Contract Developer

## 🎯 Purpose

This document lists **exactly** what information you need to provide after developing the `ForwarderFactory` contract so we can integrate it with the frontend/backend that are already ready.

---

## ✅ **INFORMATION YOU MUST PROVIDE**

### 1. **Contract Addresses (One per Network)**

Provide the deployed contract address for each network:

```
FACTORY_POLYGON=0x...
FACTORY_ETHEREUM=0x...
FACTORY_BSC=0x...
FACTORY_AVALANCHE=0x...
```

**Format:** Just the address (e.g., `0x96cC4110a3b8c05A3AADCe772D7d1AC1457621B8`)

---

### 2. **Contract ABI (Application Binary Interface)**

Provide the complete ABI of your contract. This is essential for the backend to call your contract functions.

**Format:** JSON array with all function signatures

**Example:**
```json
[
  "function getPaymentAddress(string calldata invoiceId) external view returns (address)",
  "function isDeployed(string calldata invoiceId) external view returns (bool)",
  "function deployAndForward(string calldata invoiceId, address token) external returns (address)",
  "function deployAndForwardETH(string calldata invoiceId) external returns (address)",
  "function forwardFromDeployed(string calldata invoiceId, address token) external",
  "function forwardETHFromDeployed(string calldata invoiceId) external",
  "function destination() external view returns (address)"
]
```

**⚠️ IMPORTANT:**
- Include ALL functions that the backend needs to call
- If your contract has different function names, provide the exact names and signatures
- Include function visibility (`external`, `public`, etc.)
- Include parameter types and return types

---

### 3. **Function Documentation**

For each function that the backend will call, provide:

**a) Function Name:**
- Exact name as in your contract

**b) Parameters:**
- Parameter names and types
- Which parameters are required vs optional

**c) Return Value:**
- What the function returns
- Return type

**d) What it does:**
- Brief description of what the function does

**e) Special Notes:**
- Any important behavior (e.g., "returns same address for same invoiceId")
- Error conditions
- Gas requirements

**Example:**
```
Function: getPaymentAddress
Parameters: 
  - invoiceId (string, required): Unique identifier for the invoice
Returns: 
  - address: The payment address for this invoiceId
Description: 
  Calculates and returns the payment address for a given invoiceId. 
  Uses CREATE2 to ensure deterministic addresses.
Notes: 
  - Same invoiceId always returns same address
  - Address is calculated, not stored
```

---

### 4. **Network Configuration**

For each network where the contract is deployed, provide:

**a) Network Name:**
- Ethereum, BSC, Polygon, Avalanche

**b) Chain ID:**
- Mainnet Chain ID (e.g., 1 for Ethereum, 137 for Polygon)

**c) RPC URL (optional):**
- If you have a preferred RPC endpoint
- If not provided, we'll use default public RPCs

**d) Block Explorer:**
- URL to view transactions (e.g., https://polygonscan.com)

**Example:**
```
Network: Polygon
Chain ID: 137
RPC URL: https://polygon-rpc.com (optional)
Block Explorer: https://polygonscan.com
```

---

### 5. **Deployment Information**

**a) Deployer Wallet Address:**
- The address of the wallet that deployed the contract
- This wallet will be used to perform sweeps (needs to have balance for gas)

**b) Destination Address:**
- The address where swept funds will be sent
- This should be the address returned by `destination()` function

**c) Deployment Transaction Hashes:**
- Transaction hash for each network deployment
- Useful for verification

**Example:**
```
Deployer Address: 0x...
Destination Address: 0x...
Polygon Deployment TX: 0x...
Ethereum Deployment TX: 0x...
```

---

### 6. **Function Call Examples**

Provide working examples of how to call each function, including:

**a) Using ethers.js:**
```javascript
// Example: How to call getPaymentAddress
const factory = new ethers.Contract(
  factoryAddress,
  factoryABI,
  provider
);
const address = await factory.getPaymentAddress("inv_123");
```

**b) Expected Input/Output:**
- Example input values
- Example output values

**c) Error Cases:**
- What happens if invoiceId doesn't exist?
- What happens if contract is not deployed?
- Common error messages

---

### 7. **Special Requirements or Notes**

**a) Gas Requirements:**
- Approximate gas needed for each function
- Any functions that require more gas than usual

**b) Limitations:**
- Maximum number of invoices per batch
- Rate limits
- Any other constraints

**c) Important Behaviors:**
- How CREATE2 works in your implementation
- How deterministic addresses are calculated
- Any special logic we should know about

**d) Known Issues or Workarounds:**
- Any bugs or limitations
- Workarounds if any

---

### 8. **Testing Information**

**a) Testnet Addresses (if available):**
- Contract addresses on testnets for testing
- Testnet RPC URLs

**b) Test Examples:**
- Example invoiceIds that work
- Expected results for those examples

---

## 📝 **CHECKLIST FOR CONTRACT DEVELOPER**

Use this checklist to ensure you provide all necessary information:

- [ ] Contract addresses for all networks (Polygon, Ethereum, BSC, Avalanche)
- [ ] Complete ABI with all function signatures
- [ ] Documentation for each function (parameters, returns, description)
- [ ] Network configuration (Chain IDs, RPCs, block explorers)
- [ ] Deployment information (deployer address, destination address, TX hashes)
- [ ] Function call examples (ethers.js code)
- [ ] Special requirements and notes
- [ ] Testing information (testnet addresses, examples)

---

## 📧 **INFORMATION DELIVERY FORMAT**

You can provide this information in any of these formats:

1. **Markdown document** (like this one)
2. **JSON file** with structured data
3. **Text file** with clear sections
4. **Email** with organized sections

**Important:** Make sure all addresses, ABIs, and code examples are accurate and tested.

---

## 🔍 **WHAT WE WILL DO WITH THIS INFORMATION**

Once you provide this information, we will:

1. **Configure environment variables** with contract addresses
2. **Update API files** (`check-sweep-balances.js` and `sweep.js`) with your ABI
3. **Adapt function calls** if your contract has different structure
4. **Test integration** to ensure everything works
5. **Deploy to production** once tested

---

## ⚠️ **IMPORTANT NOTES**

1. **Accuracy is critical:** Double-check all addresses and ABIs before sending
2. **Test first:** If possible, test the contract functions before providing information
3. **Documentation matters:** Clear documentation helps us integrate faster
4. **Communication:** If your contract structure is different, explain how it differs and how we should adapt

---

## 📞 **QUESTIONS?**

If you have questions about what information to provide, or if your contract has a unique structure, please contact us to discuss the integration approach.

---

**Last updated:** 2024-01-XX
**Version:** 1.0

