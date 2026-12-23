![Bitcoin Plus giveaway scam](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Airdrop and Giveaway Scams: How to Stay Safe

There is no official XBC airdrop; learn how the fakes run.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Real XBC comes from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus wallet release</a> and the chain itself, never from a prize post.

Bitcoin Plus runs no official airdrop, giveaway or reward multiplier. Posts that offer free XBC, doubled deposits or a "staking upgrade" payment are run by people outside the project. They use the coin's name to collect coins or keys, and the rule that beats all of them is simple: never send XBC to receive XBC.

<!-- ARTICLE-BODY-BEGIN -->

## Does Bitcoin Plus have an airdrop or giveaway?

No. The coin's supply comes only from block rewards under the 1,000,000 XBC cap. The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows that supply figure on its overview panel. No team account hands out XBC, and the project announces no prize events.

The same applies to "claim" pages that ask you to connect a wallet. XBC does not live on other chains, so a page that asks for a wallet connection to "claim XBC" is asking for something the project never issues.

## How the giveaway fakes work

1. A reply to your question or a direct message carries a link and a countdown.
2. The page asks you to send XBC to a "participation address" and promises a larger return.
3. The page asks for a phrase or a key file to "verify" the wallet.
4. The coins leave, the page closes and the account disappears.

A second pattern promises a "swap" or a "migration portal" for old coins. Version migrations run in the official wallet, inside a release from the release page, and never through a website payment. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-2-7-migration.md">2.7 migration guide</a> shows how the real upgrade runs inside the wallet.

## Why the bait targets XBC holders

Holders who ask a public question about the wallet or staking get replies from accounts that look helpful. The accounts copy the logo and the name and then split the conversation into a private chat where pressure starts.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md">Bitcoin Plus scam guide</a> lists the three ways people lose XBC.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and private key safety guide</a> explains why no message can ask for your keys.

## Where to report and find real help

Report the message in the platform that carried it. Real project questions go to the public issue tracker of the main repository, and the community guide shows what to include. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-team-community.md">Bitcoin Plus community guide</a> covers the official contact points.

## FAQ

### Does Bitcoin Plus have a giveaway?

No. There is no official XBC airdrop or giveaway. Coins enter circulation only through block rewards.

### What do I do if I already sent coins to a giveaway?

Change the phrase of the wallet if you shared it, move the remaining coins to a freshly created wallet on a clean install, and report the transaction and the account to the platform. The sent coins cannot be reversed.

### Is a "claim XBC" page ever real?

No. A page that asks you to connect a wallet to claim XBC is not part of the project.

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

- [Bitcoin Plus scam guide](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md)
- [Bitcoin Plus seed phrase and private key safety](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md)
- [Bitcoin Plus community and support](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-team-community.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
