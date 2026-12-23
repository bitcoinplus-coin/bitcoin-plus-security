![Fake Bitcoin Plus wallet download](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Spot a Fake Bitcoin Plus Wallet Download

Check the source, the file name and the SHA-256 hash before you install.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The official files sit on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> page in the main GitHub repository.

A real Bitcoin Plus installer comes from the release page of the bitcoinplus-coin account and matches three file names exactly: bitcoinplus-wallet-v2.8.4-windows.exe, bitcoinplus-wallet-v2.8.4-mac.dmg and bitcoinplus-wallet-v2.8.4-linux64.tar.gz. Compare the SHA-256 hash of the file you downloaded with the hash on the release page before you run it.

<!-- ARTICLE-BODY-BEGIN -->

## The 2026 release assets and checksums

| Platform | File | SHA-256 |
| --- | --- | --- |
| Windows | bitcoinplus-wallet-v2.8.4-windows.exe | 5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1 |
| macOS | bitcoinplus-wallet-v2.8.4-mac.dmg | 5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31 |
| Linux | bitcoinplus-wallet-v2.8.4-linux64.tar.gz | 31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88 |

Release v2.8.4 carries exactly these three assets. A page that offers a fourth file, a different version number or a wallet "setup tool" is not the official release.

## Verify the checksum on your computer

1. Open a terminal or PowerShell in the folder that holds the download.
2. On Windows run `certutil -hashfile bitcoinplus-wallet-v2.8.4-windows.exe SHA256`.
3. On macOS run `shasum -a 256 bitcoinplus-wallet-v2.8.4-mac.dmg`.
4. On Linux run `sha256sum bitcoinplus-wallet-v2.8.4-linux64.tar.gz`.
5. Compare the printed string with the table above, character by character.

A matching hash proves the file is byte-for-byte the asset on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a>. A mismatch means the file is not the official download; delete it and download again from the release page.

## Signs of a fake wallet page

- The page asks for a passphrase, a recovery phrase or private keys before you can download.
- The page offers a "new version" with a number above v2.8.4 from outside the GitHub account.
- The download starts from an advert or a search result instead of the release page.
- The page pushes you to a chat or a form to "activate" the wallet.
- The file name carries spaces, brackets or words like setup, pro or update.

The official desktop wallet never asks for keys or a passphrase to download or to install. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and private key safety guide</a> explains what the wallet does ask, and when.

## What to do if you already installed a fake file

Disconnect the computer from the internet, move any coins from a wallet you opened on that machine to a fresh wallet on a clean computer, and rebuild the system from a trusted source. Then restore your real wallet from the backup made before the incident.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md">Bitcoin Plus scam guide</a> lists the other fakes around the coin.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">Bitcoin Plus wallet download guide</a> has the clean download path for all three systems.

## FAQ

### Is this XBC wallet download fake?

Compare the file name and the SHA-256 hash with the release page. A match is genuine; a mismatch or a different file name is not the official wallet.

### How do I verify the XBC wallet download checksum?

Run the hash command for your system on the downloaded file and compare the result with the hash on the release page.

### Where do I get a genuine copy?

From the release page of the main bitcoinplus-coin repository, linked in the first paragraph of this guide.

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

- [Bitcoin Plus wallet download guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md)
- [Bitcoin Plus seed phrase and private key safety](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md)
- [Bitcoin Plus scam guide](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
