
# Class Diagram: The Smart Contract's Blueprint

This diagram shows the structure of our smart contract, like a blueprint showing all its parts.

![Class Diagram](https://github.com/KhotsofalangTsunyane/mrv-project/blob/master/mrv_class_diagram.png
)

*Figure 3: Class diagram showing the EmissionsMRV contract structure*

## What You're Looking At

This diagram might look technical, but it's actually simple. Let me break it down.

### The Main Contract: EmissionsMRV

Think of this as the main control center. It has three important pieces of information it tracks:

| Variable | What It Stores | Why It Matters |
|----------|----------------|----------------|
| `regulator` | The government's wallet address | Only this person can register facilities and manage verifiers |
| `facilityCount` | How many factories are registered | Used to assign unique IDs to each facility |
| `recordCount` | How many emission records exist | Used to assign unique IDs to each record |

### What the Contract Can Do (Functions)

The contract has several functions that different people can call:

**Regulator-Only Functions:**
- `registerFacility()` - Add a new factory to the system
- `addVerifier()` - Allow someone to become an auditor
- `removeVerifier()` - Revoke someone's auditor status

**Facility Functions:**
- `submitEmissionRecord()` - Submit an emissions report

**Verifier Functions:**
- `verifyEmissionRecord()` - Approve or reject a report

**Read-Only Functions (Anyone Can Use):**
- `getRecord()` - Look up any record by ID
- `getFacility()` - Look up any facility by ID

### The Two Data Structures

Think of these as the contract's filing system:

#### Facility (The Factory Records)

```solidity
struct Facility {
    string name;         // "ABC Cement Plant"
    address submitter;   // Who is allowed to submit reports
    bool registered;     // Is this facility active?
    uint256 registeredAt; // When was it added?
}