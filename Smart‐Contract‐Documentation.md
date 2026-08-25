## Smart Contract Documentation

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

struct EmissionRecord {
    uint256 facilityId;              // Associated facility ID
    bytes32 reportHash;              // SHA-256 hash of report
    uint256 reportingPeriodStart;    // Start of reporting period
    uint256 reportingPeriodEnd;      // End of reporting period
    address submittedBy;             // Submitter's wallet
    uint256 submittedAt;             // Submission timestamp
    VerificationStatus status;       // Pending/Verified/Rejected
    address verifiedBy;              // Verifier's wallet
    uint256 verifiedAt;              // Verification timestamp
}

function registerFacility(
    string memory _name,
    address _submitter
) external onlyRegulator

function submitEmissionRecord(
    uint256 _facilityId,
    bytes32 _reportHash,
    uint256 _reportingPeriodStart,
    uint256 _reportingPeriodEnd
) external onlyFacilitySubmitter(_facilityId)