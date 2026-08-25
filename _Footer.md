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