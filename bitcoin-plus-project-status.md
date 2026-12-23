![Bitcoin Plus project status and source code](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Project Status, Roadmap and Source Code

Where the project stands, what the source covers and where the roadmap lives.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The live state of the project shows in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> and the public repositories behind it.

Bitcoin Plus is active. The project publishes its source code, ships release v2.8.4 for Windows, macOS and Linux, and keeps the node, the DNS seeder and the X13 hash code in the same public account. The network runs on the chain, and the status file and release notes record what the developers ship.

<!-- ARTICLE-BODY-BEGIN -->

## Is Bitcoin Plus still running?

Yes. The chain continues, release v2.8.4 is the current desktop wallet, and the code base sits on the newer Bitcoin Core foundation with the 2.8 line. A wallet installed from the release page syncs to the chain tip and stakes.

The quick test takes a minute: install the current release, let the block counter reach the explorer height, and open the overview panel. A synced wallet and a live chain answer the question.

## Where the source code is

The main repository holds the C++ source of BitcoinPlus Core: the node daemon bitcoinplusd, the command line client, the transaction tool and the Qt desktop wallet. The license is MIT. Beside it sit the DNS seeder repository and the X13 hash module. Anyone can read the code, build it and open an issue; the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-team-community.md">Bitcoin Plus community guide</a> shows what to include in a report.

## Roadmap, status file and release notes

The project keeps a status file that lists the work in flight, and the release notes for the 2.8 line record each shipped change. Both ship with the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>. A wrapped XBC bridge for cross-chain use appears on the developer list as a tracked item; the XBC coin itself stays on the Bitcoin Plus chain.

Release v2.8.4 brought a new chain base, the locked and unlocked balance split, a receiving address book and a testnet switch. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md">Bitcoin Plus 2026 news summary</a> pulls the dated changes together.

## Working with the latest Bitcoin Core code

The 2.8 line moved the project onto the newer Bitcoin Core base, and the desktop wallet picked up the Qt features that come with it. The network parameters stay unchanged: 20% Proof-of-Stake, X13 hashing, the 1,000,000 XBC cap and protection against 51% attacks.

Running a node on the same release keeps the peer list and the seeder crawl healthy. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md">node and seeder guide</a> shows the setup.

## Why this site lists no exchange

The project wallet stores, sends and receives XBC and nothing else; it holds no exchange button and links no trading venue. Trading availability depends on each venue and its own listing rules. A UK holder who wants to sell consults a regulated platform and HMRC guidance first.

## FAQ

### Is Bitcoin Plus active or dead?

Active. The desktop wallet ships release v2.8.4, the source is public and the chain keeps producing blocks that the wallet syncs.

### Is Bitcoin Plus listed on an exchange?

This site links no exchange and names no trading venue. Where XBC trades is a listing decision of each platform.

### Where is the Bitcoin Plus source code?

In the public GitHub account: the main desktop wallet repository, the DNS seeder and the X13 hash module.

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

- [Bitcoin Plus community and support](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-team-community.md)
- [Bitcoin Plus news for 2026](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md)
- [Bitcoin Plus node and DNS seeder guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
