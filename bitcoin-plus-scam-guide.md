![Is Bitcoin Plus a scam](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Is Bitcoin Plus a Scam? Facts, Fakes and Safety Checks

Separate the real coin from the people who misuse its name.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Check any Bitcoin Plus file against the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> page in the official GitHub account.

Bitcoin Plus is a real open-source coin: the code, the release files, the license and the node software are public. Scams around it do not attack the chain; they copy the name and ask for keys or coins. You stay safe by downloading from the release page only, keeping wallet.dat private and treating every giveaway or "support" message as a fake until proven otherwise.

<!-- ARTICLE-BODY-BEGIN -->

## What makes the project checkable

The main repository holds the C++ source of BitcoinPlus Core under the MIT license, and the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> ships the installers for all three systems. Release v2.8.4 ships three installers with published SHA-256 hashes. The coin follows public rules: 20% Proof-of-Stake, X13 hashing, a 1,000,000 XBC cap. Anyone can read the code and compare the numbers with the chain.

That openness is the strongest test against claims. A page that offers XBC without a source, a release or a published hash is not the project.

## The three ways people lose XBC

A fake download installs a wallet controlled by someone else. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md">fake download guide</a> shows the hash check that stops it.

A message that asks for a recovery phrase, private keys or the wallet file targets the keys directly. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and private key safety guide</a> explains why no real request for those exists.

A giveaway or airdrop that asks you to send coins first to "unlock" a reward takes the coins outright. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-giveaway-scam.md">giveaway scam guide</a> lists the signs.

## What the real project never asks for

The desktop wallet has no recovery phrase. It keeps the keys in wallet.dat, and the official project has no support channel that asks you to type the wallet passphrase or send XBC to an address to activate anything. No member of the project needs remote access to your computer.

A real technical question goes to the public issue tracker of the repository. The community guide covers where to report a bug and what to include.

## Check the wallet is safe to use

1. Download from the release page and verify the SHA-256 hash.
2. Encrypt the wallet with a passphrase that exists only on paper and in your password manager.
3. Keep a backup of wallet.dat on a separate drive.
4. Keep the operating system and the browser updated.
5. Review the addresses before you send XBC, and send a small test first.

The project status guide lists the repositories and the release line, so you can confirm the current version before every install.

## FAQ

### Is Bitcoin Plus a scam?

No. Bitcoin Plus is an open-source coin with public code, public releases and published checksums. Scammers misuse the name; the release page is the trusted source.

### Is the Bitcoin Plus wallet safe?

Yes, when you install the official file, verify its hash, encrypt the wallet and keep the backup offline. The wallet stores your keys on your own computer.

### Someone contacted me offering help with my XBC. Is it real?

Treat an unsolicited message as a risk. The project has no private support that asks for keys, the passphrase, a payment or remote access.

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

- [Bitcoin Plus giveaway scam signs](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-giveaway-scam.md)
- [Spot a fake Bitcoin Plus wallet download](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md)
- [Bitcoin Plus seed phrase and private key safety](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
