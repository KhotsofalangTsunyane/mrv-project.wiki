# Smart Contract Documentation

## Contract Overview

**Contract Name:** `EmissionsMRV.sol`
**Version:** 1.0.0
**License:** MIT

## Data Structures

### Facility Struct
```solidity
struct Facility {
    string name;           // Facility name
    address submitter;     // Authorized wallet address
    bool registered;       // Registration status
    uint256 registeredAt;  // Timestamp of registration
}