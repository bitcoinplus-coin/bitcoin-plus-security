![Bitcoin Plus swaps and disposals UK tax](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus XBC Swaps, Disposals and UK Capital Gains Tax Records

Turn wallet history into a disposal record a UK adviser can use.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Every send, sale and swap leaves a line in the history of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, and that list is where a disposal record starts.

In the UK, selling, swapping or spending XBC is a disposal for capital gains purposes, and HMRC guidance sets out how to work out the gain. Your job is to keep dated records of what you gave up and what you received. Check HMRC guidance and a qualified tax adviser for your own position; this page gives no tax advice.

<!-- ARTICLE-BODY-BEGIN -->

## What counts as a disposal

A disposal happens when you sell XBC for pounds, swap it for another crypto asset, spend it on goods or services, or give it away. Moving coins between wallets you own is not a disposal. Receiving a staking reward creates a record of its own, and selling that reward later is the disposal that follows it.

The date of the disposal matters: it is the day the transaction confirmed on the chain, and the explorer timestamp matches the history in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>.

## What the record needs

- The date of the disposal.
- The amount of XBC disposed of.
- The value in pounds on that date.
- The amount received in return, if the disposal was a swap.
- The cost of acquiring those coins, and the fee paid on the disposal.
- The transaction id and the wallet address.

The purchase price and the fees over the whole holding period feed the gain. A holder who bought in several batches keeps each batch separate.

## Where the disposal data lives

The CSV export from the history list gives the date, the amount, the transaction id and the label of every outgoing transaction. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">balance and history guide</a> shows where the Export button sits and what the file holds.

Pound values need an external price source for the date of each transaction. Record the source you used beside the figure so an adviser can check it.

## Put the two records together

Staking rewards form the income side of the record, and disposals form the gains side. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-staking.md">UK tax guide for staking rewards</a> lists the reward fields.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-records.md">UK tax records guide</a> covers the reporting framework, CARF and the dates.

## Reporting disposals in the UK

HMRC guidance describes how to report crypto disposals and when a Self Assessment return is needed. Report each disposal on the basis that guidance sets out, keep the supporting records, and confirm the figures with an adviser before you file.

## FAQ

### How is XBC taxed when I swap it?

A swap of XBC for another crypto asset is a disposal under UK guidance. Record the value of the XBC disposed of and the value received, then check the treatment with HMRC guidance and an adviser.

### How do I report XBC disposals in the UK?

List each disposal with its date, amounts and values in your records, and enter the totals in the return your situation requires. HMRC guidance sets out the form and the deadline.

### Does moving coins to my own new wallet count?

No. A transfer between wallets you control is not a disposal. Selling, swapping or spending is.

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

- [Bitcoin Plus UK tax records](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-records.md)
- [UK tax guide for XBC staking rewards](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-staking.md)
- [Bitcoin Plus wallet balance and history](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
