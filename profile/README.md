<p align="center">
  <a href="https://flopcoin.net"><img src="https://raw.githubusercontent.com/FlopcoinNetwork/.github/master/brand/banner.png" alt="Flopcoin Network: Fail forward. Verified." width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/FlopcoinNetwork/Flopcoin/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/FlopcoinNetwork/Flopcoin?label=release&color=2EE6D6&labelColor=0B1020"></a>
  <a href="https://github.com/FlopcoinNetwork/Flopcoin/blob/master/COPYING"><img alt="License" src="https://img.shields.io/badge/license-MIT-8A5CFF?labelColor=0B1020"></a>
  <a href="https://github.com/FlopcoinNetwork/Flopcoin/actions"><img alt="Build" src="https://img.shields.io/github/actions/workflow/status/FlopcoinNetwork/Flopcoin/release.yml?label=build&labelColor=0B1020"></a>
  <img alt="Algorithm" src="https://img.shields.io/badge/algorithm-Scrypt%20%2B%20AuxPoW-2EE6D6?labelColor=0B1020">
</p>

# Flopcoin Network

Official source code, signed releases and documentation of **Flopcoin (FLOP)**, a community-run
Scrypt cryptocurrency with AuxPoW (merge-mining) support. Everything on this page can be verified.

[Website](https://flopcoin.net) · [Block explorer](https://explorer.flopcoin.net) · [Latest release](https://github.com/FlopcoinNetwork/Flopcoin/releases/latest) · [Contact](mailto:team@flopcoin.net)

## Network at a glance

| | |
|---|---|
| Algorithm | Scrypt, merge-mining (AuxPoW) from block 110000 |
| Block time | 60 seconds |
| P2P port (mainnet) | 32552 |
| RPC port (mainnet, local only) | 32551 |
| Network magic | `fa bf b5 da` |
| Client | Flopcoin Core 2.0.1.0, protocol 70016 |
| License | MIT |

## Download and verify (takes two minutes)

Only trust files that pass **both** checks.

1. Download your wallet, `SHA256SUMS` and `SHA256SUMS.asc` from the [latest release](https://github.com/FlopcoinNetwork/Flopcoin/releases/latest).
2. Import the release key from the repository ([`contrib/gpg/flopcoin-release-key.asc`](https://github.com/FlopcoinNetwork/Flopcoin/blob/master/contrib/gpg/flopcoin-release-key.asc)). The fingerprint must be:
   `7CC2 71F5 1753 FFA9 DCA6 FB77 75C9 E4D9 74FD 659F`
3. Check the signature: `gpg --verify SHA256SUMS.asc SHA256SUMS` must print **Good signature**.
4. Compare the file hash: `sha256sum <file>` (Windows: `certutil -hashfile <file> SHA256`) must match the line in `SHA256SUMS`.

Binaries are built in public by GitHub Actions from the tagged source. Windows and macOS builds are not yet
code-signed by Microsoft or Apple, so use the checks above.

## Repositories

| Repository | What it is |
|---|---|
| [**Flopcoin**](https://github.com/FlopcoinNetwork/Flopcoin) | Core daemon, wallet, RPC and GUI client |
| [**FlopBlocks**](https://github.com/FlopcoinNetwork/FlopBlocks) | Block explorer |
| [**Electrumx-Flop**](https://github.com/FlopcoinNetwork/Electrumx-Flop) | ElectrumX server for light wallets |
| [**flopcoin-seeder**](https://github.com/FlopcoinNetwork/flopcoin-seeder) | DNS seed crawler |
| [**WFLOP-Contract**](https://github.com/FlopcoinNetwork/WFLOP-Contract) | Wrapped Flopcoin (ERC-20 on Polygon) |

## Security

Report vulnerabilities privately to **team@flopcoin.net**. Please do not open public issues for security
problems. We practice coordinated disclosure; see `SECURITY.md` in each repository.

## Contribute

Run a node, test a release, open an issue or send a pull request. Start with
[`CONTRIBUTING.md`](https://github.com/FlopcoinNetwork/Flopcoin/blob/master/CONTRIBUTING.md).

---

<sub>Flopcoin Network · maintained by the Flopcoin community since 2026 · Official channels: flopcoin.net, @flopcoin_dev on X, team@flopcoin.net</sub>
