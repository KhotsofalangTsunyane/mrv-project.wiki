

# System Architecture: How All the Pieces Fit Together

This diagram shows the complete architecture of our MRV system - like a blueprint of how everything connects.

![System Architecture](https://github.com/KhotsofalangTsunyane/mrv-project/blob/master/mrv_system_architecture_v2.png
)

*Figure 2: Complete system architecture diagram*

## The Big Picture

Our system is built on a **permissioned blockchain** - think of it like a private network where only trusted people can participate. This is different from public blockchains like Bitcoin where anyone can join.

### Three Main Layers

#### 1. The Blockchain Layer (Core)
This is where everything important happens. We use:

- **Proof of Authority consensus** - This means only trusted people (the regulator and verifiers) can validate transactions. It's fast and cheap compared to proof of work.
- **MetaMask wallets** - Each actor (regulator, facility, verifier) has their own digital wallet. Think of it like a digital ID card that proves who they are.
- **EmissionsMRV contract** - This is the smart contract we wrote. It's the brains of the whole operation.

#### 2. The Smart Contract Layer (What the Contract Does)
The contract handles three main things:

- **Facility registry** - A list of all registered factories
- **Records** - A list of all emissions reports submitted
- **Roles** - Who is the regulator? Who are the verifiers?

#### 3. The Data Layer (Where Information Lives)

**On-Chain Data (Stored on Blockchain):**
- Report hash (a digital fingerprint)
- Submission timestamp
- Verification status (Pending/Verified/Rejected)
- Who submitted it and who verified it

**Off-Chain Data (Stored Elsewhere):**
- The full emissions report (sensitive data, kept private)
- Raw sensor readings
- Supporting documents

## The Secret Sauce: Why We Store Only the Hash

Imagine you have a very important document. Instead of putting the whole document on the blockchain (which would be expensive and expose your secrets), you take a digital fingerprint (hash) of it and store that instead.

**What happens if someone tries to cheat?**

If anyone changes even one number in the original report, the hash won't match anymore. Everyone can immediately see that something has been altered. The hash acts like a tamper-evident seal.

**What this means in practice:**

| If someone tries to... | What happens |
|------------------------|--------------|
| Change a report after submission | The hash won't match → Everyone can see it was changed |
| Submit a fake report | The verifier checks the hash against the actual report → It won't match |
| Delete a record | You can't - blockchain is permanent |

## How the Architecture Prevents Cheating

Our design solves three big problems:

1. **No one can change history** - Once a record is submitted, it's permanent
2. **No one can pretend to be someone else** - MetaMask wallets prove identity
3. **No one can hide data** - Everything is transparent and auditable

---

**Created by:** Khotsofalang Tsunyane
**Date:** August 2026