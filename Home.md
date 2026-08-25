# Blockchain-Based MRV System for GHG Emissions Reporting

**A trustless, tamper-proof system for monitoring, reporting, and verifying greenhouse gas emissions.**

---

## 📌 Overview

This project implements a blockchain-based Monitoring, Reporting, and Verification (MRV) system for greenhouse gas emissions reporting. It solves the trust problem where the party being regulated (the manufacturer) is also the party controlling the records.

**The Problem:** 
Manufacturers report their own emissions data. They could easily change numbers in spreadsheets, and regulators would never know. This creates a trust gap.

**The Solution:**
A blockchain system where emissions records are submitted and verified in a way that **cannot be changed or hidden**. Once a report is on the blockchain, it stays there forever.

---

## 🏛️ System Architecture

### Three Main Roles

| Role | Responsibility | What They Can Do |
|------|----------------|------------------|
| **Regulator** | Government body | Register facilities, add/remove verifiers |
| **Facility Submitter** | Factory owner | Submit emissions reports for their factory only |
| **Verifier** | Independent auditor | Verify and approve submitted reports |

### How Data Flows

