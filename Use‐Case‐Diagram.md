# Use Case Diagram: Who Does What in the MRV System

This diagram shows the different people (actors) in our system and what actions each one can perform.

![Use Case Diagram](https://github.com/KhotsofalangTsunyane/mrv-project/blob/master/mrv_use_case_diagram.png)

*Figure 1: Use case diagram showing the complete MRV system*

## The Actors

### Regulator
Think of the regulator as the system administrator. This is usually a government body or compliance authority. They have the highest level of control because they:

- **Register new facilities** - When a new factory needs to join the system, the regulator adds them
- **Manage verifier roles** - The regulator decides who is trusted to verify emissions reports

### Facility
The facility is the factory or plant that actually produces emissions. In the real world, this might be a cement plant, steel mill, or power station. Facilities can:

- **Submit emission records** - They upload their emissions data (as a hash) to the blockchain
- **Retrieve records for audit** - They can look back at their own submission history

### Verifier
The verifier is an independent auditor, like an accounting firm or environmental consultant. They don't work for the factory or the government - they're neutral. Verifiers can:

- **Verify emission records** - They check if a facility's report is accurate and approve or reject it

## Why This Design?

**Separation of powers is the key idea here:**

| Actor | What They Can Do | What They CANNOT Do |
|-------|------------------|---------------------|
| **Regulator** | Add facilities, manage verifiers | Cannot change submitted records |
| **Facility** | Submit reports for their own facility | Cannot change records after submission |
| **Verifier** | Verify records | Cannot change verified records |

This ensures no single person or organization has too much control. Even the regulator cannot go back and change a submitted record once it's verified - making the system truly trustworthy.

## Real World Example

1. **Step 1:** A new factory opens. The regulator registers them in the system.
2. **Step 2:** Every quarter, the factory submits their emissions report.
3. **Step 3:** An independent verifier checks the report and approves it.
4. **Result:** Everyone can trust the data because no one could have tampered with it!

---

**Created by:** Khotsofalang Tsunyane
**Date:** August 2026