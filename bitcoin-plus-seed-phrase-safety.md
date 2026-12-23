![Bitcoin Plus seed phrase and private key safety](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Seed Phrase and Private Key Safety Rules

What the wallet really stores and why nobody should ever ask you for it.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The wallet in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> keeps keys in wallet.dat, and that file is what you protect.

The BitcoinPlus Core desktop wallet has no recovery phrase. It keeps your keys inside wallet.dat, which you back up with File then Backup Wallet or the backupwallet command. Any page, message or caller that asks for a recovery phrase, a private key or the wallet file is not the Bitcoin Plus project and wants your coins.

<!-- ARTICLE-BODY-BEGIN -->

## Does the Bitcoin Plus wallet use a seed phrase?

No. The desktop wallet from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a> follows the Bitcoin Core wallet model: the keys live in wallet.dat, and the whole file is the backup. There is no twelve-word list to write down, and no screen in the wallet that displays one.

That changes the safety rule. The secret worth stealing is wallet.dat plus the passphrase that encrypts it, and both stay on your side of the screen.

## Will anyone ever ask for your keys?

No legitimate request exists. The official project does not ask for wallet.dat, the passphrase, private keys or remote access. A request that carries urgency, a deadline and a threat of lost coins is a social attack, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md">Bitcoin Plus scam guide</a> lists the common versions.

When a stranger offers to recover, unlock or multiply XBC, refuse and report the message in the platform that carried it. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-giveaway-scam.md">giveaway scam guide</a> covers the reward bait that usually follows.

## How to keep the keys safe

1. Back up wallet.dat with File then Backup Wallet after every new receiving address is used.
2. Encrypt the wallet with a strong passphrase and store the passphrase apart from the backup.
3. Copy the backup to an external drive kept offline, and check the copy opens in a fresh wallet.
4. Never email wallet.dat, upload it to a site or paste the passphrase into a chat.
5. Keep any hardware signer offline with its own recovery card, if you use one.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> shows the menu action, the console command and the passphrase rules.

## What to do if the keys are gone

Without a backup of wallet.dat or a record of the private keys, the coins cannot be recovered; the chain does not hold a spare copy, and no support team can reverse a payment. With private keys in hand, the wallet imports each one into a fresh install. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-from-keys.md">restore from keys guide</a> covers the import command and the rescan step after it.

## FAQ

### Is someone asking for my seed phrase legitimate?

No. The Bitcoin Plus wallet has no seed phrase, and the project never asks for keys, the wallet file or the passphrase.

### What do I do if I lost my XBC seed phrase?

There is no seed phrase in this wallet. If you lost access, look for a copy of wallet.dat or any record of the private keys you made; without one of those, the coins cannot be recovered.

### Can I recover XBC without my backup or keys?

No. Access to the coins needs the keys, and the keys exist only in your wallet file or in your own records.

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

- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Bitcoin Plus scam guide](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md)
- [Bitcoin Plus giveaway scam signs](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-giveaway-scam.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
