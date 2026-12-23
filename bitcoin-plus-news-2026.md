![Bitcoin Plus news and 2026 release notes](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus News and 2026 Release Notes Overview

What the 2026 release line changed and where to read it at the source.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The dated source for every item below is the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> and its release notes.

The 2026 story of Bitcoin Plus is the 2.8 release line. Version 2.8.4 is the current desktop wallet, built on a newer Bitcoin Core base, with a wallet that shows staking status, hands out a crash log, exports records to CSV and takes a Tor proxy. The release notes list each change; the repository history shows each commit.

<!-- ARTICLE-BODY-BEGIN -->

## Release notes for v2.8.4

Release v2.8.4 ships three files: a Windows installer, a macOS disk image and a Linux archive, each with a published SHA-256 hash. Inside, the wallet covers the moves that followed the 2.7 line:

- The newer Bitcoin Core base and the chain parameters of the 2.8 line.
- The locked and unlocked balance split on the overview panel.
- A receiving address book on the Receive tab.
- A testnet switch for testing.
- A staking status panel that names the blocker when staking is off.
- A crash log viewer and safe mode for a wallet that fails at start-up.
- A CSV export of the transaction history.
- A SOCKS5 proxy field for Tor connections.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md">Bitcoin Plus wallet update guide</a> shows how to install the release over an old version.

## The move from 2.7 to 2.8

The largest change of the year was the move off the 2.7 chain base. Version 2.8.4 reads the same wallet.dat, so holders carry their coins across with a backup and an install. The network magic and the ports changed, and only 2.8.4 nodes exchange blocks with each other.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-2-7-migration.md">2.7 to 2.8.4 migration guide</a> walks through the backup, the install and the rescan in order.

## Beyond the wallet

The project account carries more than the wallet. The DNS seeder keeps the peer list fresh, the X13 hash module publishes the proof-of-work code, and the node ships with the release. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">Bitcoin Plus project status guide</a> lists every repository and what the roadmap file tracks.

## How to read the notes at the source

Open the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a> and read the notes beside the three assets. The tag name gives the version, the notes give the changes and the hashes prove the files. Compare any "news" page you find elsewhere with that page before you trust its claims.

## FAQ

### Is there any Bitcoin Plus news for 2026?

The 2026 news is the 2.8 release line. Release v2.8.4 is the current build, with the new chain base and the refreshed desktop wallet.

### What is in the Bitcoin Plus wallet release notes?

The changes in the release: the chain base, the balance split, the receiving address book, the testnet switch, the staking status panel, the log viewer, the CSV export and the proxy field.

### Where do I find the official release notes?

On the release page of the main repository, next to the three installers.

<!-- ARTICLE-BODY-END -->

## How to install Bitcoin Plus

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe">bitcoinplus-wallet-v2.8.4-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg">bitcoinplus-wallet-v2.8.4-mac.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz && tar -xf app.tar.gz && chmod +x bitcoinplus-wallet && ./bitcoinplus-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz">bitcoinplus-wallet-v2.8.4-linux64.tar.gz</a>.
2. Extract the archive.
3. Run `bitcoinplus-wallet`.

Check the download: run the command below and compare the result with `31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Bitcoin Plus wallet update guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md)
- [Bitcoin Plus 2.7 to 2.8.4 migration](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-2-7-migration.md)
- [Bitcoin Plus project status](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
