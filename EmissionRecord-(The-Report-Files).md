struct EmissionRecord {
    uint256 facilityId;        // Which factory does this belong to?
    bytes32 reportHash;        // The digital fingerprint of the report
    uint256 reportingPeriod;   // Which dates does this cover?
    address submittedBy;       // Who sent it?
    VerificationStatus status; // Pending, Verified, or Rejected
    address verifiedBy;        // Who checked it?
}