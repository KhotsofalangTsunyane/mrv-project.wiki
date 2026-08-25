


# State Diagram: The Lifecycle of a Record

This diagram shows the three states an emission record can be in during its lifetime.

![State Diagram](https://github.com/KhotsofalangTsunyane/mrv-project/blob/master/mrv_state_diagram.png)

*Figure 5: State diagram showing the lifecycle of an emission record*

## The Three States

### 1. Pending (Starting Point)
**What it means:** The facility has submitted a report, but no verifier has looked at it yet.

**In real life:** The factory says "Here's our emissions data," and the verifier hasn't checked it yet.

**Who can act:** Only a verifier can move a record out of this state.

### 2. Verified (Good News 🟢)
**What it means:** A verifier has reviewed the report and approved it.

**In real life:** The auditor says "Everything looks correct - this report is accurate."

**The result:** This record is now permanent evidence that the facility complied with regulations.

### 3. Rejected (Red Flag 🔴)
**What it means:** A verifier has reviewed the report and found problems.

**In real life:** The auditor says "Something doesn't add up - we can't approve this."

**What happens next:** The facility must fix the issues and submit a new report. The rejected record stays on the blockchain as evidence.

## The Two Golden Rules

Looking at the diagram, you'll notice two important patterns:

### Rule 1: Once a Decision is Made, It's Final
