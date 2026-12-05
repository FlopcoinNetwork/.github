# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems.
Report privately to **team@flopcoin.net** with:

- the affected component (node, wallet, explorer, seeder, ElectrumX, contract) and version,
- steps to reproduce and the expected impact,
- whether the issue is already public or being exploited.

We aim to acknowledge reports within 7 days and to coordinate a fix and a public note before details are disclosed.
Consensus-affecting issues are handled with extra care: we contact exchanges and pool operators before publication.

## Verifying releases

Release files are signed through `SHA256SUMS.asc` (key fingerprint
`7CC2 71F5 1753 FFA9 DCA6 FB77 75C9 E4D9 74FD 659F`). Never run a binary that fails verification.