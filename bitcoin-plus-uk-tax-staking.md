![Bitcoin Plus staking rewards UK tax](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Are Bitcoin Plus XBC Staking Rewards Taxed in the UK? Records to Keep

Record each reward with date, XBC amount and value, then get advice.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Every reward the wallet records in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> leaves a line you can export, so the record starts with you.

In the UK, tax on crypto staking rewards depends on your situation and on HMRC guidance. The safe habit is to record each reward on the day it arrives, with the amount in XBC and its value in pounds, and to keep those records with your disposal records. Check HMRC guidance and a qualified tax adviser for your own position before you file.

<!-- ARTICLE-BODY-BEGIN -->

## Why the record starts on the day of the reward

A staking reward arrives as a transaction with a date, an amount and a transaction id. The history list of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows all three, and the CSV export copies them into a file you can keep. That timestamped line is the piece of evidence a tax return builds on.

The pound value on the day is the number you add by hand. Record the payout amount, the time, the XBC amount and the market value on that day, then store the file with your other records.

## Where staking rewards show in the wallet

Open the history list and look for entries marked as stakes. Each one carries the block height and the amount, and the staking tab keeps a running total. Press Export to write the list to CSV. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md">Bitcoin Plus staking rewards guide</a> covers the payout screen and the export.

## Records to keep for staking and disposals

- Date and time of each reward.
- XBC amount received.
- Value in pounds on the day the reward arrived.
- The wallet address that received it and the transaction id.
- The date, amount and value of every later sale, swap or spend of those coins.
- Fees paid when you move or sell coins.

Keep the records for the time limit that applies to your tax position. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-records.md">UK tax records guide</a> lists the reports and the self assessment dates.

Later sales and swaps add their own lines, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-swap.md">swap and disposal guide</a> covers those records.

## How HMRC treats staking rewards

HMRC has published guidance on crypto assets that sets out how rewards and disposals are treated. The exact treatment of a staking reward depends on the facts and on that guidance, so read it and check with a tax adviser.

This page gives no tax advice. It shows where the numbers live in the wallet so that you or your adviser can work from complete records.

## FAQ

### Are staking rewards taxed in the UK?

Whether and how a reward is taxed depends on your situation and on HMRC guidance on crypto assets. Ask a qualified tax adviser before you file.

### What records do I keep for XBC staking?

For each reward: date, XBC amount, pound value on the day and the transaction id. Add every later sale, swap or spend with its date and value.

### How do I get the numbers out of the wallet?

Open the history list, press Export and choose CSV. The file holds every transaction the wallet knows about.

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

- [Bitcoin Plus staking rewards](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md)
- [Bitcoin Plus UK tax records](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-records.md)
- [Bitcoin Plus swaps and disposals](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-swap.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
