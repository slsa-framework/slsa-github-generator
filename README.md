# SLSA GitHub Generator Announcement

This project has been archived. We recommend
[GitHub artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations),
a built-in solution for generating SLSA provenance on GitHub. You may use
[slsa-framework/verifier](https://github.com/slsa-framework/verifier) or
[gh attestation verify](https://cli.github.com/manual/gh_attestation_verify) to verify these attestations.

For client developers, we recommend https://github.com/slsa-framework/attester. Attestations
can be verified with https://github.com/slsa-framework/verifier.

We also maintain https://github.com/slsa-framework/actions, a collection of GitHub
Actions for generating [L3 Build provenance](https://github.com/slsa-framework/actions/tree/main/attest/actions)
along with other SLSA attestations.
