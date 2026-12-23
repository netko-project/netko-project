![Netko Wallet project hub](assets/netko-wallet-download-staking-sync-safe-bootstrap-profile-banner.png)

# Netko Wallet

Official self-custodial desktop wallet for Netko (NETKO) on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/netko-project/netko-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


## What Netko Wallet Does

Netko Wallet is the official desktop client for Netko (NETKO). It stores your private keys in a local wallet.dat file on your own computer, runs a full node that syncs the Netko blockchain, and signs every send locally. There is no sign-up, no web login and no third-party custodian. The current release is v1.0.0.4 for Windows, macOS and Linux, with packages and SHA-256 values on the main repository release page.

The wallet also handles Proof-of-Stake staking. Once the node is synced, you unlock the wallet for staking only and leave it open and online. Netko is a hybrid proof-of-work and proof-of-stake coin with the BLAKE2S mining algorithm. It launched in 2017 with no premine and no ICO. The account publishes the wallet source under the MIT License, the DNS seeder for the peer network, the block explorer and piNETfi. The desktop client is the supported product for Windows, macOS and Linux, and every release carries the same three platform packages.

## How the Desktop Wallet Fits Together

The wallet is a full-node client. On first start it creates a data directory, opens a wallet.dat file for your keys and begins syncing the Netko blockchain from peers. The data directory is %APPDATA%\Netko\ on Windows, ~/Library/Application Support/Netko/ on macOS and ~/.netko/ on Linux. Inside it, wallet.dat holds the private keys, netko.conf holds node settings and manual peers, and the blocks and chainstate folders hold the synced chain. The node uses TCP port 25960 for peer traffic and keeps RPC port 25970 local to the machine. Send, receive and stake all run from the same window once the sync reaches the chain tip, and no server holds a copy of your keys at any point.

## Guides by Need

| Need | Repository | Start with |
| --- | --- | --- |
| Download and install the wallet | netko-wallet | <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> |
| Create, encrypt and fund a wallet | netko-wallet-guides | <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup guide</a> |
| Fix sync and peer problems | netko-wallet-guides | <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet not syncing</a> |
| Back up or restore keys | netko-wallet-guides | <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> |
| Turn on staking | netko-wallet-guides | <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">How to stake NETKO</a> |
| Verify a download | netko-wallet-security | <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum</a> |
| Understand the safety model | netko-wallet-security | <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Is Netko Wallet safe</a> |
| Learn the coin and the chain | netko-wallet-faq | <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-coin.md">What is Netko coin</a> |

Pick the row that matches your task and open the linked article. Each guide starts with the current release step, then gives the ordered fix and links the next article. The table is a starting point, not a full list: the three hubs hold 45 articles in total, grouped by install and sync tasks, wallet file tasks, security checks and coin basics.

## Popular Questions

### Where do I get Netko Wallet?
Open the main repository release page and pick the Windows, macOS or Linux file. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> shows each file name and the SHA-256 check before you run it.

### Why does the wallet show zero connections?
A fresh install can sit at zero peers when the network is busy or a firewall blocks port 25960. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md">Netko Wallet connection fix</a> lists the checks in order, starting with a current release.

### How do I keep my coins safe?
Self-custody means the keys live in wallet.dat on your computer. Encrypt the wallet with a strong passphrase and keep two offline copies of the file, as the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md">Netko Wallet encryption guide</a> explains.

### How do I stake NETKO?
Sync the node, then unlock the wallet for staking only and keep the application open. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a> covers maturity and the 0.25 NETKO subsidy after block 900,000.

### Which operating systems are supported?
Netko Wallet runs on 64-bit Windows 10 (1909) or later, macOS 12 or later, and x64 Linux such as Ubuntu 20.04 or newer. Every platform needs free disk space for the growing chain and outbound access on TCP port 25960.

## Repositories

- [netko-wallet](https://github.com/netko-project/netko-wallet) is the main app repository with the official desktop wallet downloads, release notes and SHA-256 checksums for Windows, macOS and Linux.
- [netko-project](https://github.com/netko-project/netko-project) is this profile repository and acts as the project hub for the wallet, guides and release links.
- [netko-wallet-guides](https://github.com/netko-project/netko-wallet-guides) is the guide hub with 24 articles on installing, syncing, backing up, encrypting and staking.
- [netko-wallet-security](https://github.com/netko-project/netko-wallet-security) is the security hub with 9 articles on checksums, antivirus warnings, scams, wallet passwords and updates.
- [netko-wallet-faq](https://github.com/netko-project/netko-wallet-faq) is the answers hub with 12 articles on the NETKO coin, the blockchain, mining, transactions and exchanges.
- [bitcoin-seeder](https://github.com/netko-project/bitcoin-seeder) is the DNS seeder for the Netko peer network, helping wallet nodes find active peers.
- [explorer](https://github.com/netko-project/explorer) is the Netko block explorer for looking up NETKO blocks, addresses and transactions.
- [piNETfi](https://github.com/netko-project/piNETfi) is the piNETfi project repository on the Netko Wallet account.

## About

Every repository on this account uses the website field pointing to the main netko-wallet repository. The wallet source is published under the MIT License in the netko-wallet repository. Release downloads and checksums always come from the release page, and guides that link there use the official files only.

The account keeps one main app repository, three guide hubs and three listed project repositories. New users can start with the main repository release page, install the current build for their operating system, and follow the guides as questions come up. The codebase has no third-party security audit, so hash checks, wallet encryption and offline backups remain the controls to rely on.
